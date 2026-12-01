# External Link System — Rebuild Spec

A small Unity system that opens external URLs (store page, socials, support, privacy policy…) by **id** instead of hard-coded strings. Designers add links in one ScriptableObject catalog, pick them from a dropdown on any button, and code calls one interface method.

This document is self-contained: follow it top to bottom to recreate the system from scratch.

---

## 1. Goals and behaviour

- Any feature opens a link with `IExternalLinkRouter.Open("some_id")` — never `Application.OpenURL` directly.
- Links live in a single `ExternalLinkCatalogSO` asset: each entry has an `Id`, a generic `Url`, and optional platform overrides `IosUrl` / `AndroidUrl`.
- **URL resolution:** on iOS use `IosUrl`, on Android use `AndroidUrl`; if that platform URL is empty (or on any other platform, e.g. the Editor) fall back to `Url`.
- **Safety:** only absolute URLs with an allowed scheme are opened: `https`, `http`, `itms-apps` (App Store), `market` (Google Play). Anything else is rejected.
- `Open` returns `true` when the URL was opened, `false` otherwise. Failures **log a warning and never throw**:
  - empty id or id not in the catalog → warning, `false`
  - resolved URL empty / not absolute / disallowed scheme → warning, `false`
- Entries with an empty `Id` are skipped with a warning. Duplicate ids: the **last** entry wins.
- The id → entry lookup is built **lazily** on the first `Open` call and cached (ordinal string comparison).
- No-code usage: an `ExternalLinkButton` component on any uGUI `Button` opens its configured id on click.
- Editor: any `string` field marked `[ExternalLinkId]` is drawn as a dropdown of catalog ids. Unknown values stay visible as `"<value> (missing)"`, empty as `"(none)"`, so nothing is silently lost.

---

## 2. Architecture

```
Shared (contracts, referenced by everyone)
 ├─ IExternalLinkRouter          bool Open(string linkId)
 └─ ExternalLinkIdAttribute      PropertyAttribute marker for id fields

Features/ExternalLinks (own assembly, one namespace)
 ├─ ExternalLinkEntry            [Serializable] Id / Url / IosUrl / AndroidUrl + ResolveUrl()
 ├─ ExternalLinkCatalogSO        ScriptableObject: ExternalLinkEntry[]
 ├─ ExternalLinkRouter           IExternalLinkRouter implementation (plain C# class)
 ├─ ExternalLinkButton           MonoBehaviour: Button click → router.Open(id)
 └─ ExternalLinkIdDrawer         #if UNITY_EDITOR PropertyDrawer for [ExternalLinkId]

DI (boot / root scope)
 └─ registers the catalog instance + ExternalLinkRouter as IExternalLinkRouter (singleton)

Config asset
 └─ Configs/Core/ExternalLinkCatalog.asset
```

Dependency rules:
- Other features depend **only** on the Shared interface/attribute, never on the ExternalLinks assembly.
- The attribute lives in Shared so any assembly can mark a field; the drawer lives in the feature assembly (editor-only code guarded by `#if UNITY_EDITOR`) because it needs the catalog type.
- Register in the earliest/longest-lived scope (boot/root) so links work on loading screens and force-update popups too.

Stack used in the original (swap for your own equivalents if needed):
- **VContainer** for DI (`[Inject]` field on the button, constructor injection on the router).
- **Odin Inspector** only for a nicer list label (`[ListDrawerSettings(ListElementLabelName = "Id")]`) — optional.
- A project logger (`BattalLogger`) — replace with `Debug.LogWarning` / `Debug.LogError` if you don't have one.
- Log prefix: `[ExternalLinks]`.

---

## 3. Code

### 3.1 Shared/Contracts/IExternalLinkRouter.cs

```csharp
namespace ExiledLands.Shared
{
    public interface IExternalLinkRouter
    {
        bool Open(string linkId);
    }
}
```

### 3.2 Shared/Contracts/ExternalLinkIdAttribute.cs

```csharp
using UnityEngine;

namespace ExiledLands.Shared
{
    public sealed class ExternalLinkIdAttribute : PropertyAttribute
    {
    }
}
```

### 3.3 Features/ExternalLinks/ExternalLinkEntry.cs

```csharp
using System;

namespace ExiledLands.ExternalLinks
{
    [Serializable]
    public sealed class ExternalLinkEntry
    {
        public string Id;
        public string Url;
        public string IosUrl;
        public string AndroidUrl;

        public string ResolveUrl()
        {
#if UNITY_IOS
            var platformUrl = IosUrl;
#elif UNITY_ANDROID
            var platformUrl = AndroidUrl;
#else
            string platformUrl = null;
#endif
            return string.IsNullOrEmpty(platformUrl) ? Url : platformUrl;
        }
    }
}
```

### 3.4 Features/ExternalLinks/ExternalLinkCatalogSO.cs

```csharp
using System.Collections.Generic;
using Sirenix.OdinInspector; // optional — remove with the attribute below if no Odin
using UnityEngine;

namespace ExiledLands.ExternalLinks
{
    [CreateAssetMenu(fileName = "ExternalLinkCatalog", menuName = "ExiledLands/External Link Catalog")]
    public sealed class ExternalLinkCatalogSO : ScriptableObject
    {
        public IReadOnlyList<ExternalLinkEntry> Entries => entries;

        [ListDrawerSettings(ListElementLabelName = "Id")]
        [SerializeField] private ExternalLinkEntry[] entries;
    }
}
```

### 3.5 Features/ExternalLinks/ExternalLinkRouter.cs

```csharp
using System;
using System.Collections.Generic;
using Battal.Logging; // or use UnityEngine.Debug
using ExiledLands.Shared;

namespace ExiledLands.ExternalLinks
{
    public sealed class ExternalLinkRouter : IExternalLinkRouter
    {
        private readonly ExternalLinkCatalogSO _catalog;
        private Dictionary<string, ExternalLinkEntry> _links;

        private static readonly string[] AllowedSchemes = { "https", "http", "itms-apps", "market" };

        public ExternalLinkRouter(ExternalLinkCatalogSO catalog)
        {
            _catalog = catalog;
        }

        public bool Open(string linkId)
        {
            _links ??= BuildLinks();

            if (string.IsNullOrEmpty(linkId) || !_links.TryGetValue(linkId, out var entry))
            {
                BattalLogger.LogWarning($"[ExternalLinks] No link registered with id '{linkId}' — ignored.");
                return false;
            }

            var url = entry.ResolveUrl();
            if (!IsAllowed(url))
            {
                BattalLogger.LogWarning($"[ExternalLinks] Link '{linkId}' has no allowed URL ('{url}') — ignored.");
                return false;
            }

            UnityEngine.Application.OpenURL(url);
            return true;
        }

        private Dictionary<string, ExternalLinkEntry> BuildLinks()
        {
            var links = new Dictionary<string, ExternalLinkEntry>(StringComparer.Ordinal);
            foreach (var entry in _catalog.Entries)
            {
                if (entry == null || string.IsNullOrEmpty(entry.Id))
                {
                    BattalLogger.LogWarning("[ExternalLinks] Skipped a link entry without an id.");
                    continue;
                }

                links[entry.Id] = entry; // last one wins on duplicate ids
            }

            return links;
        }

        private static bool IsAllowed(string url) =>
            Uri.TryCreate(url, UriKind.Absolute, out var uri) && Array.IndexOf(AllowedSchemes, uri.Scheme) >= 0;
    }
}
```

### 3.6 Features/ExternalLinks/ExternalLinkButton.cs

```csharp
using Battal.Logging; // or use UnityEngine.Debug
using ExiledLands.Shared;
using UnityEngine;
using UnityEngine.UI;
using VContainer;

namespace ExiledLands.ExternalLinks
{
    [RequireComponent(typeof(Button))]
    public sealed class ExternalLinkButton : MonoBehaviour
    {
        [SerializeField] private Button button;
        [ExternalLinkId]
        [SerializeField] private string linkId;

        [Inject] private IExternalLinkRouter _router;

        private void OnEnable() => button.onClick.AddListener(HandleClick);

        private void OnDisable() => button.onClick.RemoveListener(HandleClick);

        private void HandleClick()
        {
            if (_router == null)
            {
                BattalLogger.LogError($"[ExternalLinks] '{name}' was not injected — cannot open '{linkId}'.");
                return;
            }

            _router.Open(linkId);
        }
    }
}
```

Notes:
- The `Button` reference is serialized (wired in the prefab), not fetched with `GetComponent` at runtime.
- The button must be injected by the DI container (e.g. part of a scope's auto-inject list, or instantiated through the container). The null check makes a missing injection loud instead of a silent no-op.

### 3.7 Features/ExternalLinks/ExternalLinkIdDrawer.cs

```csharp
#if UNITY_EDITOR
using System;
using ExiledLands.Shared;
using UnityEditor;
using UnityEngine;

namespace ExiledLands.ExternalLinks
{
    [CustomPropertyDrawer(typeof(ExternalLinkIdAttribute))]
    public sealed class ExternalLinkIdDrawer : PropertyDrawer
    {
        public override void OnGUI(Rect position, SerializedProperty property, GUIContent label)
        {
            var ids = LoadIds();
            var index = Array.IndexOf(ids, property.stringValue);
            if (index < 0)
            {
                Array.Resize(ref ids, ids.Length + 1);
                index = ids.Length - 1;
                ids[index] = string.IsNullOrEmpty(property.stringValue) ? "(none)" : property.stringValue + " (missing)";
            }

            var selected = EditorGUI.Popup(position, label.text, index, ids);
            if (selected != index)
                property.stringValue = ids[selected];
        }

        private static string[] LoadIds()
        {
            var guids = AssetDatabase.FindAssets($"t:{nameof(ExternalLinkCatalogSO)}");
            if (guids.Length == 0)
                return Array.Empty<string>();

            var catalog = AssetDatabase.LoadAssetAtPath<ExternalLinkCatalogSO>(AssetDatabase.GUIDToAssetPath(guids[0]));
            var ids = new string[catalog.Entries.Count];
            for (var i = 0; i < ids.Length; i++)
                ids[i] = catalog.Entries[i].Id;

            return ids;
        }
    }
}
#endif
```

The drawer uses the first `ExternalLinkCatalogSO` found in the project — keep exactly one catalog asset.

### 3.8 Features/ExternalLinks/ExiledLands.Feature.ExternalLinks.asmdef

```json
{
    "name": "ExiledLands.Feature.ExternalLinks",
    "references": [
        "ExiledLands.Feature",
        "ExiledLands.Shared",
        "VContainer",
        "UnityEngine.UI"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": false,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

Adjust the references to your project (add your logger / Odin assemblies if they aren't auto-referenced). Add `ExiledLands.Feature.ExternalLinks` to the DI assembly's references.

---

## 4. DI registration (boot / root installer)

```csharp
// field on the installer (MonoBehaviour LifetimeScope)
[SerializeField] private ExternalLinkCatalogSO externalLinkCatalog; // mark [Required] if using Odin

protected override void Configure(IContainerBuilder builder)
{
    BindExternalLinks(builder);
    // ... other bindings
}

private void BindExternalLinks(IContainerBuilder builder)
{
    builder.RegisterInstance(externalLinkCatalog);
    builder.Register<ExternalLinkRouter>(Lifetime.Singleton).As<IExternalLinkRouter>();
}
```

Then assign `Configs/Core/ExternalLinkCatalog.asset` to the installer's field.

---

## 5. Catalog asset

Create via **Assets → Create → ExiledLands → External Link Catalog**, save as `Configs/Core/ExternalLinkCatalog.asset`. Example entry:

| Id | Url | IosUrl | AndroidUrl |
|----|-----|--------|------------|
| `store_page` | *(web fallback, optional)* | `itms-apps://itunes.apple.com/app/id<APP_ID>` | `market://details?id=<bundle.id>` |

Id convention: lowercase `snake_case`, stable once shipped (prefabs and code reference them by string).

---

## 6. Usage

**From code:**
```csharp
public sealed class SomePresenter
{
    private readonly IExternalLinkRouter _links;
    public SomePresenter(IExternalLinkRouter links) => _links = links;

    public void OnRateClicked() => _links.Open("store_page");
}
```

**A string id in any serialized config:**
```csharp
[ExternalLinkId]
[SerializeField] private string supportLinkId;
```

**From a prefab:** add `ExternalLinkButton` next to a `Button`, drag the `Button` into its `button` field, pick the id from the dropdown.

---

## 7. Verification checklist

- [ ] Project compiles; no errors in the console.
- [ ] Catalog asset exists and is assigned on the installer.
- [ ] `[ExternalLinkId]` fields show a dropdown; a typo'd value shows `"<value> (missing)"`.
- [ ] In the Editor, `Open("store_page")` with only platform URLs set and empty `Url` → warning, returns `false` (Editor uses `Url`).
- [ ] `Open("unknown")` → warning, returns `false`, no exception.
- [ ] A URL like `javascript:alert(1)` or `file:///…` is rejected.
- [ ] On device, the button opens the platform store page.

Suggested EditMode tests for the router (inject a catalog created with `ScriptableObject.CreateInstance` and set entries via reflection or a test-only setter): unknown id → false; empty id → false; disallowed scheme → false; entry without id skipped; duplicate id → last wins; fallback to `Url` when platform URL empty. (Wrap `Application.OpenURL` behind a small interface if you want to assert it was called without leaving the test runner.)

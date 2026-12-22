[Back to the README](../README.md)

# Eagle APIs and versioning

## Which Eagle API? (checked November 2026)

Eagle has not switched its API off. It now has two, on the same port:

| | V1 (legacy) | Web API V2 |
|---|---|---|
| Paths | `/api/...` | `/api/v2/...` |
| Needs | Eagle 1.11 Build 21 or later | Eagle 4.0 Build 21 or later (smart folders and comments: Build 22) |
| Status | Still documented; Eagle calls it legacy and has announced no end date | Current, much larger |
| Docs | [api.eagle.cool](https://api.eagle.cool/) | [developer.eagle.cool/web-api](https://developer.eagle.cool/web-api) |
| In this package | the methods of `Eagle()` | `Eagle().v2` |

Calls from the same computer need no token. Calls from another device on your network need the API token from
Eagle > Preferences > Developer, sent as `?token=...` on every request ([V2 docs: Authentication](https://developer.eagle.cool/web-api/get-started/readme#authentication)).

## Versioning

The version number follows Eagle's API. The major number is the newest Eagle API generation a release
speaks: 1 for V1, Eagle's original `/api/` API, and 2 for Web API V2 (`/api/v2/`). A test keeps the two in
step. Minor releases wrap more
of that API (often what a new Eagle build added) or add options to the package, and patch releases fix bugs.
Code that works with one release keeps working with later releases that have the same major number.
One slip from the early days: 1.1.0 renamed two arguments of 1.0.0 and changed what `add_from_url` and
`set_tag_with_id` return.

Eagle numbers its API only as V1 and V2. Whatever it adds inside a generation is tied to the Eagle build
that brought it (see the [V1 changelog](https://api.eagle.cool/changelog) and the
[V2 changelog](https://developer.eagle.cool/web-api/changelog)), so each release says which builds it covers:

| EagleWrapper | Eagle APIs | What it wraps |
|---|---|---|
| 1.0.0 (April 2023) | V1 | 3 endpoints (add from URL, list items, update item) and the library-folder reader |
| 1.1.0, 1.1.1 (April 2023) | V1 | all 21 endpoints documented at the time |
| 1.2.0 (November 2026) | V1 and Web API V2 | V1 up to its last change (Eagle 3.0 Build 23) plus `/api/library/icon`; V2 up to Eagle 4.0 Build 22 (smart folders, comments) |
| 2.0.0, 2.0.1 (November 2026) | V1 and Web API V2 | the same as 1.2.0, plus `SUPPORTED_APIS` (below) |

1.2.0 is the odd one out. It was the first release that speaks Web API V2, but it came out as 1.2.0,
before this rule was written down, because nothing changed for code written against V1. 2.0.0 puts the
number back on the rule. It is the 1.2.0 code with this versioning written down and `SUPPORTED_APIS`
added, so going from 1.2.0 to 2.0.0 needs no change in your code.

The installed package knows what it covers:

```python
import eaglewrapper

for api in eaglewrapper.SUPPORTED_APIS:
    print(f'{api.name}: {api.prefix}... needs Eagle {api.since}+, wrapped up to Eagle {api.covered_up_to}')
```

```text
V1: /api/... needs Eagle 1.11 Build 21+, wrapped up to Eagle 3.0 Build 23
Web API V2: /api/v2/... needs Eagle 4.0 Build 21+, wrapped up to Eagle 4.0 Build 22
```

To see what your Eagle has, `Eagle().get_application_info()` returns its `version` and `buildVersion`,
and `Eagle().supports_v2()` says whether Web API V2 is there. Endpoints that Eagle adds after the covered
build are one call away with `eagle.v2.request('GET', 'section/endpoint')`. So are `item/open`,
`item/select` and `folder/open`: the V2 changelog lists them, but the docs have no page for them yet, so
they are not wrapped.

What to pin: the major number, `EagleWrapper~=2.0` (that is `>=2.0, <3`). You get fixes and newly
wrapped endpoints, and you move to another API generation only when you change the pin. The 1.x line gets
no more releases: if you pinned `~=1.2`, change it to `~=2.0`; nothing else to do. `eagle.v2` needs
1.2.0 or later. Scripts that only use the V1 methods run on 1.1.0 and later, but 1.2.0 fixed several bugs
(see [Upgrading from 1.1.1](upgrading.md#upgrading-from-111)).

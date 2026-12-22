<div align="center">

<img src="docs/images/repo-logo.png" alt="Eagle Wrapper" width="560">

**Script [Eagle](https://eagle.cool/) from Python: both of its local HTTP APIs, V1 and the new Web API V2.**

[![PyPI version](https://img.shields.io/pypi/v/EagleWrapper.svg)](https://pypi.org/project/EagleWrapper/)
[![Python versions](https://img.shields.io/pypi/pyversions/EagleWrapper.svg)](https://pypi.org/project/EagleWrapper/)
[![Test](https://github.com/NatLee/eagle-wrapper/actions/workflows/test.yml/badge.svg)](https://github.com/NatLee/eagle-wrapper/actions/workflows/test.yml)
[![Release](https://github.com/NatLee/eagle-wrapper/actions/workflows/release.yml/badge.svg)](https://github.com/NatLee/eagle-wrapper/actions/workflows/release.yml)
[![Downloads](https://img.shields.io/pypi/dm/EagleWrapper.svg)](https://pypi.org/project/EagleWrapper/)
[![License: MIT](https://img.shields.io/pypi/l/EagleWrapper.svg)](LICENSE)

</div>

[Eagle](https://eagle.cool/) is a desktop app for collecting and organizing images, videos, fonts and other design references. While it is open, it runs a small HTTP server on your computer. EagleWrapper turns that server into plain Python methods, so a downloader, a tagging script or a backup job is a few lines of code.

![How EagleWrapper talks to Eagle](docs/images/api-overview.png)

## What you can do with it

- **Add things**: from a URL, a file or a bookmark, one at a time or in bulk, with names, tags and folders.
- **Find things**: full-text search and filters by tag, folder, type or rating, page after page for you.
- **Tidy up**: update items, rename and merge tags, manage folders, smart folders and tag groups.
- **Search by meaning**: by description or by similar image, with Eagle's AI Search plugin.
- **Work while Eagle is closed**: read a library folder straight from disk.
- **Know what went wrong**: clear exceptions when Eagle is closed or says no.

It speaks both of Eagle's local APIs: V1 (`Eagle()`) and the newer, larger Web API V2 (`Eagle().v2`), which needs Eagle 4.0 Build 21 or later. [Which one do I have?](docs/versioning.md#which-eagle-api-checked-november-2026)

## Install

```bash
pip install EagleWrapper
```

Python 3.6 or later. Eagle must be running for everything except the library-folder reader.
Web API V2, the connection options and the new exceptions arrived in 1.2.0.
Which release speaks which Eagle API, and what to pin: see [Versioning](docs/versioning.md#versioning).

> **Coming from 1.1.1?** Your code keeps working. The [upgrade notes](docs/upgrading.md) list what you may notice, and how each V1 call looks in V2.

## Quick start

```python
from eaglewrapper import Eagle

eagle = Eagle()  # http://localhost:41595

# V1: add an image from a URL. Positional arguments: url, name, tags, website, annotation.
eagle.add_from_url(
    'https://example.com/bocchi.jpg', 'ぼっち・ざ・ろっく！', ['ぼっち', 'ろっく'],
    'https://example.com/news/bocchi', 'This is an example ;)')

# V2 (Eagle 4.0 Build 21+): full-text search, then walk through every page of a filter.
if eagle.supports_v2():
    print(eagle.v2.app.info()['version'])
    print(eagle.v2.item.query('ぼっち OR cat')['total'], 'matches')
    for item in eagle.v2.item.iterate(tags=['ろっく'], fields=['id', 'name']):
        print(item['id'], item['name'])
```

This is what the `add_from_url` call looks like in Eagle:

![add-from-url](docs/images/add-from-url.png)

## Documentation

| Document | What's in it |
|---|---|
| [Connecting, errors and library folders](docs/usage.md) | Another computer, tokens and timeouts; what to catch; reading a library without Eagle |
| [Method reference](docs/reference.md) | Every V2 and V1 method with its endpoint |
| [Eagle APIs and versioning](docs/versioning.md) | V1 or V2, which release covers which Eagle build, what to pin |
| [Upgrading from 1.1.1](docs/upgrading.md) | What you may notice, and moving a script from V1 to V2 |
| [Plugins and related projects](docs/related-projects.md) | When a plugin does the job already, and projects built on EagleWrapper |
| [Development](docs/development.md) | Tests and code layout |

## Support

EagleWrapper is free and kept up in spare time. If it saved you an afternoon, you can buy me a coffee on
Ko-fi or chip in on Liberapay. Bug reports and pull requests help just as much.

[![Ko-fi](https://img.shields.io/badge/Ko--fi-natlee__-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/natlee_)
[![Liberapay](https://img.shields.io/badge/Liberapay-natlee-F6C915?logo=liberapay&logoColor=black)](https://liberapay.com/natlee)

## Contributor

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center"><a href="https://github.com/NatLee"><img src="https://avatars.githubusercontent.com/u/10178964?v=3?s=100" width="100px;" alt="Nat Lee"/><br /><sub><b>Nat Lee</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

## License

[MIT](LICENSE)

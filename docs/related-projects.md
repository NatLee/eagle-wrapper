[Back to the README](../README.md)

# Plugins and related projects

Not every job needs a script. A few things worth knowing about before you write one:

From Eagle:

- [Plugin Center](https://community-en.eagle.cool/plugins): plugins you install inside Eagle. The batch job
  you are about to script may already exist as one.
- [API Playground](https://developer.eagle.cool/web-api/get-started/playground): with Eagle open, visit
  `http://localhost:41595/api/v2/playground` to try any Web API V2 endpoint from a form and see Eagle's real
  reply before you write the Python call. It works on your real library, so writes there are real too.
- [Plugin API](https://developer.eagle.cool/plugin-api) and the
  [official plugin examples](https://github.com/eagle-app/eagle-plugin-examples): for code that should run
  inside Eagle (a window, a background service, support for a new file format, an inspector panel) rather
  than talk to it from outside. The examples have one small working plugin per type.
- [AI Search](https://eagle.cool/support/article/ai-search): Eagle's offline search by description or by
  similar image. `eagle.v2.ai_search` only works with this plugin installed.
- [Eagle Skill / MCP](https://en.eagle.cool/blog/post/eagle-plugin-mcp-skill): lets an AI agent clean up
  tags, plan folders and rewrite names and descriptions in your library. Worth a look when the hard part is
  deciding what to change, not making the calls.

Built on EagleWrapper:

- [yande-and-konachan-to-eagle](https://github.com/NatLee/yande-and-konachan-to-eagle): fetches images and
  their tags from yande.re and konachan.com and adds them to Eagle with `add_from_url`. A complete,
  small downloader to copy from.

Built something with EagleWrapper? Open an issue or a pull request and it can go on this list.

## WeeWX as a data source

WeeWX renders HTML. These pages are about the other way round: getting the
readings out as JSON and building whatever you like on top.

Three pieces together, none of which renders markup:

| Source | Writes | Comes from |
|---|---|---|
| `weewx.jsongenerator` | the archive as JSON, one day to the whole record | WeeWX 5.6 |
| a Cheetah template | whatever figures you name, as JSON | WeeWX, any version |
| `weewx-livedata` | the current readings, every few seconds | [this repository](https://github.com/hilman2/weewx-livedata) |

What comes out is a directory of static JSON files beside your pages. A front
end fetches them. That is the whole interface, and it is the same interface
whether the front end is a plain HTML file, a WordPress plugin, a Node build, or
a dashboard on a tablet.

## Guides

**[Building a page on WeeWX](Building-a-page-on-WeeWX)**
The file formats and the code to read them. Unit conversion, live polling,
charts from the archive, calendar windows. Snippets you can paste.

**[Aggregates with Cheetah](Aggregates-with-Cheetah)**
The one place Cheetah is needed: figures nobody has computed for you. The tag
surface, the cost, the traps, and six templates that run as they stand.

**[Integrating into an existing site](Integrating-into-an-existing-site)**
Plain HTML, PHP, a WordPress plugin, Node and static site generators. Where the
files go, and the caching that will otherwise freeze your page.

**[The starter theme](The-starter-theme)**
A working page to copy: live readings, charts with archive navigation,
aggregates, and a language switch. What to change first.

## The live extension

**[How it works](How-it-works)**
Where the readings come from, why the file holds raw numbers, what the posting
costs.

**[The endpoint contract](The-endpoint-contract)**
What a receiver has to do, in order, and what is missing if a check is left out.

## For an agent

[`skills/weewx-json-frontend`](https://github.com/hilman2/weewx-livedata/tree/master/skills/weewx-json-frontend)
in the repository is a skill file for Claude Code, Codex, or anything else that
reads instructions from a repository. It carries the file formats, the aggregate
patterns, and where to read the WeeWX source, so an agent can build the
scaffolding without guessing at any of it.

## Elsewhere

* The extension: <https://github.com/hilman2/weewx-livedata>
* A page running on all of it: <https://evoftp.fs-sys.de/weewxtest/>
* WeeWX: <https://weewx.com>, its
  [customization guide](https://weewx.com/docs/latest/custom/introduction/),
  and its [wiki](https://github.com/weewx/weewx/wiki)

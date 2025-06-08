# First Tech Preview

due: **summer 2025**

# To Dos

These things need to be done (must have) or at least tackled (should have) for the first Tech Preview.
Tasks that are currently in progress are written _in italics_.
(this is just for quick planning, will use proper issues later and link them here).

## Must Have

essential before release

* relations:
- [ ] _Add New Relations via UI (Tracker integration)_
- [ ] delete relations via drag&drop from relation view
- [ ] add relation view for self references
- [ ] implement drag&drop for relation shortcuts

* ontologies:
- [ ] implement a consistent default set of file types for entities and relations with their properties

* meta:
- [ ] Context and Classification (simple linking and UI)

* release:
- [ ] proper packaging of SEN, its modules/plugins and the default ontologies (file type set)
- [ ] prepare a VM image with a recent stable Haiku nightly (we need quite some fixes from after beta5 was released)

* testing:
- [ ] fix show stoppers/crashes
- [ ] test on a fresh VM

## Should Have

- [ ] getting started guide
- [ ] intro video

## Later

- [ ] UI support for "add to index" in FileTypes
- [ ] research ontology and plugins (paper metadata extraction, lookup and enrichment)
- [ ] inference
- [ ] remote relations with sync daemon (inotify watch + notfy.sh API)
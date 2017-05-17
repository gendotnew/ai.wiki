### Concept:

Currently the only way one can contribute knowledge and links to the Knowledge Map is centralised and has to be approved by a third party. All of this is done through GitHub issues which is a wonderful way to discourse and propose what should be added or removed from the Knowledge Map. However it is not sustainable in our plans for visualising all of world's knowledge in a human curated way.

We are attempting to build a system that both visualises knowledge in the way proposed [here](https://github.com/nikitavoloboev/knowledge-map/wiki) but also allows for cloning of it. Each mind map can be represented in a way that a person can edit on his own. Perhaps he wants to add a link to it or extend it further with arrows and new nodes. He can clone this mind map and extend it in his own way and then submit a pull request to the Knowledge Map giving arguments why he made the changes he did. After review it can be merged and all will have ability to explore the newly added content or use the [search engine](https://github.com/nikitavoloboev/knowledge-map-search-engine) to find the content they are looking for.

This way of knowledge indexing is the future as anyone has the ability to see what is behind the search bar whereas with traditional search engines there is no such way mostly due to the massive amount of information these search engines have indexed.

With this project, each node has value and is carefully put in place to make both contextual sense and sense in the value it brings to the topic under which it is under.

It is very scary to have all the knowledge be controlled by some authority. With advances in machine learning, knowledge is power has more and more value. This project attempts to liberate knowledge in a way that all parties can benefit no matter where from they are.

### Data-Structure diagram:

The human curation part must be simple to edit by humans. A possible way to store tree data with many to many links could be achieved with multiple .json files that link each other:  

```
👷 WIP Feedback welcome 🚧
A.json {title:Politics}[
    1 {title:Math, node:B.json}
    2 {title:Computers, node:Q.json}
    3 {title:Astronomy, node:X.json}
]
B.json {title:Math}[
    1 {title:Algebra, node:R.json}
    2 {title:Nature,node:C.json}
        1. {title:Nano, node:C.json}
        2. {title:Tech, node:J.json}
    3 {title:Cosmos, node:Q.json}
]
```
> Things we hope to add in the coming future. Sorted by priority.

## 1. Fix the maps structure
- The map structure should be normalised and be similar to all other maps.
- It should also ideally have the freedom to show relations between concepts as in the case of Devops or programming languages maps.

## 2. Move data to a graph database
- Neo4j is a great choice.

## 3. Reduce spam/check  quality of resources
- Open to ideas for this!

## 4. Localise to different languages
- We can use a library to check the language of the resource and prefill the language for the User beforehand.


## Notes
We want to make maps as easy as possible to navigate, both for exploring topics and  (more importantly) for learning.

The second part now is a bit lacking, in the sense that the structure of maps is not always very intuitive: some nodes are topics, some are the difficulty of the resources that it contains (Basics), and some are the type of resources (Articles/Help). Besides the naming of nodes, accessing links from the map view is also problematic, both from the development point of view (look at the issue we have with overlapping, I did all I could to avoid it, yet the problem is still there) and the UX point of view (I don't think it's terrible having links on the map, but it definitely could be nicer).

The solution we thought about is having two separate sections, one for exploring and one for learning. The exploring section will be similar to what we have now, but there will be no concept of maps, all nodes will be topics, all nodes will be searchable, and the result you get when searching is similar to a map, but it's generated at the moment. The idea here is to remove all nodes that aren't topics, and avoid having the same node in multiple maps, all with different resources.

The learning section will contain the resources and dependencies for a certain node. There the resources will be separated by difficulty (we were thinking about beginner - intermediate - advanced, but that can change), and at some point you'll be able to filter by category. Again, the idea here is to reduce noise and show you only what you're interested in. There's no point in showing you advances material if you just got started, and in the same way, you're probably not interested in beginner material if you're an expert.
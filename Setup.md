How to setup ethera
---
Setting up ethera in your project is simple, just follow these easy steps:
1. Clone ethera's git repository
2. Build and publish ethera to your local m2 repo via Gradle `./gradlew publishToMavenLocal` in project root, or IDEA run target
3. Implement ethera as an m2 dependency in your target project
4. In your main method, run the ethera core via `Ethera.run<class>(title)`

Once followed correctly, you should now see an empty window.  
Now it is up to you to develop your game!
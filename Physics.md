# Physics

Botcraft used to have a custom physics system to perform client side player position update. It was fast and simple, and the physics was good enough to _feel_ "Minecraft like" in most situations. However, it had two problems:
1. some non-vanilla server implementations are performing server side physics and will kick the client if it doesn't exacly match vanilla client physics
2. most of edge cases that you encounter quite rarely were simply ignored (things like bouncing on a slime block, being stuck in a cobweb etc...)


That's why as of January 2024, this system has been replaced with a brand new one, trying to reproduce Minecraft vanilla player physics with 100% accuracy. It is based on the physics of 1.20.2 and will evolve with the game for future versions. At this point, I am not sure if I will have the motivation to port it back for all older supported versions. It means that your bot will move with 1.20 physics even if you compile botcraft for 1.12.2.

As of writing, the new system does not have extensive tests to check that every little edge case is 100% vanilla like. Minecraft physics system is just awful to read and follow, and has hundreds of very specific situations (can you guess how fast you should move if you are sneaking on a waterlogged slab placed on soul sand with your head in powder snow and with swift sneak II, depth strider I and dolphin's grace ?). However, it should be at least on par with the previous one: everything supported before is still working.

Right now the two most notable missing features are firework boosting when flying with elytra and automatically stepping up when walking toward a slab. Future updates will focus on adding them as well as more and more tests with the goal to be as close to vanilla physics as possible (at least for the player, entity riding is not planned, sorry if your dream is to have camel mounted bots).


## Can I use the old system instead ?

Short answer : no, not with latest botcraft version.

Long answer : each physics system requires a custom pathfinding/navigation system to work with. I don't want to have to maintain two different physics system (one of them being a nightmare) with two different navigation systems.
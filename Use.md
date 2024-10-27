How to use ethera
---
Here you will learn how to use ethera to develop your game.  
We will cover the fundamentals of the ethera core and how you can implement your own rendering system, logic system, etc.

# ECS
Like other game engines, ethera uses the ECS pattern `Entity Component System`.  
In ECS your game has Entities, which carry `n` components, your entities are all managed by a system, which has access to the components of the entity.  
The system may perform different tasks, based on what component is registered on the entities it manages.  
Lets take a look on how that might look like in ethera:
```kotlin
// our player is an instance of Entity, which can register `n` components, that may be any type you want
class Player : Entity() {
  init {
    // we can add all components in one function call (varargs)
    addComponents(State("IDLE"))

    // or we can call this function multiple times to add components
    addComponents(Position2D.Double(0.0, 0.0))
    addComponents(Dimension(25, 25))

    // the components we just added, can be retrieved in our system
  }
}
```

Our entity now carries multiple components, which all serve a different purpose.

# Systems
In ethera there are 2 types of systems, one being `RenderingSystem`s and the other being `LogicSystem`s.  
Systems take all entities of the current scene and process their information to do specific tasks.  
Lets take a look at 2 implementations:

```kotlin
// we want to register this system on our scene later, so we need to have its instance as a bean
@Component
class EntityRenderingSystem : RenderingSystem {
    // scene, defines the current scene that is rendered
    // entities, defines all entities given to this system, that are registered on the rendering scene
    // g, is the graphics object we need to draw graphics to the users screen
    // now, is the current time in which this rendering tick has occurred
    // deltaTime, is the time between rendering ticks
    override fun render(scene: Scene, entities: List<Entity>, g: Graphics, now: Long, deltaTime: Long) {
        // we can now iterate over every entity given to us, and filter out the ones we cant render according to their registered components
        entities
            .filter { it.hasComponent<Point2D>() }
            .filter { it.hasComponent<Dimension2D>() }
            .forEach {
                // we now have every entity that contains all the information we need to render it (position and dimension)
                val position = it.getComponent<Point2D>()!!
                val dimension = it.getComponent<Dimension2D>()!!

                // here we tell the graphics context, that we want to render our player
                g.fillRect(position.x.toInt(), position.y.toInt(), dimension.width.toInt(), dimension.height.toInt())

                // even though the rendering method only supports integers as values for position and dimension, we can still use more precise datatypes for our game objects, to ensure proper calculations in the background
            }
    }
}
```

```kotlin
@Component
class EntityGravitySystem : LogicSystem {
    // logic systems operate in similar ways, only that we don't have a graphics object to draw here
    // logic systems should only perform logic tasks, like shown here (setting position)
    // only rendering systems should be able to render graphics
    override fun update(scene: Scene, entities: List<Entity>, now: Long, deltaTime: Long) {
        entities
            .filter { it.hasComponent<Point2D>() }
            .forEach {
                val position = it.getComponent<Point2D>()!!

                position.setLocation(
                    position.x,
                    position.y + 9.8
                )
            }
    }
}
```

We now have 2 systems ready for use, we just need to register them on an active scene

# Sounds
Ethera also supports sounds, which may be played using the built in sound service you can inject as a bean across your application.  
Heres an example on how that might look like in some bean class:
```kotlin
// so our class is managed by spring and supports dependency injection
@Component
class SomeClass(
    private val soundService: SoundService
) {
    fun someFunction() {
        // when playing sounds, you can pass over meta information on whether the requested sound should loop, and or if the initial sound loading should be blocking or not
        // isBlocking defines that the initial loading of the sound stream happens on the caller's thread (caller should block until the sound has been loaded)
        // loop defines if the sound should loop once it has finished playing
        
        
        // the loading of this sound will happen in parallel of the entire game
        soundService.playSound("death.wav", loop = false, isBlocking = false)
        
        // this sound will loop and load in parallel of the entire game
        soundService.playSound("death.wav", loop = true, isBlocking = false)
        
        // this sound will loop and load in serial with the entire game (will block other actions at the call-site)
        soundService.playSound("death.wav", loop = true, isBlocking = true)
        
        // this sound will load in serial with the entire game (will block other actions at the call-site)
        soundService.playSound("death.wav", loop = false, isBlocking = true)
    }
}
```

Currently ethera only supports `.wav` sound files, but support for other types is planned.

# Listeners
To catch user input in ethera, you can use listeners, which perform different actions depending on what key a user presses.  
Here's an example on what that might look like:
```kotlin
// we want to register this listener on an active scene later, so we need dependency injection support
@Component
class TestListener : KeyListener {
    private var isUp = false
    private var isDown = false
    private var isLeft = false
    private var isRight = false
    
    override fun keyTyped(e: KeyEvent) {
        // this function is called when a key is pressed and then released again
    }

    override fun keyPressed(e: KeyEvent) {
        // this function is called when a key is pressed or held down
        when (e.keyCode) {
            KeyEvent.VK_UP -> isUp = true
            KeyEvent.VK_DOWN -> isDown = true
            KeyEvent.VK_LEFT -> isLeft = true
            KeyEvent.VK_RIGHT -> isRight = true
        }
    }

    override fun keyReleased(e: KeyEvent) {
        // this function is called when a key is released after it has been pressed
        when (e.keyCode) {
            KeyEvent.VK_UP -> isUp = false
            KeyEvent.VK_DOWN -> isDown = false
            KeyEvent.VK_LEFT -> isLeft = false
            KeyEvent.VK_RIGHT -> isRight = false
        }
    }
}
```

This is an example on how a key listener might handle movement input from a player.  
You could also make your player a bean, inject it into your key listener and modify the players movement component (if he has such a component).

# Scenes
In ethera, scenes carry `n` entities and `n` systems, scene updates are called by the main rendering engine and logic engine, updates are then forwarded to their registered systems which then handle entity updates based on their registered components.  
Lets see how a scene may look in ethera:

```kotlin
// we also want to register this scene as a spring bean to allow for dependency injection of our systems
@Component
class TestScene(
    private val entityGravitySystem: EntityGravitySystem,
    private val entityRenderingSystem: EntityRenderingSystem,
    private val testListener: TestListener
) : Scene() {
    override fun onInitialize() {
        // this function is called once, after the scene is initialized
        // here we put initialization logic like registering entities, systems, listeners, etc.
        addLogicSystems(entityGravitySystem)
        addRenderingSystems(entityRenderingSystem)
        addKeyListeners(testListener)

        // since we have declared our player class as an entity, we can simply instantiate an instance here and register it
        val player = Player()

        // or if we don't have a class for our player, we can just instantiate a generic entity and set their components here.
        val entity = Entity()

        entity.addComponents(Point2D.Double(0.0, 0.0))
        entity.addComponents(Dimension(25, 25))

        // finally we register our entities here for this scene
        // these entities are later passed on to our systems that we registered above
        addEntities(player, entity)
    }

    override fun onEnable() {
        // this function is called every time this scene is switched to
    }

    override fun onDisable() {
        // this function is called every time this scene is deactivated, but switching to a different one
    }

    override fun onRender(entities: List<Entity>, g: Graphics) {
        // this function is called every time a render is requested by the main rendering engine
    }

    override fun onUpdate(entities: List<Entity>, deltaTime: Long) {
        // this function is called every time a logic update is requested by the main logic engine
    }
}
```
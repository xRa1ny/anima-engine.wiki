UI elements in ethera are treated as normal entities in game scenes.  
For basic ui elements, you can use the pre built ui classes.  
Lets take a look on how that would look like:  
```kotlin
@Component
class TestScene : Scene() {
    override fun onInitialize() {
        val pauseLabel = UILabel(
            0.0,
            0.0,
            "PAUSE",
            20f,
            Color.BLACK,
            Font.PLAIN,
            onFocus = {},
            offFocus = {}
        )
        val resumeButton = UIButton(
            0.0,
            50.0,
            50,
            20,
            "RESUME",
            10f,
            Color.BLACK,
            Font.PLAIN
        )
        val soundSlider = UISlider(
            0.0,
            100.0,
            50,
            20,
            "SOUND",
            10f,
            Color.BLACK,
            Font.PLAIN,
            100.0
        )

        addEntities(pauseLabel, resumeButton, soundSlider)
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

Every ui element is focusable, which means that the elements are traversable by keyboard and can gain and lose focus.  
The pre-built `UIButton` and `UISlider` classes are extensions of the `UIElement` class which just add some components regarding their implementation.  
By default normal ui elements are not clickable nor hoverable, the `UIButton` class adds the `UIHoverable` and `UIClickable` components, which can be handled by registered systems.  

By default, this implementation does not render UI, you have to manually specify how to render the UI.  
The reason why this is the default, is because games may have different UI rendering implementations and requirements.  
Some games just render plain color, other games render sprites for UI elements, and so on.  
You have to manually specify a rendering system for your UI elements.  
If you need inspiration, you can take a look at the example project, in which is defined how a ui rendering system may look like (`UIRenderingSystem` class).
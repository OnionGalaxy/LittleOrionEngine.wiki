Component Light is used to represent a source of Light in the [Scene](https://github.com/Unnamed-Company/LittleOrionEngine/wiki/Scene-Management). It has 3 different paramateres that will be used in light equations. This parameters are:
* **Light position:** It will be extracted from the [Component Transform](https://github.com/Unnamed-Company/LittleOrionEngine/wiki/Transform) of the [GameObject](https://github.com/Unnamed-Company/LittleOrionEngine/wiki/GameObjects).
* **Light color:** The color of the Light source.
* **Light intensity:** It is a factor that multiplies Light color before the Light calculations.

At the moment the engine supports a unique Light, so the first created GameObject containing a Component Light will be considered in Light calculations.
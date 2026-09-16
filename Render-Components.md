## Components
### DynamicTextureRenderComponent
Works the same as the general TextureRenderComponent, however has 3 new methods:

*getTexture()*: returns the current Texture object this render component is using
*setTexture(String texturePath)*: loads the asset located at the texture path provided and draws it on the next update frame
*setTexture(Texture texture)*: uses an already loaded Texture object directly and draws it on the next update frame

Furthermore, it also changes the batch draw to use a larger overload in order to respond to any rotation set on the entity. As such, for any map elements that utilise a RotatableMapComponent, at the very least, the DynamicTextureRenderComponent must be used to reflect the rotation request. See [here](https://github.com/UQcsse3200/2026-studio-2/wiki/Map-Elements#rotatablemapcomponent) for more information on RotatableMapComponent.java.

### RotatableAnimationRenderComponent
Extends the AnimationRenderComponent to utilise all the same functionality seen there, with a custom draw method that allows for a RotatableMapComponent's rotation request to be applied to any map element that requires a rotation AND has an animation texture atlas associated with it. There are no additional methods added here.
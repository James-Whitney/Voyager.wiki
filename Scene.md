# Scene Schema

```js
{

   // An array of shapes that can be loaded. Components can reference a shape
   // with its index into this array.
   "shapes": [
      {
         // The path (relative to the resource dir) to the obj file.
         "path": "/cube.obj",
      }
   ],

   // An array of shaders that can be used in the uber shader.
   // These are referenced by components with thier index into this array.
   "ubers": [

      // An example simple shader
      {
         // specify SIMPLE type
         "type": "SIMPLE",

         // ambient color [x, y, z]
         "ambient": [0.02, 0.04, 0.2],

         // diffuse color [x, y, z]
         "diffuse": [0.0, 0.16, 0.9]
      },

      // an example cook-torrance shader
      {
         // specify COOK_TORRANCE type
         "type": "COOK_TORRANCE",

         // value between 0 (transparent) and 1 (opaque)
         "opacity": 1,

         // ambient color [x, y, z]
         "ambient": [0.02, 0.04, 0.2],

         // 0 (smooth) to 1 (rough)
         "roughness": 0.3,

         // reflectance at normal incidence 0 to 1
         "f0": 0.8,

         // fraction of diffuse reflection 0 to 1
         "k": 0.3
      }
   ],

   // A list of all entities in the scene
   "entities": [
      {
         // human readable name
         "name": "a cube",

         // The entity's location in space
         "transform": {

            // scale [x, y, z]
            "scale": [1, 1, 1],

            // position [x, y, z]
            "position": [-2, 0, 10],

            // rotation [pitch, yaw, roll]
            "rotation": [0, 0, 0]
         },

         // a list of components to add to this entity
         "components": [

            // a renderable component
            {
               // specifies the type of component to load
               "type": "RENDER",

               // an index into the "ubers" array
               "uber": 1,

               // an index into the "shapes" array
               "shape": 0
            }
         ]
      }
   ]

}
```


the json loader allows us to modify certain aspects of Voyager without needing
to recompile.

# JsonLoader

an abstract template class that can be subclassed to load/store a specific object to the json format. It uses RapidJson to do the serialization and deserialization.

## VoyagerConfigLoader

This is an example of a subclass made to load/store a specific object. In this case,
it is responsible for [VoyagerConfig](VoyagerConfig), and includes the logic to "overwrite" parent config files.

## SceneLoader

This loader is responsible for loading a [Scene](Scene) that will be applied to the
Application. Currently, only simple shapes, shaders (ubers), entities, and
components.

A custom loading function is required for each component that is supported.

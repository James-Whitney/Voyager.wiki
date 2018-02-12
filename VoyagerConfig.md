Documentation for the possible VoyagerConfig json files. There isn't a ton of error
checking in the loader, so be careful to follow these guidelines.

```js
{

   // A path (relative to the location of this file) to the parent config
   // that config is first loaded, and any following configuration overwrites
   // any values set in the parent.
   //
   // This allows us to define common configuration in base.config.json
   // and specify values in client.config.json or server.config.json
   "parent": "path/to/parent.config.json",


   // Either "CLIENT" or "SERVER", determines the type of Application that runs
   "type": "CLIENT",


   // A path (relative to the location of this file) to the resource directory
   "resource_dir": "../resources"


}
```

# Example

## base.config.json
```json
{
   "resource_dir": "../resources"
}
```

## client.config.json
```json
{
   "parent": "base.config.json",
   "type": "CLIENT"
}
```

## server.config.json
```json
{
   "parent": "base.config.json",
   "type": "SERVER"
}
```

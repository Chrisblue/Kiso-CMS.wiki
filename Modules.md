# module.json

The module.json file inherits all the important data for configuring a module. The development of new modules usually starts with a new module.json file as it offers a simple scheme for planning your module.

> Having a misconfigured module.json file will lend CORE to deactivate your module and throw a **MISSCONFIGURED_MODULE Exception**. If this happens during the installation of a new module the entire package will be wiped out for security reasons.

## Data of module.json

```json
{
  "name": "MODULE_NAME",
  "controller": "MODULE_CONTROLLER.class",
  "cacheable": false,
  "package": {
    "title": "PACKAGE_NAME",
    "description": "PACKAGE_DESCRIPTION",
    "version": "PACKAGE_VERSION (FLOAT)",
    "author": "PACKAGE_AUTHOR",
    "dependencies": []
  },
  "routes": [],
  "panel": []
}
```

### name

The name of the module. During installation a folder with the modules name will be created at `/app/modules`. The name should be written in lowercase to maintain a consistent structure.

### controller

The controller is a class which will map all of it's functions to the routing system if specified in "routes" or "panel". Each module can have exactly one controller which is located in the class folder.

### cacheable

Decides if a module can have cache abilities. If enabled, static files will be created when accessing a route first. Caching times can be individually regulated using CORE.

# package
Package information mainly provides the necessary data for installation and updating.

### title
A user friendly version of your module's name.

### description
Describes your module.

### version
The version of your module. Don't forget to increase the number when updating your module to prevent confusion.

### author
The author of the module.
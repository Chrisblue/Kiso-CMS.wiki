# module.json

The module.json file inherits all the important data for configuring a module. The development of new modules usually starts with a new module.json file as it offers a simple scheme for planning your module.

> Having a misconfigured module.json file will lend CORE to deactivate your module and throw a **MISSCONFIGURED_MODULE Exception**. If this happens during the installation of a new module the entire package will be wiped out for security reasons.

## Data of module.json

```json
{
  "name": "MODULE_NAME",
  "controller": "MODULE_CONTROLLER.class",
  "cacheable": false,
  "package": {},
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

```json
  "package": {
    "title": "PACKAGE_NAME",
    "description": "PACKAGE_DESCRIPTION",
    "version": "PACKAGE_VERSION (FLOAT)",
    "author": "PACKAGE_AUTHOR",
    "dependencies": []
  }
```

### title
A user friendly version of your module's name.

### description
Describes your module.

### version
The version of your module. Don't forget to increase the number when updating your module to prevent confusion.

### author
The author of the module.

# routes

Contains an array with data about routes and their associated templates and functions, as well as optional configuration for permissions etc.

```json
{
  "function": "REQUIRED",
  "template": "OPTIONAL",
  "method": ["OPTIONAL"],
  "variables": ["OPTIONAL"]
}
```

### function

Binds a route to a specific function specified in the modules controller object. A route can be automatically called via `/ROOT/MODULE_NAME/FUNCTION`. This follows the specifications of module based route mapping which is the pillar of Kiso's main strucuture.

### template

Specifies the template used after the route is called. If no template is set, CORE will search for a template named after the called function. As a fallback for non-available templates, the placeholder template will be used. This event will also be logged.

### method

Normally, all routes will be accessible via GET. However, if you require a POST-request or both, you can specify these methods here.

### variables

In addition to any other parameters, an array of variables can be specified. They are treated as GET-Variables and follow a specific order: `/ROOT/MODULE_NAME/FUNCTION/VARIABLE N/VARIABLE N+1/VARIABLE ...`

# panel

Panel routes are only accessible via the administration interface. They are always capable of handling GET- and POST-requests and will automatically use the template associated with the function name. Unless normal routes, panel routes only have one optional parameter: The permission parameter.

```json
{
"function":"REQUIRED",
"permission":"OPTIONAL"
}
```

The permission is a combination of several characters:

**POS 1:**

`U : Associated with a certain user ID`

`G : Associated with a certain user_group ID`

`K : Associated with a key-representation`

**POS 2-X:**

`The ID-representation of the specified type of position 1.`

If no permission parameter is set, the panel route will be only accessible via Group ID 1 (Root)
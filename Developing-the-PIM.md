### Objective
Provide more end-to-end documentation providing patterns and tips about development of applications.

#### Functional specification
Just some rough inital ideas of what should be possible to do.

* Product groups
    * Create new
    * Edit
    * List
    * Delete

* Product basics
    * Create new
    * Edit
    * List
    * Delete

* Compound products / groups
    * Create new
    * See ingoing

#### Initial infrastructure

* Single project (Starcounter application, PIM.exe)
* Focus on running in the launcher (postponing standalone)

### Initial efforts
We'll take a different approach to InvoiceDemo. We'll illustrate another way to get the application up and running.

* We'll build and run the default Launcher ourselves
    * Clone it
    * Run it (Ctrl + F5)
    * See it at localhost:8080/launcher

* We'll start with
    * Creating menu item
    * Creating AppName / launchpad icon
    * Responding to search
    * More?

### Initial efforts: implementation

#### Cloning, building and running the default launcher
* git clone https://github.com/StarcounterSamples/Launcher.git
* With Visual Studio
    * Open \Launcher.sln in VS 2015.
    * Debug | **Start Without Debugging** (Ctrl + F5)
    * Close VS
* Or from the command line
    * Make sure `msbuild` is in the path (e.g. open Developer Command Prompt)
    * Run \Launcher\build.bat
    * Run \Launcher\Run.bat
* View the launcher running at `localhost:8080\launcher`

#### Add our application to the menu
* Create a project folder `wwwroot`
* Create a project folder inside `wwwroot` named `PIM`
* Inside `wwwroot\PIM`, create a new HTML file `AppMenuPartial.html`

```html
<template>
    <li>
        <a href="/pim">
            <i class="glyphicon glyphicon-tags"></i>
            <span>PIM</span>
        </a>
    </li>
</template>
```

* In `Program.cs`

```C#
using System;
using Starcounter;

namespace PIM {
    class Program {
        static void Main() {
            Handle.GET("/PIM/menu", () => {
                return new Page() { Html = "/PIM/AppMenuPartial.html" };
            });

            UriMapping.Map("/PIM/menu", UriMapping.MappingUriPrefix + "/menu");
        }
    }
}
```

* Run the application (e.g `F5 Start Debugging`)
* Refresh `localhost:8080\launcher`. The is now be a **PIM** menu item to the left.

Highlights / considerations:
* The `<a href="/pim">` link will invoke `localhost:8080/pim`. Thats where we'll eventually support our application.
* The reason for a `wwwroot\PIM` pattern (and not only store in `wwwroot`): we consider that more applications can come along. This pattern uniquly identify "our" resources. [Confirm: app team]
* The `UriMapping.Map("/PIM/menu", UriMapping.MappingUriPrefix + "/menu");`. It says: whenever the resource of the second argument is requested, blend it with what is returned from the first." [Confirm: app team]
* Heres [the commit](https://github.com/per-samuelsson/PIM/commit/80c202c1ef17c428e28f57296423ee5265698431) implementing this step.

#### Creating AppName / launchpad icon
* Find a suitable icon file. Put it `wwwroot\PIM`. I'm using `Products.jpg` here.
* In the same folder, create an `AppIconPartial.html` file:

```html
<template>
    <img src="/PIM/Products.jpg" style="width: 100%; height: 100%" />
</template>
```

* Create a `ViewModels` folder.
* Create a new file `AppNamePartial.json` in `ViewModels`:

```json
{
  "html": "/PIM/AppIconPartial.html",

  "name": "PIM",
  "description": "Simple Product Information Management application",
  "url": "pim"
}
```

* Update `Program.cs` to reflect this:

```C#
using System;
using Starcounter;

namespace PIM {
    class Program {
        static void Main() {
            Handle.GET("/PIM/menu", () => {
                return new Page() { Html = "/PIM/AppMenuPartial.html" };
            });

            UriMapping.Map("/PIM/menu", UriMapping.MappingUriPrefix + "/menu");

            Handle.GET("/PIM/app-name", () => {
                return new AppNamePartial();
            });

            UriMapping.Map("/PIM/app-name", UriMapping.MappingUriPrefix + "/app-name");
        }
    }
}
```

* Run the application (e.g `F5 Start Debugging`)
* Refresh `localhost:8080\launcher`. The is now be an icon representing your application.

Highlights / considerations:
* What service does this step mainly provide? How does it differ from menu? Is it mandatory? Why AppName and then "Launchpad" icon? We can improve here.
* **NOTE**: Property names in `AppNamePartial.json` is **case-sensitive** and must be **lowercase**. Otherwise, your app doesnt show in the launchpad. Issue raised here: https://github.com/StarcounterSamples/Launcher/issues/172
* Heres [the commit](https://github.com/per-samuelsson/PIM/commit/8a69b8f5ee3168aa515a04030d7cfaf9c7c0bc01) implementing this step.

### Introducing Product Types
At the heart of the PIM is the *product type*. In this next section, we'll introduce that in the model, the view and the viewmodel.

* Introduce the data model 
* Introduce the View and ViewModel basics and bind the model to it

### Introducing Product Types: the (database) model

* Introduce the class `ProductType`

Highlights / considerations:
* Heres [the commit](https://github.com/per-samuelsson/PIM/commit/b0d4726e4704199e89c2b51ff9733b657945b70a) implementing this step.

### Introducing Product Types: the view and viewmodel

To be written.

Highlights / considerations:
* Heres [the commit](https://github.com/per-samuelsson/PIM/commit/b205ef37a0bc9e79c43360056095e5cee3090d74) implementing this step.
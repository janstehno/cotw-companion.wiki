# How updates are created?

One of the most common questions I receive is why updates sometimes take several days or even weeks after new game content is released.

The answer depends heavily on the type of update being released.

A reserve update typically requires nearly every step described on this page, including data mining, asset creation, map processing, need zone collection, localization, and extensive data integration.

Smaller updates are usually much faster. For example, a weapon DLC may only require new icons, weapon statistics, translations, and basic data updates, while completely skipping map creation, need zone collection, and many other time-consuming tasks.

The workflow described below covers the full process for a major reserve update. Not every update requires every step, but this should provide a good overview of the work involved and why some updates take significantly longer than others.

A complete reserve update typically requires approximately **8–14 days of work**, depending on reserve complexity, the number of species, localization requirements, and need zone coverage.

# Important notes

Before diving into the process, there are two important things to understand.

### Data mining

Some information used by the app is not available through normal gameplay. To obtain these values, I use data-mining tool capable of extracting and decoding game files.

Examples include:

* Fur rarity values
* Minimum and maximum trophy score ranges
* Animal models
* Antler and horn models
* Fur textures

Without data mining, much of the information available in the app would simply not exist.

### Mod usage

For certain tasks, I use mods together with a dedicated save file.

Mods are never used for gameplay advantages. They are only used to assist with data collection and asset creation.

Examples include:

* Capturing animal profile images
* Creating icons and visual assets
* Efficiently collecting specific information

# The process

## 1. Data mining

The update process usually begins with extracting game files.

### Tasks

* Unpack newly added game files
* Extract fur information and rarity values
* Extract spawn percentages
* Extract trophy score ranges
* Extract animal models
* Extract fur textures
* Extract antler and horn models

### Result

This stage provides the raw data that later becomes the foundation of the app database and visual assets.

## Estimated time

Typically **`1 day`** for a reserve update.

The exact duration depends on the data-mining tool and how long it takes to extract all the information.

## 2. Blender asset processing

Once models and textures have been extracted, they must be reconstructed.

### Tasks

* Import extracted models into Blender
* Apply all relevant textures
* Assemble fur variations
* Assemble antler and horn variations
* Render reference images

### Result

The final images are used throughout the app for fur galleries, anatomy views, and other visual references.

### Estimated time

Typically **`1 or 2 days`** for a reserve containing around 12 new species.

This stage involves assembling models, applying textures, creating fur variations, and exporting final assets used throughout the app.

## 3. App data preparation

After gathering the raw information and visual assets, the data must be integrated into the app.

### Tasks

* Populate JSON data files
* Add animal, fur, reserve, weapon, etc. information
* Generate and validate supporting data
* Execute custom automation scripts

### Additional information collected in-game

Some information is gathered directly from gameplay:

* Latin species names
* Animal senses
* Taxonomy data
* Silver, Gold and Diamond trophy score thresholds
* Various gameplay statistics

### Result

Core data files become ready for use by the app.

### Estimated time

Typically **`4–6 hours`**

Custom scripts automate part of the process, but manual validation and data entry are still required.

## 4. Animal heads, icons, and other artwork

This stage focuses on creating the visual assets used throughout the application. The mods are used while gathering and creating this information.

### Animal head images

* Capture high-resolution profile images
* Process images in Photoshop
* Refine artwork in Illustrator
* Export final assets

### Icons

Icons include:

* Animal icons
* Reserve icons
* Weapon icons
* Caller icons
* Other UI graphics

Because the game no longer provides the animal icons in a convenient format, they must be captured manually, upscaled, and partially recreated in Illustrator.

### Mission data

Historically, mods were also used to complete missions and extract mission information. This is no longer part of the workflow, which is why mission information is often added later or may remain incomplete.

### Estimated time

Typically **`1–3 days`**

The exact duration depends on the number of new species, weapons, callers, and other visual assets that need to be recreated.

## 5. Map, buildings, and need zones

This is by far the most time-consuming stage of the entire update process.

### Map creation

#### Tasks

* Obtain map tile files
* Reconstruct the full map
* Process and clean map imagery
* Export multiple resolutions
* Generate tiles for different zoom levels

The final map displayed inside the app is not simply a screenshot from the game. It is rebuilt and optimized specifically for app usage.

### Building locations

#### Tasks

* Fully explore the reserve
* Record all building locations
* Export coordinates

This portion is relatively straightforward.

### Need zones

Need zones are the most time-consuming part of a reserve update.

#### Current process

* Join multiplayer servers
* Record need zone locations manually one by one
* Constantly switch between the game and editing tools
* Validate collected information
* Process collected data through custom scripts

While doing this I also populate the need zones data file.

### Result

The app receives:

* Building locations
* Need zone locations
* Need zone times
* Complete reserve map

### Estimated time

Typically **`3–5 days`**

Need zone collection represents the majority of the time spent during this stage and is currently the most time-consuming part of the entire update process. Once, I decided that exact locations would be better for players, more believable than simple polygons. Hence this part of the process. I plan to switch back to basic polygons to simplify this part significantly.

## 6. Localization

The app supports multiple languages, and each update requires translation work.

### Tasks

* Change the game language through Steam settings
* Launch the game
* Record translated names and descriptions
* Update localization files
* Repeat for every supported language

Some texts are not available directly in-game and must be translated separately.

### Estimated time

Typically **`1 day`**

Every supported language must be checked individually, requiring multiple game launches and manual verification.

## 7. Remaining content

After the primary update is complete, additional information is gradually added.

Examples include:

* Multi-mount information
* Downloadable content information
* Missing fur translations
* Information requiring harvested animals or map exploration
* Missions
* Other related data

This stage often continues even after the main update has already been released.

### Estimated Time

`Variable`

This content is often added gradually after the main update has already been released because some information can only be obtained through extended gameplay.

# Why updates cannot be released immediately?

Many players assume that having access to the game files means an update can be completed within a few hours. Unfortunately, data extraction is only a small part of the overall process.

Another important factor is that I do not receive early access to upcoming content. This means I cannot start collecting data, creating assets, or preparing updates before the official release date. Every part of the update process begins only after the DLC or game update becomes publicly available.

As a result, even if I already know what work will be required, I still have to wait for the release before I can access the files, explore the content, collect data, create assets, and verify everything myself.

A typical reserve update involves:

* Data mining
* Asset creation
* Blender work
* Photoshop work
* Illustrator work
* Script development
* JSON data integration
* Map generation
* Building collection
* Need zone collection
* Localization
* Testing and validation

Most of these tasks are highly customized and rely on workflows, scripts, and tools.

Because quality is a priority, I intentionally avoid using raw screenshots whenever possible. Many visual assets are manually rebuilt and refined to maintain a consistent appearance throughout the app.

# Can community members help?

I genuinely appreciate offers to help.

There are certain areas where assistance can be useful:

* Need zone time collection
* Trophy score threshold verification
* Translation corrections
* Gameplay-related information gathering

However, much of the workflow depends on custom tools, scripts, asset pipelines, and quality-control processes that only exist within the project itself.

Many of the gameplay-related details that could potentially be collected by the community are also obtained as a by-product of other update tasks. While working on maps, need zones, assets, translations, and testing, I naturally gather a large portion of that information myself.

As a result, additional data is always welcome, but it does not necessarily remove a dedicated step from the update process.

That said, collaboration is not impossible, and I am always open to discussing ideas and potential contributions.

# Final notes

The goal of the project is to balance update speed with quality.

I always aim to release updates as quickly as possible after new content becomes available, but not at the expense of accuracy, completeness, or overall quality.

Every update involves a trade-off between speed and refinement. My goal is to deliver new content quickly while still maintaining the level of quality and consistency that users expect from the app.

Because of that, major updates take time. I would rather spend a little longer validating information, creating proper assets, and ensuring everything works correctly than rush an update that contains missing content, inaccurate data, or unfinished assets.

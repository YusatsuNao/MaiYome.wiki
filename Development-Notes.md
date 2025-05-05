# ✴️ Welcome to The Development Notes

In here are the listed data, information if you want to edit and build it yourself

### Requirement
- Electron JS
- Node.JS
- ExifTool

### installation

- Clone Git
- Download & Place __ExifTool.exe__ including necessary files into __module/exiftool/exiftool.exe__
- __npm install__ ( make sure all necessary depedencies installed including Node.js )
- then, in __src/__ just __npm run start__
- For Packaging use __npm run package__</br>
※ For Note, for *package/make*, make sure not to use __.asar__ because the __sharp__ node_modules doesn't work inside __.asar__

### Files

<code>src/</code>
- app.html | Home Page
- tag_manager.html | Tag Manager Page
- MaiYome.js | Main.js
- MaiYome_bridge.js | Preload.js
- Package.json | config for the app
- CheckandMarkDuplicates.js | Child Processes for the Duplicate Finder
- forge.config.js | config for exporting the app

<code>src/userdata</code>
- main.db | The SQLite Database for the App containing metadata, tag, path, etc.  
- userdata/.thumbnails/ | This is the default folder to save the thumbnails.  
- userdata/backup_db/ | This is the default folder for backed up SQLite Database.  
- userdata/config/user_config.json | Default Config Information needed for the application.  
- userdata/config/import.json | This .json file is the list of the main PATH folder for Scanning.  
- userdata/tag/default.json | This .json file containing the tag list.

<code>src/module</code>
- ExifTool | put your exiftool.exe and their files here
- module_app_maiyome | this is a resources file including images, css and javascript

<code>src/module/module_app_maiyome</code>
- lang | multi-language .json file ( Currently not available )
- resources | images and css
- scripts | javascripts


# Installation

1. Go to __Releases__ page and download the latest version  
<code>🔵 MaiYome-{version}-win32-x64.7z</code>  
<code>🔵 Currently for installation *.msi*, *.exe* is not available yet</code>

2. Extract the .7z file to target folder you chosen
3. Start __MaiYome.exe__

# Setting Up

4. After __MaiYome.exe__ starts, it will generate the default __userdata__, this __userdata__ includes :  
<code>🔵 main.db</code> | The SQLite Database for the App containing metadata, tag, path, etc.  
<code>🔵 userdata/.thumbnails/</code> | This is the default folder to save the thumbnails ( refer to __Data Generated__ Wiki Page ).  
<code>🔵 userdata/backup_db/</code> | This is the default folder for backed up SQLite Database.  
<code>🔵 userdata/config/user_config.json</code> | Default Config Information needed for the application.  
<code>🔵 userdata/config/import.json</code> | This .json file is the list of the main PATH folder for Scanning ( refer to __Data Generated__ Wiki Page ).  
<code>🔵 userdata/tag/default.json</code> | This .json file containing the tag list ( refer to __Data Generated__ Wiki Page ).
5. After initialization, you can start importing your image for tagging


# Starting Up

6. Press <code>Import Selection</code> or <code>Import ALL</code>  
<code>🔵 Import Selection</code> | This will Import "ALL IMAGES" inside a Folder ( if there is a subfolder inside that, it won't be indexed ).  
<code>🔵 Import All</code> | This will Import "ALL IMAGES" inside a Folder and all subfolder inside chosen Folder


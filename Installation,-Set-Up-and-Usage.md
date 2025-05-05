# ✴️ INSTALLATION

1. Go to __Releases__ page and download the latest version  
<code>🔵 MaiYome-{version}-win32-x64.7z</code>  
<code>🔵 Currently for installation *.msi*, *.exe* is not available yet</code>

2. Extract the .7z file to the target folder you chosen
3. Start __MaiYome.exe__

# ✴️ SETTING UP

4. After __MaiYome.exe__ starts, it will generate the default __userdata__, this __userdata__ includes :  
<code>🔵 main.db</code> | The SQLite Database for the App containing metadata, tag, path, etc.  
<code>🔵 userdata/.thumbnails/</code> | This is the default folder to save the thumbnails.  
<code>🔵 userdata/backup_db/</code> | This is the default folder for backed up SQLite Database.  
<code>🔵 userdata/config/user_config.json</code> | Default Config Information needed for the application.  
<code>🔵 userdata/config/import.json</code> | This .json file is the list of the main PATH folder for Scanning.  
<code>🔵 userdata/tag/default.json</code> | This .json file containing the tag list.
5. After initialization, you can start importing your image for tagging


# ✴️ IMPORTING

6. Press <code>Import Selection</code> or <code>Import ALL</code>  
<code>🔵 Import Selection</code> | This will Import "ALL IMAGES" inside a Folder ( if there is a subfolder inside that, it won't be indexed ).  
<code>🔵 Import All</code> | This will Import "ALL IMAGES" inside a Folder and all subfolder inside chosen Folder.  
<code>🟡 Import Folder Refresh</code> | When you import using Import Selection / Import All, it will list all of the folder based on the SQLite database PATH containing images, you also can insert a custom folder path you want to scan for new files by opening the <code>userdata/config/import.json</code>.  
<code>⚠️</code> | After Importing, if you have a duplicated files based on <code>Filename / File Path / MD5</code>, it will show as a warning modal, you can <code>Cancel</code> to skip those duplicates, <code>Import All</code> to import including duplicates, or <code>Proceed</code> to replace the <code>Filename / File Path / MD5</code>.
7. Importing Process  
<code>➡️</code> | Importer will search all images and will FETCH all the <code>Metadata</code> and then will be inputted into the SQlite Database.  
<code>➡️</code> | After data is inputted, a thumbnails will be generated based on the RAW images from the original PATH and will be saved in <code>userdata/.thumbnails/</code> folder
8. And You're Done Importing

# ✴️ CREATING TAG

9. Before you start Tagging an image, You need to input the tag first, by opening the __TAG Manager__ on the Menu in the Title Bar
10. in the currently loaded <code>default.json</code>, add your custom tag.  
<code>🔵 TAG Header</code> | Currently this app doesn't support a custom header tag ( in future version I probably will add it ), currently the header tag available is using default __Booru__ structure mainly, which is :  
<code>➡️ c${val} - Copyright</code> | This header is for copyright, like : title, source, company etc.  
<code>➡️ h${val} - Character</code> | This header is for character name.  
<code>➡️ a${val} - Artist</code> | This header is for an artist name.  
<code>➡️ g${val} - General</code> | This header is for a general tag like hair color, eye color, camera view, etc.  
<code>➡️ s${val} - Others</code> | This header is for misc tags, other than above.  
<code>🔵 TAG File</code> | other than <code>default.json</code>, you can create other tag list to separate one tag with other tag file, like : <code>anime.json</code> or something
11. After you input all the tags, now let's start taggin'

# ✴️ TAGGING

12. in Home Page, you can select your Image and start Tagging by inputting __Tag Name__ inside <code>Apply Tag</code> input box, then :  
<code>🔵 Reapply Tag</code> | This will reset the selected TAG List and will be replaced with the current tag in the input box.  
<code>🔵 Add Tag</code> | This will add new tag into the selected items based on the tag listed inside the input box.  
<code>🔴 Remove Tag</code> | This will remove tag of the selected items based on tag listed inside the input box.  
<code>🔴 Reset Tag</code> | This will reset currently selected item's tag

# ✴️ TAG FILTER

13. There are 2 input box for filtering, and those are : 
<code>🔵 SEARCH Tag</code> | Input the name of tag inside this input box to search all items containing TAG listed here, but you also can search <code>file name</code> or <code>md5</code> directly in here buy typing <code>name:{val}</code> or <code>md5:{val}</code>.  
<code>🔴 RESTRICT Tag</code> | Input list of tag you don't want to see in the items generated

# ✴️ FINGERPRINTING & DUPLICATES

14. in the Title Bar Menu, there are 2 buttons, with this function :
<code>🔵 GENERATE Fingerprint & Duplicates</code> | This will generate a fingerprint based on the image visual and will be saved in the warnings data and will mark a <code>DUPLICATE</code> if there is a duplicates.  
<code>🔵 RESET Fingerprint & Duplicates</code> | This will reset entire data's fingerprint and duplicates

# ✴️ IMAGE VIEWER

15. Built-in Image Viewer is available by double clicking the items, and using Escape button the close the Viewer

# ✴️ COMPARE / IMAGE COMPARATOR

16. If you select 2 Items using CTRL + {left click} / Shift + {left click}, and press <code>Compare</code>, it will show Image Comparator, and you can see the image differences using that

# ✴️ TAG EXPORT

17. There are options to Backup / Export your Tag, these are the options:  
<code>🔵 Backup Database</code> | This will backup your .db (SQlite database) to <code>userdata/backup_db/</code>  
<code>🔵 Export All Tags to JSON File</code> | This will backup all of your Tags from the SQLite items, into their own folder with MD5 Attached for easy ID.  
<code>🟠 Export CLEAN to File / Selection</code> | This will EXPORT CLEAN Tag ( without a header ) directly to a file using ExifTool.  
<code>🟠 Export RAW to File / Selection</code> | This will EXPORT RAW Tag ( with a header ) directly to a file using ExifTool.  
<code>⚠️</code> | For note, 4 buttons for Export to File is disabled using .CSS, you can enable it through DevTools, this is not recommended because this will change image file's MD5

# ✴️ ENTRY or DATA DELETION

18. When you Select Item/Image, for example if there is a Duplicate or Image you don't want, you can delete those items with :  
<code>🔵 Remove Entry</code> | This will only remove entry from the SQLite Database / App.  
<code>🔵 Remove File</code> | This will remove both File into Recyle Bin and it's entry from the SQLite Database/App  

# ✴️ OTHER FUNCTION

19. Verify Image Existence
- This will check whether the real file of the item is exist or not, if not it will flags it as <code>⚠️ File Missing</code> and will be greyed out.
20. RESET DATABASE
- ⚠️ THIS WILL RESET THE SQLITE DATABASE, BE CAREFUL WITH THIS BUTTON
21. FILTER
<code>🔵 EXCLUDE {VAL}</code> | This will check what tag should exclude in the Image List on the launch.  
<code>🔵 ERROR</code> | This will show all items with missing RAW File / Source File.   
<code>🔵 NO TAG</code> | This will show all items with no tags.  

-----
# ✴️ ABOUT THE DATA
<code>userdata/config/user_config.json</code> - Json File for Configuration
```
{
  "version": "MaiYome v1.0β",
  "language": "en-US",  
  [↳] Multi-Language value, currently not usable yet, just ignore it for now
  "db_serve": "LOCAL", 
  [↳] Change this LOCAL to use "db_name" local database, or CLOUD to use "cloud_path" / cloud storage server.
  "db_name": "userdata/main_remote.db", 
  [↳] default path for local database
  "cloud_path": "D:\\Server\\main_remote.db", 
  [↳] This is there your database will be saved on cloud, usually if you want to save it in a Google Drive/Mega or something like that.
  "thumbnail_path": "userdata/.thumbnails", 
  [↳] default Folder for saving thumbnails generated by the app, if you want a custom path, make sure to use programming path like "cloud_path" above.
  "fingerprint_hash": "64", 
  [↳] This will determine how long the generated fingerprint HASH, the longer/higher the HASH, the longer for the program to process the duplicates
  "duplicate_sensitivity": "1", 
  [↳] This is the determine how sensitive the program will be for searching a Duplicates, typical is 0.995 to 1.0/1.
  "default_booru_search": "", 
  [↳] Ignore this, currently not in-use yet.
  "default_filter": "s$others", 
  [↳] This is the default tag to filter out in item generation.

  [IGNORE VALUE BELOW]
  "gallery_type": "horizontal",
  "gallery_item_show__type": "ERR",
  "gallery_item_show__sorter": "date_imported",
  "gallery_item_show__order": "desc",
  "gallery_item_show__default": ""
}
```
<code>userdata/config/import.json</code> - List of Exported Tag Database in item's folder
```
[
  {
    "md5": "19851cb1c5addc1958108ccbaaeeff35", 
    [↳] THIS IS MD5 of the File
    "clean_tag": "genshin_impact, kirara_(geshin_impact), blonde_hair, green_eyes, 1girl, sfw", 
    [↳] THIS IS a CLEAN TAG without a header
    "raw_tag": "c$genshin_impact, h$kirara_(genshin_impact), g$blonde_hair, g$green_eyes, g$1girl, s$sfw" 
    [↳] THIS IS a RAW TAG with a header
  }
```
<code>userdata/tag/default.json</code> - Example of Tag List
```
[
  "c$original",
  "c$isekai_nonbiri_nouka",
  "c$zenless_zone_zero",
  "c$arknights",
  "c$azur_lane",
  "a$emyo",
  "h$Joumae_Saori",
  "h$Rikuhachima_Aru",
  "h$Kurodate_Haruna",
  "g$brown_hair",
  "g$orange_hair",
  "g$yellow_eyes",
  "g$bangs",
  "g$elf",
  "g$dress",
  "g$long_dress",
  "g$skirt",
  "s$sfw",
  "s$nsfw",
  "s$unknown",
  "s$screenshot",
]
```





## Base Class
* CBobject
* CBsection

## UI
### Resources 
* Project.UI.Data.Sections (Array)
* Project.UI.targetcontent (String)
* Project.UI.selected (Jquery)
* Project.Actions (JSON) 

### Class
* Core
* CBUtil

### Structure Folder
    /components
    |   |--- core
    |   |--- images
    |   |      |--- lib 
    |   |      |--- lib_external #Utilities used by the component (editor) 
    |   |--- text
    |   |      |--- lib          #Utilities used by the component (editor)
    |   |      |--- lib_external #Utilities used by the component (editor) 
    |   |--- questions           #interactive components
    |   |      |--- queries
    |   |      |--- truefalse
    |   |      |--- multiselect
    |   |      |--- imageselect
    |   |      |--- ...
    |   |--- media                #multimedia components
    |   |      |--- audio
    |   |      |      |--- lib           
    |   |      |      |--- lib_external  #codecs or other utilities 
    |   |      |--- video
    |   |      |      |--- lib    
    |   |      |      |--- lib_external  #codecs or other utilities 
    |   |      |--- flash
    |   |             |--- lib    
    |   |             |--- lib_external  #codecs or other utilities 
    |   |--- 3party                 #other components
    |         |--- text
    |         |--- media
    /js
    |   |--- lib            #libraries created by the project
    |   |--- lib_external   #External libraries used like "jquery"
    /themes                 #Editor theme
    |   |--- editor
    |   |      |--- default
    |   |             |--- css  # stile sheet for the frontend theme
    |   |             |--- img  #images of the theme 
    |   |--- books
    |          |--- default
    |                 |--- css
    |                 |--- img
    /templates
    |   |--- default
    |          |--- css
    |          |--- img
    /doc

## Create Component

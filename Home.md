############
May 7, 2015
############
*****
Created aem project using archetype:
aem-project-archetype version 10
-Intellij did not properly create the archetype
-Created in Eclipse with no problems, then imported to Intellij and it worked fine
*****
Added Require.js to /etc/designs/apps/clientlib-vendor/js/vendor
Added require-configuration.js file to /etc/designs/apps/clientlib-vendor/js 
#This is used to include jquery as a module for requirejs
#For more information see http://requirejs.org/docs/api.html#define
modified js.txt:
----------------------------
#base=js
vendor/require.js
require-configuration.js
----------------------------
*****
Had to ensure requirejs was loaded first, so added it to the headlibs.html file at /apps/apps/components/structure/page/partials
----------------------------
<sly data-sly-use.clientLib="/libs/granite/sightly/templates/clientlib.html" data-sly-call="${clientLib.js @ categories='cssId.vendor'}" data-sly-unwrap/>
----------------------------
*****
This required jquery as a dependency, updated the .content.xml file at /etc/designs/apps/clientlib-vendor see below:
----------------------------
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:cq="http://www.day.com/jcr/cq/1.0" xmlns:jcr="http://www.jcp.org/jcr/1.0"
    jcr:primaryType="cq:ClientLibraryFolder"
    categories="[cssId.vendor]"
    dependencies="[jquery]"
    />
----------------------------
See http://requirejs.org/docs/jquery.html for more info
*****
Created a test component to ensure requirejs works
*****
Decided to use "require" instead of "requirejs"
see http://stackoverflow.com/questions/13605600/requirejs-difference-between-requirejs-and-require-functions
############
May 11, 2015
############
### Emberjs and AEM
*****
## Getting Started
Follow the tutorial from RequireJS and AEM 6. KISS.
## Getting Emberjs
Download Emberjs and Template Compiler(I used debug version 1.11.3)
## Setup Emberjs

Under etc/designs/apps create folder structure and files here

----------------------
image of clientlib-ember
----------------------
I could have put the ember files in the same clientlib-vendor that contained the require js files but I made them independent, so they could be loaded at different times.
## Add Some Content
Upload two images into the dam
I used an image of the Enterprise and the Millennium Falcon.
This is the paths created by the dam for each file:
* /content/dam/content/MFalcon.jpg 
* /content/dam/content/Enterprise.jpg

Vlt down these files and add the folder containing these images to ui.content/src/main/content/jcr_root/content/dam/content 

These assets will now be available when we build the project.
## Setup AEM
# Component
Created new component named embercomponent (I copied testcomponent [from require js tutorial] and renamed)
Created folder structure and files

---------------------------

image of embercomponent

---------------------------

# Wire it up
Add this below the line that contains cssId.vendor (from requirejs tutorial) in headlibs.html
```HTML
<sly data-sly-use.clientLib="/libs/granite/sightly/templates/clientlib.html" data-sly-call="${clientLib.js @ categories='cssId.ember'}" data-sly-unwrap/>
```






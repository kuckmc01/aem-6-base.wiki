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
#### Emberjs and AEM
*****
### Getting Started
Follow the tutorial from [RequireJS and AEM 6. KISS](http://labs.sixdimensions.com/blog/2015-05-08/requirejs-kiss/). 
### Getting Emberjs
Download [Emberjs and Template Compiler](http://emberjs.com/builds/#/release) (I used debug version 1.11.3)
### Setup Emberjs

Under etc/designs/apps create folder structure and files here

----------------------
![](http://i.imgur.com/Nc27qwr.png)
----------------------

I could have put the ember files in the same clientlib-vendor that contained the require js files but I made them independent, so they could be loaded at different times.

Inside .content.xml add/change 
```XML
    categories="[cssId.ember]"
    dependencies="[jquery]"
```
Inside js.txt add/change
```
#base=js

vendor/ember.debug.js
#used for client side compilation
vendor/ember-template-compiler.js
#create ember as a require module
vendor/require-ember.js
```

### Add Some Content
Upload two images into the dam
I used an image of the Enterprise and the Millennium Falcon.
This is the paths created by the dam for each file:
* /content/dam/content/MFalcon.jpg 
* /content/dam/content/Enterprise.jpg

vlt down these files and add the folder containing these images to ui.content/src/main/content/jcr_root/content/dam/content 

These assets will now be available when we build the project.
### Setup AEM
## Component
Created new component named embercomponent (I copied testcomponent [from require js tutorial] and renamed)
Created folder structure and files

---------------------------

![](http://i.imgur.com/Axp7q3E.png)
---------------------------

Inside .content.xml add/change
```
categories="[cssId.test]
```

Inside js.txt add/change
```
#base=js
ember-test.js

app.js



```

# App.js
This contains the Ember app.

Add the following code:

```javascript

//shared variable between spaceships/spaceship routes
var spaceships;

App = Ember.Application.create({
    rootElement: '#ember-container'
});

App.Router.map(function() {
    // put your routes here
    this.resource('spaceships', function(){
        this.resource('spaceship', {path: ':spaceship_id'});
    });
});

App.IndexRoute = Ember.Route.extend({
    model: function() {
        return '';
    }
});
App.SpaceshipsRoute = Ember.Route.extend({
    model: function() {
        //get content from backend
        var path = CQ.HTTP.noCaching(CQ.HTTP.getPath()+'/jcr:content/par/embercomponent/jcr:content/json.json');
        var jcrContent = CQ.shared.HTTP.eval(path);
        spaceships = JSON.parse(jcrContent.json);

        return spaceships;
    }
});
App.SpaceshipRoute = Ember.Route.extend({
    model: function(params) {
        return spaceships.findBy('id', params.spaceship_id);
    }
});
App.SpaceshipController = Ember.Controller.extend({
    isEditing: false,
    isEditable: (CQ.WCM.getMode() == 'edit'),
    actions: {
        edit: function() {
            this.set('isEditing', true);
        },
        doneEditing: function(){
            this.set('isEditing',false);
            //update backend
            var path = CQ.HTTP.getPath()+'/jcr:content/par/embercomponent/jcr:content';
            var params = {'json':JSON.stringify(spaceships)};
            var serverResponse = CQ.utils.HTTP.post(path,null,params,this);
            if(CQ.utils.HTTP.isOk(serverResponse)){
                CQ.Notification.notify('Update','Ok',.5,true);
            }else{
                CQ.Notification.notify('Update','Failed',.5,true);
            }
        }
    }
});


```

# embercomponent.html
This contains the templates.  For now, will just be using client side templating.  This method is the slowest but the easiest to get started.

```HTML

<div class="container-fluid" id="ember-container"></div>

    <script type="text/x-handlebars">
        <div style="margin-bottom:15px;">
            <ul class="nav nav-tabs">
                <li role="presentation">{{#link-to 'index'}}Home{{/link-to}}</li>
                <li role="presentation">{{#link-to 'spaceships'}}Spaceships{{/link-to}}</li>
            </ul>
        </div>

        {{outlet}}
    </script>

    <script type="text/x-handlebars" data-template-name="index">
        <div class="jumbotron">
            <h1>Spaceship Collection</h1>
            <p>A collection of spaceships.</p>
            <p>{{#link-to 'spaceships' class="btn btn-primary btn-lg"}}See Collection{{/link-to}}</p>
        </div>
    </script>

    <script type="text/x-handlebars" data-template-name="spaceships">
        <div class="row">
            <div class="col-xs-6 col-md-6">
                <ul class="list-group">
                    {{#each this as |item|}}
                    <li class="list-group-item">
                        <p>
                            {{#link-to 'spaceship' item }}
                                <h3>{{item.series}} : {{item.title}}</h3>
                            {{/link-to}}
                        </p>
                    </li>
                    {{/each}}
                </ul>
            </div>
            <div class="col-xs-6 col-md-6">
                {{outlet}}
            </div>
        </div>

    </script>

    <script type="text/x-handlebars" data-template-name="spaceship">
        {{#if isEditable}}
            {{#if isEditing}}
            {{partial 'spaceship/edit'}}
            <button {{action 'doneEditing'}}>Done</button>
            {{else}}
            <button {{action 'edit'}}>Edit</button>
            {{/if}}
        {{/if}}

        <div class="thumbnail">
            <img src="{{model.image}}" alt="{{model.title}}">
            <div class="caption">
                <h3>{{model.title}}</h3>
                <h5>{{model.series}}</h5>
                <p>{{model.description}}</p>
                <p>Weapon systems</p>
                <ul>
                    {{#each model.weapons as |weapon|}}
                    <li><p>{{weapon}}</p></li>
                    {{/each}}
                </ul>
            </div>
        </div>
    </script>

    <script type="text/x-handlebars" data-template-name="spaceship/_edit">
        <p>{{input type="text" value=model.title}}</p>
        <p>{{input type="text" value=model.series}}</p>
        <p>{{textarea value=model.description}}</p>
    </script>

```

## Wire it up
Add this below the line that contains cssId.vendor (from requirejs tutorial) in headlibs.html
```HTML
<sly data-sly-use.clientLib="/libs/granite/sightly/templates/clientlib.html" data-sly-call="${clientLib.js @ categories='cssId.ember'}" data-sly-unwrap/>
```




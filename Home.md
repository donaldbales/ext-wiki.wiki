# What I Know About ExtJS5
* API Docs: http://docs.sencha.com/extjs/5.1/5.1.0-apidocs/#!/api

## Must Have Browser Plugins
### Chrome
* Chrome Clear Cache http://bit.ly/1o27cJR
* JSONView http://bit.ly/1hvTe0r
* POSTMan2 http://bit.ly/18JpMha
* POSTMan3 https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop
* POSTMan Interceptor https://chrome.google.com/webstore/detail/postman-interceptor/aicmkgpgakddgnaphhhpliifpcfhicfo

## HOWTO Generate a Workspace
    cd </path/to/ext-release>
    sencha generate workspace </path/to/workspace>

for example:

    cd /htdocs/ext-5.1.0
    sencha generate workspace \test

## HOWTO Generate an Application
    cd </path/to/ext-release>
    sencha generate app <AppName> </path/to/workspace/AppName>

for example:

    cd /htdocs/ext-5.1.0
    sencha generate app TestApp \testworkspace\TestApp

***

    Sencha Cmd v5.1.3.61
    [INF] Processing Build Descriptor : default
    [INF] Loading app json manifest...
    [INF] Appending content to C:\testworkspace\TestApp/bootstrap.js
    [INF] Writing content to C:\testworkspace\TestApp/bootstrap.json

Next, run the web server from a command window:

    sencha web -port 80 start

Now, to access it for development use this URL:

    http://localhost/testworkspace/TestApp/

## HOWTO Generate a View
    cd </path/to/app-root>
    sencha generate view <viewDirectory>.<ViewName> 

for example:

    cd /htdocs/MyApp
    sencha generate view myview.MyView

## HOWTO Generate a Model
    cd </path/to/app-root>
    sencha generate model <comma delimited list of field names> -n <modelDirectory>.<ModelName> 

for example:

    cd /htdocs/MyApp
    sencha generate model id,firstName,lastName,genderId,birthDate mymodel.MyModel



## Conventions
* The top-level namespaces and the actual class names should be CamelCased. Everything else should be all lower-cased. 
* Method and variable names should always be in camelCased. This also applies to acronyms.
* Static class properties that are constants should be all upper-cased.
* When creating a new UI class, the decision must be made whether that class should own an instance of a Component, or to extend that Component. It is recommended to extend the nearest base class to the functionality required. 


## app.json
* If you modify app.json you must export it to bootstrap.json by issuing: 

    `sencha app refresh`

* Modify `classpath` to add any shared directories

for example:

    "classpath": "${app.dir}/app,${workspace.dir}/shared",

## Ext
* To define a class:

    `Ext.define(className, members, onClassCreated);`

* To define class properties and methods add `statics: {}` to the config obj:
  
for example:

    Ext.define('the class name', {
        requires: ['Ext.window.MessageBox'],
        statics: {
            aProperty: 'This property is a string',
            aMethod: function() {
                Ext.Msg.alert('A Title', 'A method!');
            }
        }
    });

* To define a singleton, add `singleton: true,`

* To instantiate a class:

    `var anInstance = Ext.create(<class name>, <config object>);`

* To instantiate a class by xtype:

    `var anInstance = Ext.widget(<xtype name>, <config obj>);`

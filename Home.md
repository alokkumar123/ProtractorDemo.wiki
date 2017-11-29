# ProtractorDemo
These are some steps for setting up protractor- jasmine frameowk

As we will use eclipse for writing our code
First go through this documents and installation of protractor http://www.protractortest.org/#/
1- Install node js in your system
2- Create a JavaScript project in your eclipse IDE
3- Install tern in your eclipse from market place
      tern : It is used for interrcting javscript code
4- Now Rright click on your priject > configure > convert Into tern Project
    or go properties > javascript > tern > Modules
5- You will see a window , select Protractor, Jasmine , grunt and nodejs from the checkboxes
    Protractor : E2E test framework for Angular apps
    Jasmine: Behavior-Driven JavaScript
    Grunt : Grunt is the JavaScript Task Runner
    NodeJS : Server   
6- Now go to the workspace of your project and open cmd 

7- Install node_modules by these command
   npm init y : will create package.json < all the depecdencies are ste here for project>
   npm install : will create node_modules
8- Create conf.js file as given above in project 
9- Right click on conf.js > run configurations  
10- Go to Protractor > right click > click on new
11- Now Go to New_Configuration 
12- Mention Project Name
13- In Main Tap
  > Protractor config file 
    > ${workspace_loc:/Your_Project_Name/Conf.js} or select from browse Workspace
  > Working Directory
    >${workspace_loc:/Your Project Name} : or select from browse Workspace
14- In Protractor tab
   > Protractor lib/cli.js file
     > ${workspace_loc:/Your Project Name/node_modules/protractor/built/cli.js} 
   > Node.js Install
     > select node js  server from here

Note : Select node Js from Eclipse as some time Native node.js doesnot work

15- If all goes fine > click on run button




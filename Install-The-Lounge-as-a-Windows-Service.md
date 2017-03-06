I don't like starting and stopping The Lounge from a node.js command prompt window because it's cumbersome and I sometimes forget and close it, thus disconnecting myself.

We can use https://github.com/coreybutler/node-windows#windows-services to create and manage The Lounge as a Windows Service. 

Simply run the following from a node.js command prompt:

`npm install -g node-windows`

Then we will make a new file in notepad called createTheLoungeService. Remember to save as a .js file. You can save this file anywhere you like.

The contents of said file are:

`var Service = require('node-windows').Service;`

`// Create a new service object`

`var svc = new Service({`
  `name:'The Lounge',`
  `description: 'The Lounge IRC Web Client',`
  `script: 'C:\\Users\\USERNAME\\AppData\\Roaming\\npm\\node_modules\\thelounge\\index.js'`
`});`

`// Listen for the "install" event, which indicates the`

`// process is available as a service.`

`svc.on('install',function(){`
  `svc.start();`
`});`

`svc.install();`

**_Replace USERNAME with your username in the \\unc\\path_**
Yes, those are intentional double \\'s in the script.

Now, from a **non** node.js command prompt, call the createTheLoungeService.js file. 

Ex: C:> C:\users\USERNAME\desktop\createTheLoungeService.js

Remember to replace USERNAME with your username.

You've now created a service called The Lounge you can start/stop from the services.msc management console.
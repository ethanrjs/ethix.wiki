Welcome to the https://ethix.sh Wiki page! These pages will help you understand the mechanisms behind Ethix and learn how to create applications and your own projects.

# Cloning

Make sure you have `bun` for JavaScript installed (https://bun.sh)
```bash
curl -fsSL https://bun.sh/install | bash
```

To run the project locally, run these commands:
```bash
git clone https://github.com/ethanrjs/ethix/
cd ethix
bun install
bun run dev
```

The project will run at http://localhost:6543

# Understanding ETHIX 

Ethix is about as much an actual operating system as [The Windows 93 Project](http://www.windows93.net/). It uses asynchronous calls to `IndexedDB` as a database to store localized applications, images, and other data. Different components of the operating system are managed through different `Manager` files in the `js/` folder.

## Startup

When starting, the DOM loads, then the `ScriptLoader` file creates a call to the server asking it to fetch all scripts in sub directories from `public/apps/`. The JS file for these applications will register the rest of the files in the folder of the application to fully integrate it into the operating system. The HTML from the project is injected into the end of the <body>.

After loading the scripts, the operating system initializes different modules, such as the Application/Window manager, Sound Effect Engine, and Application Storage.

Applications beginning with `ethix-` are integrated directly into the Ethix application. Packages with this naming scheme not created by official Ethix developers will be rejected / removed from the package repository (coming soon).

# Creating an Application

[ TODO, after creating application repository ]

After creating your package, you can have it published to the Ethix Package Repository (Coming Soon). The packages can be installed and managed through the command line / upcoming App Store. The development process will look something like this:

1. Initialize a project locally using the upcoming bunx runner.
2. Upload your project to the cloud [Ethix will be entirely cloud based, so there will be no need to clone the entire repository]
3. Execute a command to upload your project
4. Unapproved projects will have a long name and will not be installable by other users
5. When finished, you can submit your project with its unique identifier to be approved by the Ethix Administration team. The project must contain content that can be displayed within reason on ethix.sh, and should not have any code that exploits any form of vulnerability or would be considered malicious.
6. You will be notified once a decision is made on your project, most likely accepted. The 'team' will check the application submissions every day. 

# TODO

[ ] Create application.yml schema
[ ] Create YML parser and handler for applications
[ ] Allow for more syntactic sugar for the HTML & css inside of apps (switching from direct ID selectors -> general selectors)
[ ] Split `ApplicationManager` -> `ApplicationManager` & `WindowManager`
[ ] Create the package manager
[ ] Create the package repository
[ ] Create a command for initializing packages in the repository
[ ] Create a command for uploading packages to the repository
[ ] Create a backend for administrators to approve and deny packages with reasons
# What is KeeAnywhere?
KeeAnywhere is a KeePass 2.x plugin (> 2.30, upcoming in early 2016) that provides access to cloud storage providers (cloud drives) like OneDrive, Dropbox or Google Drive. The main goal is to offer a simple UI while integrating deeply into KeePass. This covers all kind of users: novices, experienced and power users.

Key features:
* Support for multiple cloud storage providers (OneDrive, Dropbox, Google Drive)
* Support for multiple accounts for each cloud storage provider
* Open/Save databases with a feature rich user interface
* Easy and intuitive configuration
* Access to cloud stored databases via URL ("Open from URL"/"Save to URL")
* Full support of recent files list
* Deep integration into KeePass' core functions (synchroniziation, triggers, scripting, etc.)
* No need for technical configuration entries in a database
* No need to have cloud storage provider's native client be installed

Move on to the [screenshots](Screenshots) page to see KeeAnywhere in action.

[Download](https://github.com/Kyrodan/KeeAnywhere/releases) KeeAnywhere and try it by yourself.

# What is KeeAnywhere **not**?
KeeAnywhere is **not** another synchronization plugin. KeePass itself provides many ways of synchronization so this topic is out of scope. In my opinion the user does not want synchronization in first place: the user wants simple access to his databases in the cloud. Advanced users may request disconnected (offline) access to his databases (with later syncing to the cloud) or have demand for a database backup strategy: these are topics I keep in mind and resepct in ongoing development. The vision is to create THE ULTIMATE CLOUD PLUGIN for KeePass.

# Why another plugin?
Many so called "sync-plugins" encapsulate the access to cloud drives under the hood: you have to keep a local copy your database and configure a synchronization relationship. While this is at first glance a simple solution it lacks advanced features (especially beacuse of the missing possibility to access a database via a URL). Additionally none of these plugins provide a user interface for picking a database from the cloud drive. So the simple approach leads to the need to read documentation at first.

On the other side there is KeeCloud which offers URL-Style database paths. While also missing a database picker user interface this plugin integrates well in KeePass' core functions. But to configure this plugin a technical knowledge is assumed. Therefore this plugin is hardly usable for not so experienced users and lacks full multi-account support.

# Why not use the native client's folders directly in KeePass without a plugin?
Modern cloud drives are more than just a simple file storage. Many of them provide file versioning and backups. The way KeePass standalone handles file integrity compromises these goals: it is creating a temporary file, deleting the original (production) and renaming the temporary file to the new production file. This is called "transacted file writes" and can be configured in options. While this is a very good behavior for any kind of non-versioning file systems, it is suboptimal for modern cloud drives.

Additionally most of the cloud provider's native clients do not support multiple accounts.

# What is the current state?
The current state is **ALPHA** which means this project is in a very early phase and not production ready. A spike to show the vision is already done and everyone can take a look at it. Under the hood - the source code - a lot of work still need to be done. Currently only OneDrive is provided - others follow when the code base is stable.

# How can I contribute?
Everyone is invited to contribute - every help is welcome.

How can **you** help:
* You are a user? Test, test, test and write bug reports.
* You have an idea? File a feature request.
* You can code? Read the [code guidelines](SourceCodeGuidelines), fork the respository, complete a feature request/fix a bug and create a pull request.

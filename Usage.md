# 🎉Let's learn how to use PyRcEdit correctly.

**We think you followed our guide and installed PyRcEdit on your system. If not please proceed to that section [here](https://github.com/pixcapsoft/PyRcEdit/wiki/home)**

## Now it's time for dive into the tool...

1. You can see all available commands by typing,
```bash
pyrcedit -h
```
this will print out all commands and their usage. However, in here we learn them deeply.

----

### Changing the versions of the file

In PE file there is two versions. One is *FileVersion* other one is *ProductVersion*. You can change these two by running these commands:
```bash
pyrcedit --set-file-version 1.2.3.4
pyrcedit --set-product-version 1.2.3.4
```
This will change your both version to 1.2.3.4
![Changed versions](https://github.com/user-attachments/assets/916cd1c1-5b71-458b-8a71-43f22f41ee1c)

----

### Change the icon

Every PE file has icon. If not, windows showing default icon. You can edit this by using `--set-icon` command
```bash
pyrcedit --set-icon <path-to-ico-file>
```
**Note:** Only `.ico` file can be added to the icon. Use some image to icon converter for get .ico file.

----

### View/Change other information's

In PE files not only versions and icon, there are more information's stored. Such as `string-names` in [here](https://learn.microsoft.com/en-gb/windows/win32/menurc/versioninfo-resource?redirectedfrom=MSDN). You can view/change them by using following commands.
```bash
pyrcedit --get-version-string CompanyName
pyrcedit --get-version-string FileDescription
pyrcedit --get-version-string LegalCopyright
```
Above commands will show you what are the current values in the file. After that you can change them.
```bash
pyrcedit --set-version-string CompanyName <Your-Company-Name>
pyrcedit --set-version-string FileDescription <You-Description>
pyrcedit --set-version-string LegalCopyright <Your-Copyright>
```

----

### Change run as who?

You know some software's asking for admin privileges when you run them. They are asking it for process something in the software. But if you don't want them to ask it or you want some file ask admin permission you can edit it using PyRcEdit.

```bash
pyrcedit --set-requested-execution-level <level>
```
There are three <level>'s you can use in here. asInvoker | highestAvailable | requireAdministrator
-
**asInvoker** : The application runs at the same permission level as the process that started it. You can elevate the application to a higher permission level by selecting Run as Administrator

**highestAvailable** : The application runs at the highest permission level that it can. If the user who starts the application is a member of the Administrators group, this option is the same as level='requireAdministrator'. If the highest available permission level is higher than the level of the opening process, the system prompts for credentials

**requireAdministrator** : The application runs using administrator permissions. The user who starts the application must be a member of the Administrators group. If the opening process isn't running with administrative permissions, the system prompts for credentials.
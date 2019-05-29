## A complete IE reset often fixes issues affecting only 1 user, other than permission related issues. 

### Directions:
1. Close all IE windows except 1 (only 1 IE window can be open for this to work)
2. Click on the gear icon in the upper right corner to open the Tools menu, then click on Internet Options
3. Click on the Settings button in the Browser History section of the Main dialog box, (a new dialog window will pop up)
4. Select the View Files button from the Website Data Settings dialog box
5. A folder called INetCache should open with temporary files in it
    * It can also be reached by going to C:\users\(The Users name)\AppData\Local\Microsoft\Windows\INetCache
6. Select all of the files in the File Explorer Window (hold the Ctrl + A keys)
7. Delete the files and close out of the File Explorer Window
8. Close out of the Website Data Settings box
9. Click on the Advanced tab of the Internet Options Window
10. Click on the Reset button (the Reset Internet Explorer Settings dialog box will pop up)
11. Check the box for Delete personal settings, then click on the Reset button
    * All personal settings for Internet Explorer are now deleted
12. Restart your computer for the changes to take effect
13. Log into AMANDA to verify the issue has been resolved

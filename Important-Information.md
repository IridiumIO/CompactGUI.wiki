Important Information
---
This has gained a lot more traction than I thought it would, so there are a few things that need to be cleared up: 

* **I compressed the folder but TreeSize/Spacesniffer still show it as taking up the full space? Why?** - Those programs can only read the Folder's size, *not* the size taken on disk, because that is much harder to read. To see this information right click the folder and go to properties. 

* **My SSD's free space doesn't seem to increase after compressing** - The folders are still compressed, this seems to be an issue with how the SSD size is being reported in Windows. Open the drive in Explorer, then press `Ctrl + A` to select everything, then `Right Click > Properties` and check the size on Disk there to see if there's a difference. 

* **Does this affect performance?** - Yes and No. It's compression, so extra CPU power is required to decompress the program files as they're needed, however the XPRESS algorithm is highly efficient and designed for minimal CPU overhead. Any reasonable CPU will have minimal to no performance impact, and those using slower HDDs may even see a performance *improvement* as the smaller files can be transferred to the CPU much faster for processing. See the Microsoft doc [here](https://msdn.microsoft.com/en-us/library/windows/desktop/hh920921(v=vs.85).aspx)

* **I copied/moved the compressed folder but it's no longer compressed. Why?** - Compression depends on the files staying exactly where they were. If you move them, they'll get decompressed at the new location. If you copy them, the copies will get decompressed. 

### Limitations

* **This compression may not be permanent** - it's a limitation of Windows itself, that the Xpress and LZX functions cannot be run live on new files that are added to the compressed folders. What this means is that over time, with updates to your games, you will experience compression decay; the folder will slowly but surely grow in size until it is back to its original size. You can somewhat get around this by first running Compact on any folder you choose, then run `compact.exe /c /s` on the folder *afterwards* which will mark it so that future files will get compressed 
  * Note however that this will *not* use the Xpress algorithm, so the compression of new files won't quite be as significant. This is still better than using the default NTFS compression in Windows ("compress this folder to save space"). HOWEVER, THIS WILL **NOT** COMPRESS FILES THAT ARE *UPDATED* IN THE FOLDER. ONLY *NEW* FILES ADDED WILL BE COMPRESSED. 

* **Some games don't like this compression** - Guild Wars 2 is an example, it compresses down massively, but as soon as you run the game it will hang as it uncompresses the entire game again before it lets you play it. 

* **Copying files to other systems or syncing to online services will not be compressed** - According to two users' test results, this means that you can safely use this on OneDrive and Google Drive folders, as only the local variant will be compressed. If you copy the files to another drive or computer, they will be decompressed. **However** If you're compressing files on an external drive, note that those files will only be able to be read on a Windows 10 PC until they're uncompressed again. 

* **Works on Windows 10 Only** - The features used in this program were only introduced in Windows 10. Earlier OSes will not be able to run this program. 

### Localization Issues [#40](https://github.com/ImminentFate/CompactGUI/issues/40)
The program was designed in English and parses Windows for strings it expects to find in English. If you use another language on your system you will likely have bugs. Note that most of these bugs are purely visual, however some are functional. 

 * **Stuck at `Compressing, please wait...`** - This is a purely visual glitch, and the actual compression will complete just fine, you just won't be able to see the results bars. Click on "Show Detailed Progress" instead. This is the most common language-related issue. 

   * Most people get stuck when the text is at 100%, some people will get stuck at 0%, but the compression will still finish. You may get a warning when you try to close the program, but check the detailed progress to see if it's actually finished, and then you can safely close it. 

 * **The program compresses its own folder instead of the selected one** - This occurs when the selected folder contains characters that make the windows `cd` function fail, which means the target folder never gets set. This will result in the program trying to compress the folder that it is in instead. Confirmed to happen with folders in Polish. 
 * **


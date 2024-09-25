This is information about the general global options.

For more specific site options, check out [Supported Sites](https://github.com/solorey/Art-Saver/wiki/Supported-Sites).

## Global Options
### Theme
- **Preferred**: The theme is light or dark depending on system preferences.
- **Light**
- **Dark**

### File conflict
If a file of the same name exists in the save location, you can...
- **Overwrite**: Automatically overwrite the file with the currently downloading one.
- **Uniquify**: Change the currently downloading filename. e.g. `file.ext` -> `file (2).ext`

### Replace spaces with underscore
If a meta such as `{title}` contains spaces, replace them with `_`.

This does not replace spaces written in the options menu.

Useful if you are going for filenames without spaces.

### Open Save As prompt
Use the Save As prompt to choose where to save the file. *Warning!* This will open multiple prompts if the submissions being downloaded has multiple pages.

### Icons Size
Set the size of the icons that appear over the thumbnails. The number corresponds to the width and height of the icon in pixels.

### Add Screen
A transparent screen will cover thumbnails that have been saved.

**Screen Opacity** : Set the opacity of the screen when it is enabled.

### Queue
When selecting a large amount of submissions to download. Later submissions will wait in a queue before starting their download process.

**Concurrent Downloads**: Number of submissions that will download at the same time.

**Wait Time**: Wait time after a submission has been downloaded until the next submission in the queue starts to download.

### Page Info Bar
This is a UI bar that will show on the bottom left of the screen that will show information about submission being downloaded on the page.
Some information includes
- Total page download progress
- Submissions recently saved
- Files recently saved

## General Site Options
### Making the path template
For every site there are options to create a path template to customize the output filename or folder.

**User folder** : This is used only for the page action popup. If you have your files organized by user, it is used to open the user folder. It does not effect were submission files are downloaded.

**Save File as** : This path template is used as the custom filename for the downloaded submission.

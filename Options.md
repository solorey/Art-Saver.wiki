This is information about the general global options.

For more specific site options, check out [Supported Sites](https://github.com/solorey/Art-Saver/wiki/Supported-Sites).

## How the download information is saved
For every submission that is downloaded, only three pieces of information are saved for later use.
- **Site** : `string`
- **User** : `string`
- **Id** : `int | string`

The information is stored in a `json` structure as follows
```
{
    <Site>: {
        <User>: [ <Id>, ⋯ ],
          ⋮
    },
    ⋮
}
```


## Global Options
### Upload own saved userlist
Here you can upload your own userlist to use in this addon. The file must be in `json` format and follow the structure listed above.

**Export** : The current userlist is saved to your computer.

**Reset** : The userlist is set to blank.  No checkmarks will show and all submissions are available for download again.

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
### Making the filestring
For every site there are options to create filestrings to customize the output filename or folder.

**User folder** : This is used only for the page action popup. If you have your files organized by user, it is used to open the user folder. It does not effect were submission files are downloaded.

**Save File as** : This filestring is used as the custom filename for the downloaded submission.

Here is an example filestring.

`Saved/{site}/{userName}/{submissionId}_{title}_by_{userName}.{ext}`

Every word wrapped in `{}` is a meta. This is a piece of information related the file being downloaded. All `{metas}` will be replaced with the appropriate extracted information when the file is downloaded. To know which `{metas}` are available click the help button under the textarea. Every site has different `{metas}` that are available. All `{metas}` are case sensitive.

Every `/` is a folder the file will be saved in. If the folder does not exist, it will be created.

It is recommended to at least have `{submissionId}` somewhere in the filestring. It is unique to every submission, can keep your files in chronological order, and can help find the exact webpage from where it was downloaded from.

This is information specific to Inkbunny.

What meta is saved

```
{site: string}: {
    {userName: string}: [ {submissionId: int}, ⋯ ],
        ⋮
}
```

## Options

### Save writing as

Content metas such as `story` and `description` have different formats depending on the value chosen.

- **HTML**: Content contains HTML from the site used to write the content.
- **Text**: Content contains plain text.

### Skip saving writing if it is already included as its own file

If one of the pages of the submission is a `.txt`, `.rtf`, or `.doc` file, a separate writing file will not be created.

### Embed images in the HTML file

All images in the content metas are converted to data urls.

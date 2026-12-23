# Template Syntax

Art Saver templates can use metadata related the submission to create custom outputs.

Example: Creating a save file path using metadata to create folders and a custom file name.
```
Saved/{site}/{userId}/{submissionId}_{title}_by_{userName}.{ext}
```

The full replacement syntax is as follows:
```
{meta^:format!mod1!mod2...}
```
- `meta` The keyword of the related metadata 
- [`^`](#-parent) Use the metadata of the parent submission 
- [`:format`](#format-formats) Change the output of the metadata type 
- [`!mod1!mod2...`](#mod-modifiers) Modifiy the final string that will used 

Parts after the keyword are optional but if included must be in order.

---

## `^` Parent

If a submission was found within another submission. The parent submissions meta values can be accessed by adding `^` to the end of the meta keyword `{meta^}`.

This is currently only available for DeviantArt stash submissions found in the description of a regular DeviantArt submission.

---

## `:format` Formats

Formats are available for metadata that is of types [`string[]`](#string-formats) and [`Date`](#date-formats). They are applied before modifiers.

```
{meta:format}
```

### `string[]` formats

String arrays support an index or a slice.

| Syntax | Result |
| --- | --- |
| `{meta:[0]}` | Item at index `0` |
| `{meta:[-1]}` | Last item |
| `{meta:[1:3]}` | Items from index `1` up to, but not including, index `3` |
| `{meta:[2:]}` | Items from index `2` through the end |
| `{meta:[:-2]}` | Items from the beginning up to, but not including, the second-to-last item |

Examples: `tags` = `["a", "b", "c", "d", "e"]`

| Format | Result | Type |
| --- | --- | --- |
| `{tags:[0]}` | `a` | `string` |
| `{tags:[1:3]}` | `["b", "c"]` | `string[]` |
| `{tags:[-1]}` | `e` | `string` |

Arrays are converted to a string before they are used in the template and before modifiers.

### `Date` formats

Date formats use `%` directives. The date is formatted in UTC.

| Directive | Result |
| --- | --- |
| `%Y` | Four-digit year |
| `%y` | Two-digit year |
| `%m` | Month as a two-digit number |
| `%d` | Day of month as a two-digit number |
| `%e` | Day of month as a number |
| `%H` | Hour using a 24-hour clock |
| `%I` | Hour using a 12-hour clock |
| `%M` | Minute as a two-digit number |
| `%S` | Second as a two-digit number |
| `%f` | Fractional second digits (Milliseconds), padded to three digits |
| `%A` | Full weekday name |
| `%a` | Short weekday name |
| `%B` | Full month name |
| `%b` | Short month name |
| `%p` | AM or PM |
| `%s` | Unix timestamp in milliseconds |
| `%F` | `%Y-%m-%d` |
| `%T` | `%H:%M:%S` |
| `%%` | Literal `%` |

Example: `published` = `2025-01-23T12:34:56.123Z`

| Format | Result |
| --- | --- |
| `{published:%Y-%m-%d}` | `2025-01-23` |
| `{published:%T}` | `12:34:56` |
| `{published:%I:%M %p}` | `12:34 PM` |
| `{published:%A, %B %e, %Y}` | `Thursday, January 23, 2025` |
| `{published:%s}` | `1737635696123` |

Without a format, a `Date` is rendered as an ISO 8601 string

---

## `!mod` Modifiers

Modifiers convert the current value to a string and transform that string.

Modifiers start with `!` and can be chained. They are applied in left-to-right order.

```
{meta!mod1!mod2...}
```



### Uppercase

```
{meta!u}
```

`u` converts all characters to uppercase.

Example: `title` = `Hello World`

| Mod | Result |
| --- | --- |
| `{title!u}` | `HELLO WORLD` |

### Lowercase

```
{meta!l}
```

`l` converts all characters to lowercase.

Example: `title` = `Hello World`

| Mod | Result |
| --- | --- |
| `{title!l}` | `hello world` |

### Add

```
{meta!+1}
{meta!-10}
```

IF the value must is an integer, the modifier adds or subtracts to it.

If the value is not a valid integer, it is left unchanged.

Examples: `meta` = `41`

| Mod | Result |
| --- | --- |
| `{meta!+1}` | `42` |
| `{meta!-10}` | `31` |

### Base conversion

```
{meta!b16}
{meta!b36}
```

`b` is followed by a radix from `2` through `36`. The value must be a valid integer. The radix controls the output base:

Examples: `meta` = `100`

| Mod | Result |
| --- | --- |
| `{meta!b2}` | `1100100` |
| `{meta!b16}` | `64` |

An invalid radix or integer leaves the value unchanged.

### Padding

```
{meta!<length}
{meta!fill<length}
{meta!>length}
{meta!fill>length}
```

- `<` Pads the end of the value 
- `>` Pads the start of the value 
- `fill` One optional character. A space is the default 
- `length` Target string length 

Example: `page` = `12`

| Mod | Result |
| --- | --- |
| `{page!<4}` | `12  ` |
| `{page!0>4}` | `0012` |
| `{page!_>6}` | `____12` |
| `{page!*>4}` | `**12` |

### String slice

```
{meta![0:8]}
{meta![-4:]}
{meta![0:-1]}
{meta![:]}
```

The optional start and end indices use JavaScript string slicing:

- Negative indices count from the end.
- Omitting start starts at the beginning.
- Omitting end continues through the end.
- If both are omitted, the full string is returned.

Example: `title` = `abcdefgh`

| Mod | Result |
| --- | --- |
| `{title![0:4]}` | `abcd` |
| `{title![-4:]}` | `efgh` |
| `{title![2:-2]}` | `cdef` |
| `{title![:]}` | `abcdefgh` |

### Substitute

```
{meta!s/old/new/g}
{meta!s/\//-/g}
{meta!s/ +$/!/}
```

The substitute modifier has this form:

```
s/search/replacement/flags
```

- `search` is a [JavaScript regular expression](https://developer.mozilla.org/docs/Web/JavaScript/Guide/Regular_expressions).
- `replacement` is the string replacement.
- `flags` are optional [JavaScript regular-expression flags](https://developer.mozilla.org/docs/Web/JavaScript/Guide/Regular_expressions#advanced_searching_with_flags).
    - Available flags are `g`, `i`, `m`, `s`, `u`, and `v`.
- Escape a `/` in either the search or replacement as `\/`.

Examples: `title` = `One Fish Two Fish`

| Mod | Result |
| --- | --- |
| `{title!s/fish/Cat/i}` | `One Cat Two Fish` |
| `{title!s/fish/Cat/ig}` | `One Cat Two Cat` |
| `{title!s/fish$/Dog/i}` | `One Fish Two Dog` |
| `{title!s/ /_/g}` | `One_Fish_Two_Fish` |
| `{title!s/ //g}` | `OneFishTwoFish` |
| `{title!s/ /\//g}` | `One/Fish/Two/Fish` |

This page explains how to write a JSON config file to set the sorting algorithm.

<h2>template.json</h2>

In the Sortery directory, there is a file named `template.json`. This JSON file is an example of the structure required for a JSON config file. This is what `template.json` looks like:

```json
{
    "date_format": "%Y-%m-%d %Hh%Mm%Ss",
    "date_type": "m",
    "exclude_type": ["png"],
    "only_type": ["json", "py"],
    "preserve_name": false
}
```

Note that although the command-line arguments use hyphens `-` to separate words, due to the structure of the JSON parser, all JSON config options ***must*** use underscores `_` instead. Below are explanations of each item in the JSON file, and how to use them.

<h2>The date_format item</h2>

This corresponds with the [`date-format`](https://github.com/SamMatzko/Sortery/wiki/The-sort-Command#the-date-format-option---date-format) command-line option. This value takes any value that `date-format` takes, and must be a string.

<h2>The date_type item</h2>

This corresponds with the [`date-type`](https://github.com/SamMatzko/Sortery/wiki/The-sort-Command#the-date-type-option---date-type) command-line option. This value takes any value that `date-type` takes, and must be a string. The three `date_type` options are explained as follows:

| Option | How it sorts |
| ------ | ------------ |
|   a    | Sort all the files by access time: the last time each file was accessed. |
|   c    | Sort all the files by creation time: the time each file was created. |
|   m    | Sort all the files by modification time: the time each file was last modified. |

<h2>The exclude_type item</h2>

This corresponds with the [`exclude-type`](https://github.com/SamMatzko/Sortery/wiki/The-sort-Command#the-exclude-type-option--e---exclude-type) command-line option. This value is a list of any file extensions (`jpg`, `odt`, etc.) to be excluded from the sorting. Each item in the list must be a string, and must be separated from other items by a comma, as per proper JSON formatting.

<h2>The only_type item</h2>

This corresponds with the [`only-type`](https://github.com/SamMatzko/Sortery/wiki/The-sort-Command#the-only-type-option--o---only-type) command-line option. This value is a list of any file extensions (`jpg`, `odt`, etc.) to be exclusively sorted. Each item in the list must be a string, and must be separated from other items by a comma, as per proper JSON formatting. Note that this item overrides the `exclude_type` item.

<h2>The preserve_name item</h2>

This corresponds with the [`preserve-name`](https://github.com/SamMatzko/Sortery/wiki/The-sort-Command#the-preserve-name-flag--p---preserve-name) flag. This value sets whether to preserve the original file name after the date when sorting, and is a bool. It must be one of either `true` or `false` (JSON _is_ case-sensitive).
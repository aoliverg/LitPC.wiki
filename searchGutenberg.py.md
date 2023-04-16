This script allows for searching and downloading books from the Project Gutenberg. To use the program the file containing the Gutenberg catalog in CSV (pg_catalog.csv) format must be located in the same directory as the script. This file can be downloaded from [https://www.gutenberg.org/cache/epub/feeds/](https://www.gutenberg.org/cache/epub/feeds/).

To see the help of the program you can use the -h option:

```python3 searchGutenberg.py -h```

And the help is shown:

```
earchGutenberg: a tool for searching and downloading epubs from Project
Gutennberg.

optional arguments:
  -h, --help            show this help message and exit
  -a SAUTOR, --author SAUTOR
                        Authors name/surname or part of them.
  -t STITLE, --title STITLE
                        The title or part of it.
  --lang SLANG, -l SLANG
                        The 2-letter code of the language.
  -o OUTPUTFILE, --output OUTPUTFILE
                        The output file to store the information.
  -d, --download        Download the found books.
  -r, --rename          Rename the downloaded file to author+title+language.
```

To see all the books from Dickens in English you can write:

```python3 searchGutenberg.py -a Dickens -l en```

If you want to download them, add -d to the command:

```python3 searchGutenberg.py -a Dickens -l en -d```

By default the downloaded books are stored using the ident number (i.e. 87652.epub). You can rename them using the author+title+language code using the -r option.

The information about the matching books can be stored in a file using the -o option followed by a name for the file.

The search is performed using the provided information (author and/or title and/or language code). Using -a Cervantes will show/download all the books from any author matching Cervantes in the name or surname. We can use a part of the string, i.e. Cerv, and it will match all the authors matching Cerv in any part of the name and surname.


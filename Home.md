Welcome to the LitPC wiki!

# Components:

## Gutenberg

* [searchGutenberg.py](https://github.com/aoliverg/LitPC/wiki/searchGutenberg.py): a script to search books in the project Gutenberg and download them in epub format.

To run this program you need the pg_catalog.csv file that can be downloaded from [https://www.gutenberg.org/cache/epub/feeds/pg_catalog.csv](https://www.gutenberg.org/cache/epub/feeds/pg_catalog.csv].

To see the usage instructions and options, use the -h option:

```
python3 searchGutenberg.py -h
usage: searchGutenberg.py [-h] [-a SAUTOR] [-t STITLE] [--lang SLANG] [-o OUTPUTFILE] [-d] [-r]

searchGutenberg: a tool for searching and downloading epubs from Project Gutennberg.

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

To get a list of all the books in English from Charles Dickens, we can write:

```
python3 searchGutenberg.py -a "Dickens, Charles" --lang en -o dickens-gutenberg.txt
```

If we also want to download them:

```
python3 searchGutenberg.py -a "Dickens, Charles" --lang en -o dickens-gutenberg.txt -d
```



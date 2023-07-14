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

## epub

* epub2text.py: A script to convert an epub file to text. The -h option shows the help of the program:

```
python3 epub2text.py -h
usage: epub2text.py [-h] -i INPUT_FILE -o OUTPUT_FILE [-c CHAPTER]

A script to convert an epub file into a text file with a light markup.

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT_FILE, --input_file INPUT_FILE
                        The epub input file to convert
  -o OUTPUT_FILE, --output_file OUTPUT_FILE
                        The output text file
  -c CHAPTER, --chapter CHAPTER
                        The tag (h1, h2, h3) that marks the title of a chapter
```

To convert the file book.epub to book.txt do:

```
python3 epub2text.py -i book.epub -o book.txt
```

* epub2segmentedtext.py: A book to convert an epub to text segmenting it with a SRX file. The -h option shows the help of the program:

```
python3 epub2segmentedtext.py -h
usage: epub2segmentedtext.py [-h] -i INPUT_FILE -o OUTPUT_FILE [-s SRX_FILE] [-l SRX_LANG] [-p PARAGRAPH_MARK]

A script to convert an epub file into a text file with a light markup.

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT_FILE, --input_file INPUT_FILE
                        The epub input file to convert
  -o OUTPUT_FILE, --output_file OUTPUT_FILE
                        The output text file
  -s SRX_FILE, --srx_file SRX_FILE
                        The srx file to be used. By default segment.srx
  -l SRX_LANG, --srx_lang SRX_LANG
                        The language as stated in the SRX file. By default English
  -p PARAGRAPH_MARK, --paragraph_mark PARAGRAPH_MARK
                        Add the <p> mark to paragraph. Useful to align with Hunalign. Default True
```

To convert the book.epub (written in English) to text and segment it, adding the <p> marks to paragraphs, write:

```
python3 epub2segmentedtext.py -i book.epub -o book.txt -s segment.srx -l English -p True
```
or
```
python3 epub2segmentedtext.py -i book.epub -o book.txt -s segment.srx -l English
```

If you don't want to add the <p> mark write:

```
python3 epub2segmentedtext.py -i book.epub -o book.txt -s segment.srx -l English -p False
```


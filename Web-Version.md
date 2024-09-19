<p align="center">
   <img  src="https://github.com/user-attachments/assets/da6e866b-fab6-435c-b860-aed5c13b8984"/>
   <br>
   <a href="https://github.com/aa-sikkkk/WebScrape/pulls">
       <img src="https://img.shields.io/github/issues-pr/aa-sikkkk/WebScrape" alt="Pull Requests"/>
   </a>
   <a href="https://github.com/aa-sikkkk/WebScrape/stargazers">
       <img src="https://img.shields.io/github/stars/aa-sikkkk/WebScrape" alt="Stars"/>
   </a>
   <a href="https://github.com/aa-sikkkk/WebScrape/releases">
       <img src="https://img.shields.io/github/downloads/aa-sikkkk/WebScrape/total" alt="Downloads"/>
   </a>
   <a href="https://github.com/aa-sikkkk/WebScrape/issues">
       <img src="https://img.shields.io/github/issues/aa-sikkkk/WebScrape" alt="Issues"/>
   </a>
   <a href="https://github.com/aa-sikkkk/WebScrape/blob/main/LICENSE">
       <img src="https://img.shields.io/github/license/aa-sikkkk/WebScrape" alt="License"/>
   </a>
</p>


The Web version of the tool is in development stage and I am planning to implement Llama model to parse the scrapped data and show the result, currently django framework is used for this. Feel free to contribute!!


## Features

- Scrape web pages to extract:
  - Title
  - Anchor tags (`<a>`)
  - Images (`<img>`)
  - Headings (`<h1>`, `<h2>`, `<h3>`)
  - Paragraphs (`<p>`)
- Stores scraped data in a JSON file for future use.
- Displays existing scraped websites in a user-friendly table format.



## Requirements

- Python 
- `requests` - For making HTTP requests.
- `beautifulsoup4` - For parsing the HTML.
- `lxml` - A fast XML and HTML parser.
- `beautifultable` - For displaying scraped data in a table.

Install the dependencies using the following command:
```bash
git clone https://github.com/aa-sikkkk/WebScrape.git
cd WebScrape
```

```bash
pip install -r requirements.txt
```
```bash 
python manage.py runserver
```


![Screenshot 2024-09-18 120647](https://github.com/user-attachments/assets/389721fb-4a19-4c0c-9c90-e0dbab49c959)
![Screenshot 2024-09-18 120628](https://github.com/user-attachments/assets/06ec5a10-7210-4e00-b9c3-5c8a749048b5)


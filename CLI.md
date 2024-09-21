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



Follow these Step for The CLI Tool

## Requirements

- Python 
- `requests` - For making HTTP requests.
- `beautifulsoup4` - For parsing the HTML.
- `lxml` - A fast XML and HTML parser.
- `beautifultable` - For displaying scraped data in a table.

Ollama is integrated with this tool so that data parsing can be done according to your needs!

Install the dependencies using the following command:
```bash
git clone https://github.com/aa-sikkkk/WebScrape.git
cd WebScrape
```

```bash
pip install -r requirements.txt
```
```bash 
python scrap.py
```

##
Data Storage





```
{
    "scraped_data": {
        "alias_name": {
            "url": "http://example.com",
            "title": "Example Website",
            "all_anchor_href": [...],
            "all_anchors": [...],
            "all_images_data": [...],
            "all_images_source_data": [...],
            "all_h1_data": [...],
            "all_h2_data": [...],
            "all_h3_data": [...],
            "all_p_data": [...],
            "scraped_at": "dd/mm/yyyy hh:mm:ss",
            "status": true,
            "domain": "example.com"
        }
    }
}

```


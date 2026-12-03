# URLHunter – URL Reconnaissance Tool

## Overview

URLHunter is a URL reconnaissance tool developed using Go that helps security researchers and cybersecurity professionals discover URLs exposed through URL shortening services such as Bitly and Goo.gl.

The tool collects and analyzes publicly available URL datasets published by URLTeam through the Internet Archive. It allows users to search archived URLs using specific keywords, multiple search terms, and regular expressions, making it useful for cyber intelligence, security research, and bug bounty activities.

## Features

- **URL Reconnaissance:** Search archived URLs collected from URL shortening services.
- **Keyword-Based Search:** Find URLs containing specific keywords or domain names.
- **Multiple Keyword Search:** Search using multiple keywords with AND logic.
- **Regular Expression Support:** Identify URLs matching custom regex patterns.
- **Flexible Date Selection:** Download archives by latest collection, specific date, year, or date range.
- **Custom Output:** Save search results to a specified output file.
- **Archive Management:** Remove downloaded archive folders after processing to save disk space.
- **Cybersecurity Research:** Support reconnaissance and publicly accessible resource discovery.
- **Archive Integration:** Analyze URL collections published by URLTeam.

## Technologies Used

- **Programming Language:** Go (Golang)
- **Data Source:** URLTeam Web Crawls
- **Archive Platform:** Internet Archive
- **Pattern Matching:** Regular Expressions (Regex)
- **Archive Utility:** XZ Utils
- **Version Control:** Git & GitHub

## System Requirements

- Go programming language
- Linux, macOS, or Windows
- Internet connection for downloading archive collections
- XZ Utils (required for Windows users)
- Terminal or command-line interface
- Sufficient storage space for downloaded archive files

## Installation & Setup

### 1. Install Go

Download and install Go from the official website:

https://go.dev/dl/

### 2. Install URLHunter from Source

Run the following command:

```bash
go install github.com/utkusen/urlhunter@latest
```

Make sure your Go binary directory is included in your system PATH.

### 3. Verify Installation

Run:

```bash
urlhunter --help
```

### 4. Alternative: Download a Pre-built Binary

Pre-built binaries are available from the project's GitHub Releases page:

https://github.com/utkusen/urlhunter/releases/latest

For example, extract a Linux archive:

```bash
tar xzvf urlhunter_0.1.0_Linux_amd64.tar.gz
```

Then run:

```bash
./urlhunter --help
```

### 5. Windows Configuration

Windows users need to install XZ Utils separately:

https://tukaani.org/xz/

## Usage

URLHunter uses keywords and a date selection to search archived URL collections.

### 1. Prepare a Keyword File

Create a text file named `keywords.txt` and add your search terms, with each entry on a separate line.

**Single Keyword:**

```text
acme.com
```

Searches for URLs containing the specified keyword.

**Multiple Keywords:**

```text
acme.com,admin
```

Searches for URLs containing all specified keywords.

**Regular Expression:**

```text
regex 1\d{10}
```

Searches for URLs matching the specified regular expression.

### 2. Run a Search

Example:

```bash
urlhunter --keywords keywords.txt --date 2020-11-20
```

### 3. Select Archive Dates

URLHunter supports different date options:

- **Latest Archive:**

  ```bash
  urlhunter --keywords keywords.txt --date latest
  ```

- **Specific Date:**

  ```bash
  urlhunter --keywords keywords.txt --date 2020-11-20
  ```

- **Specific Year:**

  ```bash
  urlhunter --keywords keywords.txt --date 2024
  ```

- **Date Range:**

  ```bash
  urlhunter --keywords keywords.txt --date 2020-11-10:2020-11-20
  ```

### 4. Save Search Results

Use the `-o` parameter to specify an output file:

```bash
urlhunter --keywords keywords.txt --date latest -o out.txt
```

### 5. Remove Downloaded Archives

Use the `-rm` parameter to remove downloaded archive folders after processing:

```bash
urlhunter --keywords keywords.txt --date latest -rm
```

## Example Use Cases

- **Domain Reconnaissance:** Search for archived URLs containing a specific company domain.
- **Public Resource Discovery:** Identify publicly accessible document and file-sharing links.
- **Bug Bounty Research:** Support authorized reconnaissance by searching historical URL collections.
- **Security Intelligence:** Analyze archived URL patterns using keywords and regular expressions.
- **Historical URL Analysis:** Search URL collections from specific dates or periods.

**Important:** Use this tool only for authorized security research and legitimate purposes. Finding an archived URL does not mean that the resource is currently accessible or that you have permission to access it. Do not use discovered links to access private data, exploit accounts, or bypass authentication.

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a new branch:

   ```bash
   git checkout -b feature-name
   ```

3. Make your changes and test them.
4. Commit your changes:

   ```bash
   git add .
   git commit -m "Add new feature"
   ```

5. Push your branch:

   ```bash
   git push origin feature-name
   ```

6. Submit a Pull Request.

## License

Refer to the original repository for its license and preserve the original license and copyright notices when using or redistributing the project.

## Attribution

URLHunter was originally developed by **Utku Sen**.

- **Original Repository:** https://github.com/utkusen/urlhunter
- **Developer Website:** https://utkusen.com
- **Original Data Source:** https://archive.org/details/UrlteamWebCrawls

This version is documented and adapted for personal learning and portfolio purposes.

## Contact

For any inquiries or feedback, please contact us at:

- **Email:** malithhanchapola1@gmail.com
- **GitHub:** https://github.com/Malithhanchapola

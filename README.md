# Crawlent – Technical SEO Analyzer

## About the Project

Crawlent is a Windows desktop application designed for technical SEO analysis. It helps SEO specialists, web developers and website owners check websites and identify common technical issues.

The application collects important website data and presents the results in organised tables, making technical analysis easier and more convenient.

## The Problem

Manual website analysis can be time-consuming, especially when a website contains many pages. Checking page elements, links, HTTP status codes and indexing directives separately makes the process less efficient.

Crawlent brings these checks together in one application and helps users review website data in a structured way.

## Main Features

### 1. On-Page SEO Analysis
- HTTP status code checking.
- Title and meta description analysis.
- H1 heading detection and counting.
- Canonical tag checking.
- Meta Robots and X-Robots-Tag detection.
- Indexability checks.

### 2. Internal and External Link Analysis
- Collecting internal and external links.
- Displaying source URLs and anchor text.
- Identifying link placement (header, footer and body).
- Showing HTTP status codes and page depth.

### 3. Robots.txt and Sitemap Analysis
- Checking robots.txt availability.
- Reading robots.txt content.
- Detecting Disallow directives.
- Finding sitemap references.
- Checking sitemap availability and status.

### 4. SEO Reports and Export
- Displaying analysis results.
- Separating passed checks and warnings.
- Filtering report data.
- Exporting results to CSV.

## Technologies

| Technology | Purpose |
|---|---|
| C# | Main programming language |
| Windows Forms | Desktop user interface |
| .NET | Application framework |
| Visual Studio 2026 | Development environment |

## Target Users

- SEO specialists
- Web developers
- Website owners

## How to Explore the Prototype

Crawlent provides several interface sections:

1. **Dashboard** – view crawling progress and general statistics.
2. **SEO Audit** – inspect technical parameters of individual pages.
3. **Internal Linking** – explore website links and their structure.
4. **SEO Report** – review analysis results and export data.

The prototype screenshots are included in the project materials.

## System and Internet Requirements

Crawlent is designed for Windows desktop computers and laptops.

An active internet connection is required to analyse websites and retrieve their data. Previously exported CSV reports can be opened separately.

## Project Materials

The repository contains the following project materials:

- PowerPoint presentation describing the product, its main features and technical choices.
- Four screenshots of the application interface: Dashboard, SEO Audit, Internal Linking and SEO Report.
- Project documentation and testing information.

### Project Documentation

- [Test Cases and Testing Results](./TEST_CASES.md)
- [Bug Report and Improvement Proposals](./BUG_REPORT.md)
- [PowerPoint Presentation](./Crawlent%20KPIZ%20Presentation%20Demchuk%20Volodymyr.pptx)
- [Prototype Screenshots](https://github.com/vov4ik-valdemar/Crawlent/tree/main)

## Testing and Feedback

Crawlent was tested by the developer and another student.

During peer testing, the application analysed 100 pages of comers.com.ua in 2 minutes and 59 seconds. No functional problems were reported.

The tester suggested the following improvements:

- Optimising crawling performance.
- Using a warmer colour palette.
- Adding Ukrainian language support.

## Project Management

[Issue #1 – Prepare and document peer-testing scenarios](https://github.com/vov4ik-valdemar/Crawlent/issues/1)

## AI Tools Disclosure

ChatGPT was used to organise project ideas, improve English wording and assist with presentation preparation. The application screenshots, analysis results and peer feedback are based on actual project work.

## Project Author

**Volodymyr Demchuk**

This is an individual academic project developed as part of the English for Specific Purposes course (Software Engineering).

The author is responsible for the project concept, application development, documentation and testing.

# Crawlent – Test Cases

## Testing Overview

The purpose of testing is to evaluate the main functionality of Crawlent and check whether the application displays website analysis results as expected.

Testing type: Preliminary developer testing.

Target website: https://www.frameauto.com.ua

## TC-01 – Website URL and HTTP Status Check

**Objective:** Verify that Crawlent can analyse a website and retrieve its HTTP status code.

**Preconditions:**
- Crawlent is running.
- An active internet connection is available.
- The target website is accessible.

**Steps:**
1. Open Crawlent.
2. Enter the target website URL.
3. Click "Analyze website".
4. Open the SEO Audit tab.
5. Check the HTTP Status Code parameter.

**Expected Result:** The application displays the HTTP status code of the analysed website.

**Actual Result:** The application displayed HTTP status code 200.

**Status:** Pass.

---

## TC-02 – SEO Parameters Detection

**Objective:** Check whether Crawlent detects SEO elements and identifies missing parameters.

**Preconditions:**
- Crawlent is running.
- An active internet connection is available.

**Steps:**
1. Enter the target website URL.
2. Click "Analyze website".
3. Open the SEO Audit tab.
4. Check the Title, Meta Description, H1 and Canonical parameters.
5. Review their status messages.

**Expected Result:** The application displays detected SEO elements and marks missing parameters.

**Actual Result:** The page title and H1 heading were displayed. The H1 count was 1. The meta description and canonical tag were marked as missing.

**Status:** Pass.

---

## TC-03 – Internal Link Analysis

**Objective:** Verify that Crawlent collects website URLs and displays link information.

**Preconditions:**
- Crawlent is running.
- An active internet connection is available.

**Steps:**
1. Enter the target website URL.
2. Open the Internal Linking tab.
3. Set the crawl limit to 100 pages.
4. Click "Start Crawl".
5. Wait until the crawl is completed.
6. Select a page from the URL list.
7. Review the displayed link information.

**Expected Result:** The application displays collected URLs, HTTP status codes, link counts, page depth and incoming link details.

**Actual Result:** The application displayed analysed URLs, HTTP status codes, link counts and page depth. Incoming link details included source URLs, anchor text and placement.

**Status:** Pass.

---

## Test Results Summary

| Test Case ID | Function | Status |
|---|---|---|
| TC-01 | HTTP Status Check | Pass |
| TC-02 | SEO Parameters Detection | Pass |
| TC-03 | Internal Link Analysis | Pass |

These preliminary results are based on the observed application output.

## Peer Testing

Target website: https://comers.com.ua

| Parameter | Result |
|---|---|
| Pages crawled | 100 |
| Analysis duration | 2 min 59 sec |
| SEO errors | 0 |
| SEO warnings | 83 |
| Passed SEO checks | 417 |
| Internal links | 5126 |
| Link issues | 829 |

The tester reported no functional problems and found the interface easy to understand.

Suggested improvements include crawling performance optimisation, a warmer interface design and Ukrainian language support.

# Crawlent – Bug Report and Improvement

## BR-01 – Long Analysis Time on a Large Website

**Reported by:** Peer tester

**Environment:**
- Application: Crawlent
- Platform: Windows desktop
- Target website: https://comers.com.ua
- Crawl limit: 100 pages

**Preconditions:**
- Crawlent is running.
- An active internet connection is available.
- The target website is accessible.

**Steps to Reproduce:**
1. Open Crawlent.
2. Enter https://comers.com.ua in the URL field.
3. Click "Analyze website".
4. Wait until the analysis is completed.
5. Check the total processing time.

**Expected Result:**

The application should analyse website pages efficiently and display clear progress information.

**Actual Result:**

The application analysed 100 pages in 2 minutes and 59 seconds. The tester felt that the analysis took slightly longer than expected.

**Severity:** Low.

**Suggested Priority:** Medium.

The application remains functional, but improving its performance could make it more convenient for users who regularly analyse large websites.

**Classification:** Performance concern.

**Status:** Improvement proposed. No confirmed functional defect.

## Peer Tester Feedback

Overall, the interface is simple and easy to understand. Navigation is straightforward, and there are no complicated steps.

I did not experience any functional problems while using the application. The only thing I noticed was that the analysis took a little longer than expected, although the website was quite large.

As for possible improvements, I would make the design a bit warmer and less cold-looking. I would also add Ukrainian language support.

## Proposed Improvements

| Area | Proposed Improvement |
|---|---|
| Performance | Optimise the crawling process. |
| Interface design | Use a warmer colour palette. |
| Localisation | Add Ukrainian language support. |

## Conclusion

Peer testing showed that the main application features worked without reported functional problems.

The suggested improvements will be considered during future development. They have not been implemented yet.

## Footer
### Pre-requisites
Test content pages are created

### Content Types Covered:
All

### Steps for Footer for both English and Spanish pages:
- Verify Footer exists on the page.
- Verify that Footer Header is correctly displayed for English and Spanish pages
- For each content type, does the footer appear exactly once?
- For English content, is the footer in English?(already included)
- For Spanish content, is the footer in Spanish?(already included)
- If you take the entire text appearing in the footer, is the length at least 450 characters and less than 800 characters?  (You should check English and Spanish to make sure these are "reasonable" numbers.)
- Does the rendered text contain any instances of the literal "<a"?  (The expected answer is no, otherwise, the footer may have been rendered incorrectly.)
- There was a mention of specific elements which render differently at specific breakpoints. There should be a test for those elements (and *only* those elements) at each breakpoint.

## Public Use
### Pre-requisites
* Create YAML Content for all content type pages below
* Import YAML Content to test environment 

### Content Types Covered
- [x] Article - /about-cancer/coping/feelings/relaxation/stress-fact-sheet
- [x] Press Release - /news-events/press-releases/2018/oropharyngeal-hpv-cisplatin
- [x] Press Release Esp - /espanol/noticias/comunicados-de-prensa/2018/oropharyngeal-hpv-cisplatin
- [x] Blog - about-cancer/coping/feelings/relaxation/hpv-vaccine-presidents-cancer-panel-improving-uptake


## Test scenarios:
Navigate to page URL for each content type:
- Assert Public Use Text is presented on the page.
- Verify that Public Use text is correctly displayed (English and Spanish pages)
- Verify that Public Use text size is at least 200 characters and less than 400 characters
- Assert Content Title is presented in Public Use Text (English and Spanish pages)
- Assert that Reuse link that appears in Public Use Text is active (English and Spanish pages)

Negative Tests:
- Verify Public Use Text and Link doesn't appear (URL's with other pages)

## Pre-requisites
* Create YAML Content for all content type pages below
* Import YAML Content to test environment 

## Content Types Covered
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




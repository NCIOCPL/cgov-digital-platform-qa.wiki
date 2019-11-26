* [Promo Image Tests](https://github.com/NCIOCPL/cgov-digital-platform-qa/wiki/Image#promo-image-tests)
* [Lead Image Tests](https://github.com/NCIOCPL/cgov-digital-platform-qa/wiki/Image#lead-image-tests)
* [Feature Card Tests](https://github.com/NCIOCPL/cgov-digital-platform-qa/wiki/Image#feature-card-tests)
***

## Promo Image Tests

#### Content Types Covered

- [ ] Home and Landing Pages
- [ ] Mini Landing Pages
 
#### Test scenarios for Promo Image:

1. Verify that Promotional image is displayed when it is available on the content
2. Verify the Image source is not null
4. Verify the Image source url is correct

***

## Lead Image Tests

#### Content Types Covered:
- [x] Article - #879
- [x] Press Release - http://ncigovcdstg.prod.acquia-sites.com/node/281
- [x] Blog -  #880  
- [x] Cancer Center -http://ncigovcdstg.prod.acquia-sites.com/about-cancer/coping/feelings/relaxation/dfharvard
- [x] Bio - http://ncigovcdstg.prod.acquia-sites.com/about-cancer/coping/feelings/relaxation/loukissas-jennifer

## Test scenarios:
1. Navigate to page URL for each content type
2. Assert Lead Image is presented on the page
3. Assert image has ALT text visible if available
4. Assert image Credit is visible  if available
5. Assert image caption is visible if available

Negative tests for Cancer center, Biography or any other content type having no lead image:
1. Assert Lead Image is NOT presented on the page (URL with no image)
2. Assert image ALT text is NOT visible if no ALT text is present (Url with Image/No ALT text)
3. Assert image Credit is NOT visible if no Credit is present (URL with Image/no Credit)
4. Assert image caption is NOT visible if no caption is present(URL with Image/No caption)

***

## Feature Card Tests

#### Content Types Covered
- [x] Mini Landing Page
- [x] Home & Landing Page
- [x] Cancer Type Home Pages
- [x] Blog Landing Page (Series page)



### Test scenarios:
1. Assert Feature card is displayed on the page if available
2. Check the Card title [#36](https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/36)
3. Check the Card Description [#39](https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/39)
4. Assert Promotional Image is presented on the page
5. Assert image has ALT text visible if available
6. Verify the Image source is not empty
7. Verify the Image source is not null
8. Verify the Image source url starts with "/"


### Negative tests:

For PDQ Cancer Info Summary, PDQ Drug Info Summary and other content types having no Promotional image:

1. Assert Promotional Image is displayed on a feature card if lead image is not present. (URL with no lead image)
2. Assert that the correct crop of Lead Image is displayed on a feature card if Promotional image is not present.
3. Assert image ALT text is NOT visible if no ALT text is present (Url with Image/No ALT text)


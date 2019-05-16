Welcome to the wiki!

This Page will be used for Test Plan and test cases, QA team status, risk/issues and action items

# Test Plan

## In Progress tests:

* PromotionalImage - [[#43|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/43]]
* On this Page - [[#43|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/43]]

* Search Engine Restriction - **Nadia**  [[#46|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/46]]
* Left navigation - **George** [[#30|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/30]]

## Tests In Queue:
* Citations [[#21|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/21]]
* Mega Menu [[#48|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/48]]
* Breadcrumb [[#50|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/50]]
* On This Page
    * Article
    * o	PDQ Cancer Info Summaries
* Media links for related resources
* Page Title -[[#12|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/12]]
* Browser Title -[[#13|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/13]]
* Card Title [[#36|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/36]]
    * Home/landing page primary and secondary feature cards
    * Inline feature cards
    * If no card title exists, the browser title should appear
* Meta-description - [[#37|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/37]]
* List description - [[#38|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/38]]
    * If empty, display meta-description
* Feature Card description - [[#39|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/39]]
    * If empty, nothing displays
* Dates:
    * Blog post date display
    * Press Releases date display
    * PDQ CIS and DIS date display
* Pagers:
    * Blog Post (Previous/Next Post)
    * Blog Series (Older/Newer Posts)
    * Press Release Pager (only appears when there are more than 20 press releases) 
* Recommended Content - [[#22|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/22]]
* Home/Landing Pages
    * Desktop and Tablet Hero Banners
    * Primary Feature Card Row
    * Secondary Feature Card Row
    * Guide Card Row
    * List Row
    * Multimedia Row

* Low Priority: 
    * Pretty URL - [[#40|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/40]]
    * Back to top - [[#51|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/51]]

## Completed

- [x] Intro Text [[#20|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/20]]
- [x] Related Resources - [[#29|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/29]]
- [x] Footer - [[#28|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/28]]
- [x] Language toggle - [[#27|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/27]]
- [x] Page Options - [[#44|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/44]]
- [x] Public Use Text - [[#19|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/19]]
- [x] Simple Dates (Article, Biography and Cancer Center) - [[#42|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/42]]
- [x] Lead Image [[#17|https://github.com/NCIOCPL/cgov-digital-platform-qa/issues/17]]

***

# QA Team Action Items
### Action Items - Completed
- [X] Create all Test cases/YAML content requests issues in QA Github 
- [X] Define new Project and add all issues
- [X] Move Existing Manual/Automated Testscases from L: Drive 
- [X] Create Folder in Source Code repository to add QA project files 
- [X] Email send to Blair for investigating if PDQ Citations will be part of automation test cases
- [X] move test cases from issues to wiki

### Action Items - To do
- [ ] -


***
# Questions:
- [ ] Are PDQ Citations will be part of automation test cases?
     -Answer from Blair- PDQ citations should be included in the tests for citations. They’re created with a separate code base, but at the end of the day, the expected output is the same.Now that being said, eventually someone’s going to have to create these tests. If the citations from PDQ turn out to be structured differently than the rest, we’ll figure out what to do at that point. Bottom line though, the PDQ content is still just content and shouldn’t be treated any differently.

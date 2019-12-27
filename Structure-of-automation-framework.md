This page contains the description of framework structure, including namespace convention, utilities, pages, test components.

## Packages Structure

* [configuration](https://github.com/NCIOCPL/cgov-digital-platform-qa/wiki/Structure-of-automation-framework#configuration)
* [src...framework](https://github.com/NCIOCPL/cgov-digital-platform-qa/wiki/Structure-of-automation-framework#src...framework)
* [src...pageobject](https://github.com/NCIOCPL/cgov-digital-platform-qa/wiki/Structure-of-automation-framework#src...pageobject)
* [suites](https://github.com/NCIOCPL/cgov-digital-platform-qa/wiki/Structure-of-automation-framework#suites)
* [target](https://github.com/NCIOCPL/cgov-digital-platform-qa/wiki/Structure-of-automation-framework#target)
* [test-data](https://github.com/NCIOCPL/cgov-digital-platform-qa/wiki/Structure-of-automation-framework#test-data)

## [configuration](configuration)

### config.properties 
 Property file to store Test configuration. Values may be overridden by creating a local **config.override.properties** file. Includes properties: 
* _environment_ - to specify environment to test (dev, stage, local)
* _screen breakpoints_
* _browser.active_ - to specify browser instance to test with (chrome, chromeheadless, firefox, firefoxheadless)
* _timeout.implicit_ - used to specify default timeout for WebDriver implicit wait
* _timeout.mousewait_ - used to specify default value for Action class, used to perform mouse action (e.g. hover)


## [src...framework](src...framework)
## main->java->gov->cancer-> framework

### AutoSuggestHelper class 
Helper class for selecting an entry from an autosuggest list. Requires a WebDriver instance and element representing text field to select from. 

* _SelectExact_ - method to select an option from a dropdown autosuggested table. Requires an 'exact' text to send to the textField and css selector of items in drop down table. It sends 'exact' text to the form, then waits until autosuggested option elements are displayed on a page, presses a 'Arrow Down' key and then presses 'Enter' key.


### Breakpoint
### BrowserManager
### ClickUtil
### Configuration
### ElementChange
### ElementHelper
### ExcellDataReader
### ExcellWorksheet
### IResize 
### LinkHelper
### MouseActionHelper
### ParsedURL
### ScrollUtil
### WaitUtil

## [src...pageobject](src...pageobject)
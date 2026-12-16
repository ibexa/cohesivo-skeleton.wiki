ibexa/cohesivo-skeleton v6.0.0 change log

Changes since ibexa/experience-skeleton v5.0.11

## [ibexa/activity-log](https://github.com/ibexa/activity-log) changes between [v5.0.11](https://github.com/ibexa/activity-log/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/activity-log/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#159](https://github.com/ibexa/activity-log/pull/159))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#163](https://github.com/ibexa/activity-log/pull/163))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#170](https://github.com/ibexa/activity-log/pull/170))
- [IBX-11413](https://issues.support.ibexa.co/issue/IBX-11413): Use design-system dropdown component ([#160](https://github.com/ibexa/activity-log/pull/160))
- [IBX-11909](https://issues.support.ibexa.co/issue/IBX-11909): Adjusted Behat steps to renamed Administration menu item ([#174](https://github.com/ibexa/activity-log/pull/174))
- [IBX-12322](https://issues.support.ibexa.co/issue/IBX-12322): Used the shared container shadow variable
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#175](https://github.com/ibexa/activity-log/pull/175))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#179](https://github.com/ibexa/activity-log/pull/179))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#181](https://github.com/ibexa/activity-log/pull/181))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#183](https://github.com/ibexa/activity-log/pull/183))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate #184
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#185](https://github.com/ibexa/activity-log/pull/185))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#186](https://github.com/ibexa/activity-log/pull/186))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#192](https://github.com/ibexa/activity-log/pull/192))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the Doctrine type comments and turned the SERIAL columns into identity columns on 6.0 ([#168](https://github.com/ibexa/activity-log/pull/168))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped removing the type comments when there are none ([#197](https://github.com/ibexa/activity-log/pull/197))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#199](https://github.com/ibexa/activity-log/pull/199))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Replaced the SERIAL conversion loop with plain SQL statements ([#200](https://github.com/ibexa/activity-log/pull/200))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Typed the TABLES constant ([#201](https://github.com/ibexa/activity-log/pull/201))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#204](https://github.com/ibexa/activity-log/pull/204))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#203](https://github.com/ibexa/activity-log/pull/203))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#205](https://github.com/ibexa/activity-log/pull/205))
- [IBX-12814](https://issues.support.ibexa.co/issue/IBX-12814): Added Activity Log entries for bulk translation jobs ([#195](https://github.com/ibexa/activity-log/pull/195))
- [IBX-12993](https://issues.support.ibexa.co/issue/IBX-12993): Removed the frame from the activity log list ([#211](https://github.com/ibexa/activity-log/pull/211))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Tagged provisioners for the Cohesivo edition ([#214](https://github.com/ibexa/activity-log/pull/214))
- [IBX-13062](https://issues.support.ibexa.co/issue/IBX-13062): Recorded v3 REST requests as the rest source ([#216](https://github.com/ibexa/activity-log/pull/216))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#169](https://github.com/ibexa/activity-log/pull/169))
- [IBX-13056](https://issues.support.ibexa.co/issue/IBX-13056): Fixed order of activity log entries logged in the same second ([#212](https://github.com/ibexa/activity-log/pull/212))
- [IBX-13186](https://issues.support.ibexa.co/issue/IBX-13186): Removed the edition badges from the REST endpoints ([#219](https://github.com/ibexa/activity-log/pull/219))
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Tagged the provisioners for the Commerce SDK install type ([#217](https://github.com/ibexa/activity-log/pull/217))
- [IBX-13496](https://issues.support.ibexa.co/issue/IBX-13496): Regenerated PHPStan baseline ([#223](https://github.com/ibexa/activity-log/pull/223))

## [ibexa/admin-ui](https://github.com/ibexa/admin-ui) changes between [v5.0.11](https://github.com/ibexa/admin-ui/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/admin-ui/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#1898](https://github.com/ibexa/admin-ui/pull/1898))
- [IBX-11734](https://issues.support.ibexa.co/issue/IBX-11734): Revamped login page ([#1904](https://github.com/ibexa/admin-ui/pull/1904))
- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed primary btn hover color ([#1929](https://github.com/ibexa/admin-ui/pull/1929))
- [IBX-11981](https://issues.support.ibexa.co/issue/IBX-11981): [TS] Added types file for Icon component ([#1948](https://github.com/ibexa/admin-ui/pull/1948))
- [IBX-11914](https://issues.support.ibexa.co/issue/IBX-11914): Moved file size formatter to helper ([#1963](https://github.com/ibexa/admin-ui/pull/1963))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#1933](https://github.com/ibexa/admin-ui/pull/1933))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Added TypeScript translation extraction support ([#1967](https://github.com/ibexa/admin-ui/pull/1967))
- [IBX-12156](https://issues.support.ibexa.co/issue/IBX-12156): Fix readonly value type to boolean only ([#1985](https://github.com/ibexa/admin-ui/pull/1985))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Replaced frontend installation in backend CI ([#1986](https://github.com/ibexa/admin-ui/pull/1986))
- [IBX-11413](https://issues.support.ibexa.co/issue/IBX-11413): Use design-system dropdown component ([#1902](https://github.com/ibexa/admin-ui/pull/1902))
- [IBX-12121](https://issues.support.ibexa.co/issue/IBX-12121): New Cohesivo pages title and favicon ([#1976](https://github.com/ibexa/admin-ui/pull/1976))
- [IBX-12120](https://issues.support.ibexa.co/issue/IBX-12120): Fix account pages issues ([#1975](https://github.com/ibexa/admin-ui/pull/1975))
- [IBX-11685](https://issues.support.ibexa.co/issue/IBX-11685): Fix ids tags missing ([#1958](https://github.com/ibexa/admin-ui/pull/1958))
- [IBX-11774](https://issues.support.ibexa.co/issue/IBX-11774): Changed `location` into `locale` in user settings group configuration ([#1994](https://github.com/ibexa/admin-ui/pull/1994))
- [IBX-11909](https://issues.support.ibexa.co/issue/IBX-11909): new main menu design ([#1944](https://github.com/ibexa/admin-ui/pull/1944))
- [IBX-12067](https://issues.support.ibexa.co/issue/IBX-12067): New fonts ([#1965](https://github.com/ibexa/admin-ui/pull/1965))
- [IBX-12235](https://issues.support.ibexa.co/issue/IBX-12235): Added type declarations for table components ([#2001](https://github.com/ibexa/admin-ui/pull/2001))
- [IBX-11964](https://issues.support.ibexa.co/issue/IBX-11964): Add native app switcher (login rail and back office side panel) ([#1997](https://github.com/ibexa/admin-ui/pull/1997))
- [IBX-12253](https://issues.support.ibexa.co/issue/IBX-12253): Aligned arrow in add translation modal ([#2005](https://github.com/ibexa/admin-ui/pull/2005))
- [IBX-12187](https://issues.support.ibexa.co/issue/IBX-12187): Update form-label bottom margin to match labels design ([#1991](https://github.com/ibexa/admin-ui/pull/1991))
- [IBX-12237](https://issues.support.ibexa.co/issue/IBX-12237): Passed Search extraClasses to InputTextInput wrapper instead of the input ([#2002](https://github.com/ibexa/admin-ui/pull/2002))
- [IBX-12235](https://issues.support.ibexa.co/issue/IBX-12235): Added type declarations for tooltips helper ([#2009](https://github.com/ibexa/admin-ui/pull/2009))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#1974](https://github.com/ibexa/admin-ui/pull/1974))
- [IBX-12056](https://issues.support.ibexa.co/issue/IBX-12056): Applied dark mode to the preview header, kept popups light ([#1995](https://github.com/ibexa/admin-ui/pull/1995))
- [IBX-12251](https://issues.support.ibexa.co/issue/IBX-12251): Aligned low-emphasis table actions on `tertiary-alt` button type ([#2004](https://github.com/ibexa/admin-ui/pull/2004))
- [IBX-11780](https://issues.support.ibexa.co/issue/IBX-11780): Decoupled ContentOnTheFlyProcessor from ContentFormProcessor ([#1969](https://github.com/ibexa/admin-ui/pull/1969))
- [IBX-12195](https://issues.support.ibexa.co/issue/IBX-12195): Added global JS time diff mechanism ([#1992](https://github.com/ibexa/admin-ui/pull/1992))
- [IBX-12236](https://issues.support.ibexa.co/issue/IBX-12236): Renamed Bookmarks to Favourites in the list page and UDW ([#2020](https://github.com/ibexa/admin-ui/pull/2020))
- [IBX-12209](https://issues.support.ibexa.co/issue/IBX-12209): Removed purple shadow from toolbox sidebars ([#2027](https://github.com/ibexa/admin-ui/pull/2027))
- [IBX-12286](https://issues.support.ibexa.co/issue/IBX-12286): Fixed UDW filter checkboxes alignment and selection ([#2025](https://github.com/ibexa/admin-ui/pull/2025))
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Added unified deptrac layers configuration ([#2000](https://github.com/ibexa/admin-ui/pull/2000))
- [IBX-12110](https://issues.support.ibexa.co/issue/IBX-12110): Fixed alert colour, UDW search ring and bookmark icons ([#2007](https://github.com/ibexa/admin-ui/pull/2007))
- [IBX-12334](https://issues.support.ibexa.co/issue/IBX-12334): Fixed styling of the Select translation panel ([#2031](https://github.com/ibexa/admin-ui/pull/2031))
- [IBX-12321](https://issues.support.ibexa.co/issue/IBX-12321): Fixed toggling more than one submenu in the main menu ([#2023](https://github.com/ibexa/admin-ui/pull/2023))
- [IBX-12254](https://issues.support.ibexa.co/issue/IBX-12254): Fixed siteaccess dropdown styling in the content preview header ([#2021](https://github.com/ibexa/admin-ui/pull/2021))
- [IBX-12207](https://issues.support.ibexa.co/issue/IBX-12207): Updated header and main menu styling ([#2015](https://github.com/ibexa/admin-ui/pull/2015))
- [IBX-12285](https://issues.support.ibexa.co/issue/IBX-12285): Rendered the input's extra button as a DS secondary button ([#2032](https://github.com/ibexa/admin-ui/pull/2032))
- [IBX-12277](https://issues.support.ibexa.co/issue/IBX-12277): Fixed the app switcher tooltip, hover states and closing behavior ([#2022](https://github.com/ibexa/admin-ui/pull/2022))
- [IBX-12235](https://issues.support.ibexa.co/issue/IBX-12235): Added type declarations for Popup component ([#2030](https://github.com/ibexa/admin-ui/pull/2030))
- [IBX-12296](https://issues.support.ibexa.co/issue/IBX-12296): Updated headers font size and weight ([#2017](https://github.com/ibexa/admin-ui/pull/2017))
- [IBX-12322](https://issues.support.ibexa.co/issue/IBX-12322): Used the 10% shadow tier for containers
- [IBX-12322](https://issues.support.ibexa.co/issue/IBX-12322): Harmonized container shadows on the DS token
- [IBX-12325](https://issues.support.ibexa.co/issue/IBX-12325): Fixed URL management search form field widths ([#2042](https://github.com/ibexa/admin-ui/pull/2042))
- [IBX-12405](https://issues.support.ibexa.co/issue/IBX-12405): Fixed Close button alignment in the content preview header ([#2053](https://github.com/ibexa/admin-ui/pull/2053))
- [IBX-12367](https://issues.support.ibexa.co/issue/IBX-12367): Fixed Tab key issues in the content view ([#2044](https://github.com/ibexa/admin-ui/pull/2044))
- [IBX-12404](https://issues.support.ibexa.co/issue/IBX-12404): Fixed the items filter lookup in the legacy dropdown ([#2054](https://github.com/ibexa/admin-ui/pull/2054))
- [IBX-12376](https://issues.support.ibexa.co/issue/IBX-12376): Aligned sidebar chevron icons when the main menu scrolls ([#2041](https://github.com/ibexa/admin-ui/pull/2041))
- [IBX-12421](https://issues.support.ibexa.co/issue/IBX-12421): Restored hiding of the inactive mark-as-read/unread notification button ([#2055](https://github.com/ibexa/admin-ui/pull/2055))
- [IBX-12311](https://issues.support.ibexa.co/issue/IBX-12311): Kept main menu labels at the regular font weight
- [IBX-12311](https://issues.support.ibexa.co/issue/IBX-12311): Kept the main menu icon-to-label gap at 8px
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Convert Behat annotations to attributes and add PHP suite configuration ([#2038](https://github.com/ibexa/admin-ui/pull/2038))
- [IBX-12406](https://issues.support.ibexa.co/issue/IBX-12406): Fixed the Favourites main menu icon ([#2057](https://github.com/ibexa/admin-ui/pull/2057))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#2068](https://github.com/ibexa/admin-ui/pull/2068))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Removed generic translation extractors from Admin UI ([#1993](https://github.com/ibexa/admin-ui/pull/1993))
- [IBX-12171](https://issues.support.ibexa.co/issue/IBX-12171): Align main menu collapse button with the tree header ([#2079](https://github.com/ibexa/admin-ui/pull/2079))
- [IBX-12485](https://issues.support.ibexa.co/issue/IBX-12485): Sized and spaced the account footer links ([#2070](https://github.com/ibexa/admin-ui/pull/2070))
- [IBX-12479](https://issues.support.ibexa.co/issue/IBX-12479): Drew one focus ring around the whole main menu row ([#2076](https://github.com/ibexa/admin-ui/pull/2076))
- [IBX-12482](https://issues.support.ibexa.co/issue/IBX-12482): Spaced the main menu group label from its separator ([#2074](https://github.com/ibexa/admin-ui/pull/2074))
- [IBX-12481](https://issues.support.ibexa.co/issue/IBX-12481): Aligned the main menu icons to a 20px inset ([#2073](https://github.com/ibexa/admin-ui/pull/2073))
- [IBX-12486](https://issues.support.ibexa.co/issue/IBX-12486): Set the account headline colour explicitly ([#2071](https://github.com/ibexa/admin-ui/pull/2071))
- [IBX-12489](https://issues.support.ibexa.co/issue/IBX-12489): Removed the hard-coded tab order from the login form ([#2072](https://github.com/ibexa/admin-ui/pull/2072))
- [IBX-12478](https://issues.support.ibexa.co/issue/IBX-12478): Gave the main menu subsection links a focus ring ([#2077](https://github.com/ibexa/admin-ui/pull/2077))
- [IBX-12480](https://issues.support.ibexa.co/issue/IBX-12480): Removed the Collapse label from the main menu ([#2078](https://github.com/ibexa/admin-ui/pull/2078))
- [IBX-12492](https://issues.support.ibexa.co/issue/IBX-12492): Open side-by-side button is not disabled when no target language is available ([#2081](https://github.com/ibexa/admin-ui/pull/2081))
- [IBX-12188](https://issues.support.ibexa.co/issue/IBX-12188): Replaced legacy alerts and notifications with the design-system Alert ([#2034](https://github.com/ibexa/admin-ui/pull/2034))
- [IBX-11959](https://issues.support.ibexa.co/issue/IBX-11959): Added password requirements info to Set new password screen ([#2014](https://github.com/ibexa/admin-ui/pull/2014))
- [IBX-12399](https://issues.support.ibexa.co/issue/IBX-12399): Aligned multilevel popup menu buttons with the design system ([#2051](https://github.com/ibexa/admin-ui/pull/2051))
- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): [GHA] Added explicit php-version to composer-install steps
- [IBX-10639](https://issues.support.ibexa.co/issue/IBX-10639): Aligned the table header notice icon with its label ([#2056](https://github.com/ibexa/admin-ui/pull/2056))
- [IBX-12348](https://issues.support.ibexa.co/issue/IBX-12348): Fixed vertical spacing between form fields and sections ([#2043](https://github.com/ibexa/admin-ui/pull/2043))
- [IBX-12355](https://issues.support.ibexa.co/issue/IBX-12355): Fixed main menu Collapse button highlight colour ([#2059](https://github.com/ibexa/admin-ui/pull/2059))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#2080](https://github.com/ibexa/admin-ui/pull/2080))
- [IBX-12444](https://issues.support.ibexa.co/issue/IBX-12444): Fixed stale 'Site:' assertion in UpperMenu::selectSiteContext() ([#2087](https://github.com/ibexa/admin-ui/pull/2087))
- [IBX-12279](https://issues.support.ibexa.co/issue/IBX-12279): Fixed label gaps for checkbox rows, richtext fields and compound legends ([#2040](https://github.com/ibexa/admin-ui/pull/2040))
- [IBX-12094](https://issues.support.ibexa.co/issue/IBX-12094): Added types for popup menu components ([#2094](https://github.com/ibexa/admin-ui/pull/2094))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#2093](https://github.com/ibexa/admin-ui/pull/2093))
- [IBX-12568](https://issues.support.ibexa.co/issue/IBX-12568): Set the login page logo height to 56px ([#2088](https://github.com/ibexa/admin-ui/pull/2088))
- [IBX-11973](https://issues.support.ibexa.co/issue/IBX-11973): Added validation to login and forgot password screens ([#2058](https://github.com/ibexa/admin-ui/pull/2058))
- [IBX-12594](https://issues.support.ibexa.co/issue/IBX-12594): Required ibexa/jms-translation-bundle ^3.0 ([#2092](https://github.com/ibexa/admin-ui/pull/2092))
- [IBX-12664](https://issues.support.ibexa.co/issue/IBX-12664): Added siteaccess-aware headless mode configuration ([#2109](https://github.com/ibexa/admin-ui/pull/2109))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#2100](https://github.com/ibexa/admin-ui/pull/2100))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Regenerated the deprecation baseline against current 6.0 dependencies ([#2113](https://github.com/ibexa/admin-ui/pull/2113))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Fixed dynamic calls to static methods ([#2105](https://github.com/ibexa/admin-ui/pull/2105))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony and template deprecations triggered by admin-ui ([#2112](https://github.com/ibexa/admin-ui/pull/2112))
- [IBX-12442](https://issues.support.ibexa.co/issue/IBX-12442): Stopped the global link colour from overriding design-system buttons ([#2095](https://github.com/ibexa/admin-ui/pull/2095))
- [IBX-12706](https://issues.support.ibexa.co/issue/IBX-12706): Aligned context menu height with design-system buttons ([#2115](https://github.com/ibexa/admin-ui/pull/2115))
- [IBX-12622](https://issues.support.ibexa.co/issue/IBX-12622): URL management page styling ([#2103](https://github.com/ibexa/admin-ui/pull/2103))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped willdurand/js-translation-bundle to ^8.0 for PHP service configuration ([#2117](https://github.com/ibexa/admin-ui/pull/2117))
- [IBX-12659](https://issues.support.ibexa.co/issue/IBX-12659): Fields are not validated for Company ([#2106](https://github.com/ibexa/admin-ui/pull/2106))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#2123](https://github.com/ibexa/admin-ui/pull/2123))
- [IBX-12363](https://issues.support.ibexa.co/issue/IBX-12363): Added a SiteAccessInfoResolver contract for SiteAccess display information ([#2124](https://github.com/ibexa/admin-ui/pull/2124))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Updated the PHPUnit baseline ([#2133](https://github.com/ibexa/admin-ui/pull/2133))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Made constructor arguments that are only passed on plain parameters ([#2132](https://github.com/ibexa/admin-ui/pull/2132))
- [IBX-12583](https://issues.support.ibexa.co/issue/IBX-12583): Replaced help icon with info icon in notices ([#2129](https://github.com/ibexa/admin-ui/pull/2129))
- [IBX-12772](https://issues.support.ibexa.co/issue/IBX-12772): Fixed quick action menu bttns overlapping after base font size change ([#2127](https://github.com/ibexa/admin-ui/pull/2127))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Passed Range constraint options as named arguments ([#2143](https://github.com/ibexa/admin-ui/pull/2143))
- [IBX-12716](https://issues.support.ibexa.co/issue/IBX-12716): Centered SimpleDropdown chevron ([#2139](https://github.com/ibexa/admin-ui/pull/2139))
- [IBX-12094](https://issues.support.ibexa.co/issue/IBX-12094): Added links to popup menu component ([#2140](https://github.com/ibexa/admin-ui/pull/2140))
- [IBX-12653](https://issues.support.ibexa.co/issue/IBX-12653): Properly surface form errors on notification list ([#2141](https://github.com/ibexa/admin-ui/pull/2141))
- [IBX-12805](https://issues.support.ibexa.co/issue/IBX-12805): Targeted the user menu popup by its own class ([#2147](https://github.com/ibexa/admin-ui/pull/2147))
- [IBX-12649](https://issues.support.ibexa.co/issue/IBX-12649): Product picker Product type dropdown issues ([#2102](https://github.com/ibexa/admin-ui/pull/2102))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#2144](https://github.com/ibexa/admin-ui/pull/2144))
- [IBX-12705](https://issues.support.ibexa.co/issue/IBX-12705): Changed base font size to 16px ([#2116](https://github.com/ibexa/admin-ui/pull/2116))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Fixed conflicting InvalidArgumentException import in RequestLocaleListener
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Updated PHPUnit baseline line numbers after php-cs-fixer changes
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Replaced deprecated object state defaultLanguageCode with mainLanguageCode ([#2154](https://github.com/ibexa/admin-ui/pull/2154))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Replaced deprecated UserGroup content property access in role assignment view ([#2155](https://github.com/ibexa/admin-ui/pull/2155))
- [IBX-12727](https://issues.support.ibexa.co/issue/IBX-12727): Fixed clear btn & separator alignment in double input range ([#2130](https://github.com/ibexa/admin-ui/pull/2130))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Injected RepositoryConfigurationProviderInterface instead of the deprecated RepositoryConfigurationProvider service ([#2159](https://github.com/ibexa/admin-ui/pull/2159))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Used RelationType instead of the deprecated Relation constants ([#2160](https://github.com/ibexa/admin-ui/pull/2160))
- [IBX-12394](https://issues.support.ibexa.co/issue/IBX-12394): Kept the draggable dialog 16px away from the right edge of the viewport ([#2110](https://github.com/ibexa/admin-ui/pull/2110))
- [IBX-12537](https://issues.support.ibexa.co/issue/IBX-12537): [Translations management] Bulk selection in Version doesn't work ([#2097](https://github.com/ibexa/admin-ui/pull/2097))
- [IBX-12723](https://issues.support.ibexa.co/issue/IBX-12723): Renamed the profile picture image variation
- [IBX-12094](https://issues.support.ibexa.co/issue/IBX-12094): Fixed popup menu rel param ([#2150](https://github.com/ibexa/admin-ui/pull/2150))
- [IBX-12658](https://issues.support.ibexa.co/issue/IBX-12658): Adapted ChangeOwnerLimitationMapperTest to PHPUnit attributes
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Removed deprecated legacy components and SiteAccess preview types ([#2167](https://github.com/ibexa/admin-ui/pull/2167))
- [IBX-12552](https://issues.support.ibexa.co/issue/IBX-12552): Stacked notifications around the modal backdrop ([#2090](https://github.com/ibexa/admin-ui/pull/2090))
- [IBX-12487](https://issues.support.ibexa.co/issue/IBX-12487): Used the none button size for the Back to sign in link ([#2137](https://github.com/ibexa/admin-ui/pull/2137))
- [IBX-12219](https://issues.support.ibexa.co/issue/IBX-12219): Rendered the shared tabs through the design system Tabs component ([#2145](https://github.com/ibexa/admin-ui/pull/2145))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#2191](https://github.com/ibexa/admin-ui/pull/2191))
- [IBX-12723](https://issues.support.ibexa.co/issue/IBX-12723): Renamed the profile picture image variation ([#2176](https://github.com/ibexa/admin-ui/pull/2176))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#2196](https://github.com/ibexa/admin-ui/pull/2196))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped deprecated ez_icon_path Twig function ([#2197](https://github.com/ibexa/admin-ui/pull/2197))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Rendered field group names from identifiers in content edit ([#2199](https://github.com/ibexa/admin-ui/pull/2199))
- [IBX-12809](https://issues.support.ibexa.co/issue/IBX-12809): Documented that the headless configuration belongs to the front siteaccess ([#2171](https://github.com/ibexa/admin-ui/pull/2171))
- [IBX-12963](https://issues.support.ibexa.co/issue/IBX-12963): Focused the RichText editor without clicking in Behat ([#2203](https://github.com/ibexa/admin-ui/pull/2203))
- [IBX-12339](https://issues.support.ibexa.co/issue/IBX-12339): Adapted notifier tests to PHPUnit 11 matcher call style
- [IBX-12889](https://issues.support.ibexa.co/issue/IBX-12889): Fixed UDW failing for users without read access to an ancestor of the browsed location ([#2161](https://github.com/ibexa/admin-ui/pull/2161))
- [IBX-12549](https://issues.support.ibexa.co/issue/IBX-12549): Raised focused delete button above email input in invitation modal ([#2185](https://github.com/ibexa/admin-ui/pull/2185))
- [IBX-12721](https://issues.support.ibexa.co/issue/IBX-12721): Aligned the More filters button with the other filter fields ([#2182](https://github.com/ibexa/admin-ui/pull/2182))
- [IBX-12551](https://issues.support.ibexa.co/issue/IBX-12551): Made room for the main menu collapse button focus ring ([#2186](https://github.com/ibexa/admin-ui/pull/2186))
- [IBX-12562](https://issues.support.ibexa.co/issue/IBX-12562): Aligned the VAT rates notice text with its icon ([#2187](https://github.com/ibexa/admin-ui/pull/2187))
- [IBX-12569](https://issues.support.ibexa.co/issue/IBX-12569): Removed the hover colour change from the global search button ([#2181](https://github.com/ibexa/admin-ui/pull/2181))
- [IBX-12553](https://issues.support.ibexa.co/issue/IBX-12553): Fixed clipped focus ring of sub-items header actions ([#2195](https://github.com/ibexa/admin-ui/pull/2195))
- [IBX-12483](https://issues.support.ibexa.co/issue/IBX-12483): Added the instructions to the forgot password page ([#2183](https://github.com/ibexa/admin-ui/pull/2183))
- [IBX-12710](https://issues.support.ibexa.co/issue/IBX-12710): Simplified main menu naming ([#2179](https://github.com/ibexa/admin-ui/pull/2179))
- [IBX-12560](https://issues.support.ibexa.co/issue/IBX-12560): Centred icons with labels in the simple dropdown, URL list and form-theme buttons ([#2138](https://github.com/ibexa/admin-ui/pull/2138))
- [IBX-12652](https://issues.support.ibexa.co/issue/IBX-12652): Added the headless.documentation_url setting ([#2146](https://github.com/ibexa/admin-ui/pull/2146))
- [IBX-13040](https://issues.support.ibexa.co/issue/IBX-13040): Translated the dropdown placeholder in the field's translation domain ([#2207](https://github.com/ibexa/admin-ui/pull/2207))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#2209](https://github.com/ibexa/admin-ui/pull/2209))
- [IBX-11315](https://issues.support.ibexa.co/issue/IBX-11315): Fixed creating content types when the default language does not exist ([#2192](https://github.com/ibexa/admin-ui/pull/2192))
- [IBX-12484](https://issues.support.ibexa.co/issue/IBX-12484): Set the login Forgot your password link spacing to 16px ([#2184](https://github.com/ibexa/admin-ui/pull/2184))
- [IBX-12743](https://issues.support.ibexa.co/issue/IBX-12743): Aligned the spacing between role assignment limitation radios and their fields ([#2204](https://github.com/ibexa/admin-ui/pull/2204))
- [IBX-12712](https://issues.support.ibexa.co/issue/IBX-12712): Fix missing spacing between Custom range dropdown and date picker in search filters ([#2206](https://github.com/ibexa/admin-ui/pull/2206))
- [IBX-13152](https://issues.support.ibexa.co/issue/IBX-13152): [GHA] Removed obsolete cross-org workflow
- [IBX-12545](https://issues.support.ibexa.co/issue/IBX-12545): Showed the DS error state on invalid fields and kept labels neutral ([#2180](https://github.com/ibexa/admin-ui/pull/2180))
- [IBX-11843](https://issues.support.ibexa.co/issue/IBX-11843): Removed the red error background from legacy fields ([#2205](https://github.com/ibexa/admin-ui/pull/2205))
- [IBX-12475](https://issues.support.ibexa.co/issue/IBX-12475): Passed grouped choices through to the DS dropdown ([#2067](https://github.com/ibexa/admin-ui/pull/2067))
- [IBX-12872](https://issues.support.ibexa.co/issue/IBX-12872): Fixed link in the "Location(s) added" notification in Sub-items ([#2193](https://github.com/ibexa/admin-ui/pull/2193))
- [IBX-13147](https://issues.support.ibexa.co/issue/IBX-13147): Upgraded Pagerfanta to v4 ([#2222](https://github.com/ibexa/admin-ui/pull/2222))
- [IBX-13154](https://issues.support.ibexa.co/issue/IBX-13154): Fixed orphaned tooltip when its trigger element is removed ([#2223](https://github.com/ibexa/admin-ui/pull/2223))
- [IBX-12726](https://issues.support.ibexa.co/issue/IBX-12726): Removed duplicated Section validation constraints ([#2225](https://github.com/ibexa/admin-ui/pull/2225))
- [IBX-13134](https://issues.support.ibexa.co/issue/IBX-13134): Fixed UDW locations endpoint returning only 25 locations ([#2220](https://github.com/ibexa/admin-ui/pull/2220))
- [IBX-13237](https://issues.support.ibexa.co/issue/IBX-13237): Skipped the admin error page for API Platform requests ([#2233](https://github.com/ibexa/admin-ui/pull/2233))
- [IBX-12993](https://issues.support.ibexa.co/issue/IBX-12993): Removed the content frame and section title underline ([#2211](https://github.com/ibexa/admin-ui/pull/2211))
- [IBX-13128](https://issues.support.ibexa.co/issue/IBX-13128): Fixed back office locale being reverted after sub-requests ([#2218](https://github.com/ibexa/admin-ui/pull/2218))
- [IBX-12216](https://issues.support.ibexa.co/issue/IBX-12216): Restyled email templates to the Cohesivo email design ([#2189](https://github.com/ibexa/admin-ui/pull/2189))
- [IBX-13238](https://issues.support.ibexa.co/issue/IBX-13238): Used problem+json detail as request error message ([#2235](https://github.com/ibexa/admin-ui/pull/2235))
- [IBX-12711](https://issues.support.ibexa.co/issue/IBX-12711): Allowed users to set how often notifications are checked ([#2224](https://github.com/ibexa/admin-ui/pull/2224))
- [IBX-13212](https://issues.support.ibexa.co/issue/IBX-13212): Deprecated the UserGroupIdentifier parser ([#2230](https://github.com/ibexa/admin-ui/pull/2230))
- [IBX-13212](https://issues.support.ibexa.co/issue/IBX-13212): Removed the UserGroupIdentifier parser and used UserService::isUserGroup() ([#2231](https://github.com/ibexa/admin-ui/pull/2231))
- [IBX-13269](https://issues.support.ibexa.co/issue/IBX-13269) Added BO locale helper ([#2244](https://github.com/ibexa/admin-ui/pull/2244))
- [IBX-12734](https://issues.support.ibexa.co/issue/IBX-12734): Rendered small dropdowns with the design system ([#2212](https://github.com/ibexa/admin-ui/pull/2212))
- [IBX-13090](https://issues.support.ibexa.co/issue/IBX-13090): Pointed the Behat blocks helper at the Content category group ([#2216](https://github.com/ibexa/admin-ui/pull/2216))
- [IBX-12720](https://issues.support.ibexa.co/issue/IBX-12720): Aligned the close button with the first text line in header-less modals ([#2239](https://github.com/ibexa/admin-ui/pull/2239))
- [IBX-12650](https://issues.support.ibexa.co/issue/IBX-12650): Showed the preview mode buttons' focus ring for keyboard focus only ([#2242](https://github.com/ibexa/admin-ui/pull/2242))
- [IBX-12854](https://issues.support.ibexa.co/issue/IBX-12854): Fixed login page footer overlapping the Sign in button with large font size ([#2240](https://github.com/ibexa/admin-ui/pull/2240))
- [IBX-12714](https://issues.support.ibexa.co/issue/IBX-12714): Aligned the date picker height with the design system inputs ([#2245](https://github.com/ibexa/admin-ui/pull/2245))
- [IBX-13054](https://issues.support.ibexa.co/issue/IBX-13054): Moved the forgot password hint under the heading and matched it to the design ([#2243](https://github.com/ibexa/admin-ui/pull/2243))
- [IBX-12742](https://issues.support.ibexa.co/issue/IBX-12742): Fixed vertical alignment of radio bttns & checkboxes in form-check ([#2214](https://github.com/ibexa/admin-ui/pull/2214))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Aligned the frontend lint scripts and CI triggers ([#2188](https://github.com/ibexa/admin-ui/pull/2188))
- [IBX-12907](https://issues.support.ibexa.co/issue/IBX-12907): Migrated backend and frontend CI to Blacksmith runners ([#2255](https://github.com/ibexa/admin-ui/pull/2255))
- [IBX-12429](https://issues.support.ibexa.co/issue/IBX-12429): Redesigned the read-only field view and the image preview ([#2201](https://github.com/ibexa/admin-ui/pull/2201))
- [IBX-12582](https://issues.support.ibexa.co/issue/IBX-12582): Fixed the collapse tooltip flashing while the main menu expands ([#2238](https://github.com/ibexa/admin-ui/pull/2238))
- [IBX-12670](https://issues.support.ibexa.co/issue/IBX-12670): Added flip icon alias ([#2226](https://github.com/ibexa/admin-ui/pull/2226))
- [IBX-12906](https://issues.support.ibexa.co/issue/IBX-12906): Fixed anchor navigation on field group tabs ([#2258](https://github.com/ibexa/admin-ui/pull/2258))
- [IBX-12907](https://issues.support.ibexa.co/issue/IBX-12907): [GHA] Migrated browser tests to Blacksmith runners ([#2266](https://github.com/ibexa/admin-ui/pull/2266))
- [IBX-12906](https://issues.support.ibexa.co/issue/IBX-12906): Merged branch '4.6' into 5.0 ([#2269](https://github.com/ibexa/admin-ui/pull/2269))
- [IBX-13136](https://issues.support.ibexa.co/issue/IBX-13136): Distinguished content types with the same name in limitation choices ([#2229](https://github.com/ibexa/admin-ui/pull/2229))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#2153](https://github.com/ibexa/admin-ui/pull/2153))
- [IBX-12431](https://issues.support.ibexa.co/issue/IBX-12431): Aligned the date time picker colours with the design system ([#2246](https://github.com/ibexa/admin-ui/pull/2246))
- [IBX-13359](https://issues.support.ibexa.co/issue/IBX-13359): Aligned the Sub-items tab title with other content view tabs ([#2254](https://github.com/ibexa/admin-ui/pull/2254))
- [IBX-12687](https://issues.support.ibexa.co/issue/IBX-12687): Aligned checkboxes with the first line of their label ([#2241](https://github.com/ibexa/admin-ui/pull/2241))
- [IBX-13357](https://issues.support.ibexa.co/issue/IBX-13357): Fixed "Nesting level too deep" error when rendering field validation errors ([#2261](https://github.com/ibexa/admin-ui/pull/2261))
- [IBX-12754](https://issues.support.ibexa.co/issue/IBX-12754): Validated field definition default value against submitted field settings ([#2200](https://github.com/ibexa/admin-ui/pull/2200))
- [IBX-13335](https://issues.support.ibexa.co/issue/IBX-13335): Aligned the table header checkbox with the row checkboxes ([#2249](https://github.com/ibexa/admin-ui/pull/2249))
- [IBX-12754](https://issues.support.ibexa.co/issue/IBX-12754): Adapted the default value validator test to 5.0
- [IBX-13331](https://issues.support.ibexa.co/issue/IBX-13331): Fixed the search filters crashing on the design-system Creator clear button ([#2247](https://github.com/ibexa/admin-ui/pull/2247))
- [IBX-12754](https://issues.support.ibexa.co/issue/IBX-12754): Adapted the default value validator test to 6.0
- [IBX-13340](https://issues.support.ibexa.co/issue/IBX-13340): Kept the pressed colour on form-rendered buttons ([#2252](https://github.com/ibexa/admin-ui/pull/2252))
- [IBX-13353](https://issues.support.ibexa.co/issue/IBX-13353): Added getDetailedErrorMessage request helper ([#2263](https://github.com/ibexa/admin-ui/pull/2263))
- [IBX-13363](https://issues.support.ibexa.co/issue/IBX-13363): Fixed heading font on login screens ([#2253](https://github.com/ibexa/admin-ui/pull/2253))
- [IBX-13333](https://issues.support.ibexa.co/issue/IBX-13333): Truncated long user names in UserName with an ellipsis and a tooltip ([#2279](https://github.com/ibexa/admin-ui/pull/2279))
- [IBX-12881](https://issues.support.ibexa.co/issue/IBX-12881): Fixed the float field width in content edit ([#2208](https://github.com/ibexa/admin-ui/pull/2208))
- [IBX-13332](https://issues.support.ibexa.co/issue/IBX-13332): Initialised the design system components in the HTML added after load ([#2248](https://github.com/ibexa/admin-ui/pull/2248))
- [IBX-12719](https://issues.support.ibexa.co/issue/IBX-12719): Aligned the main menu collapse button with the content tree one ([#2287](https://github.com/ibexa/admin-ui/pull/2287))
- [IBX-13513](https://issues.support.ibexa.co/issue/IBX-13513): Fixed flaky tests in admin-ui ([#2289](https://github.com/ibexa/admin-ui/pull/2289))
- [IBX-13513](https://issues.support.ibexa.co/issue/IBX-13513): Caught TimeoutException in ContentActionsMenu fallback
- [IBX-13182](https://issues.support.ibexa.co/issue/IBX-13182): Switched the browser tests to the Cohesivo workflow ([#2291](https://github.com/ibexa/admin-ui/pull/2291))
- [IBX-13513](https://issues.support.ibexa.co/issue/IBX-13513): Waited for the Selection field option before clicking it ([#2301](https://github.com/ibexa/admin-ui/pull/2301))
- [IBX-13507](https://issues.support.ibexa.co/issue/IBX-13507): Changed the logo alt text to Cohesivo ([#2299](https://github.com/ibexa/admin-ui/pull/2299))

## [ibexa/admin-ui-assets](https://github.com/ibexa/admin-ui-assets) changes between [v5.0.11](https://github.com/ibexa/admin-ui-assets/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/admin-ui-assets/releases/tag/v6.0.0)


### Improvements

- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#53](https://github.com/ibexa/admin-ui-assets/pull/53))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implemented TS types configuration ([#55](https://github.com/ibexa/admin-ui-assets/pull/55))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#61](https://github.com/ibexa/admin-ui-assets/pull/61))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Raised code style job PHP version to 8.5
- [IBX-13035](https://issues.support.ibexa.co/issue/IBX-13035): Configured the next-branch build identity with the shared setup-app-git-identity action ([#65](https://github.com/ibexa/admin-ui-assets/pull/65))

## [ibexa/calendar](https://github.com/ibexa/calendar) changes between [v5.0.11](https://github.com/ibexa/calendar/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/calendar/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#94](https://github.com/ibexa/calendar/pull/94))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#98](https://github.com/ibexa/calendar/pull/98))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#101](https://github.com/ibexa/calendar/pull/101))
- [IBX-12110](https://issues.support.ibexa.co/issue/IBX-12110): Fixed colour and spacing of calendar action buttons ([#103](https://github.com/ibexa/calendar/pull/103))
- [IBX-12322](https://issues.support.ibexa.co/issue/IBX-12322): Used the shared container shadow variable
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#102](https://github.com/ibexa/calendar/pull/102))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#107](https://github.com/ibexa/calendar/pull/107))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#108](https://github.com/ibexa/calendar/pull/108))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#110](https://github.com/ibexa/calendar/pull/110))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#111](https://github.com/ibexa/calendar/pull/111))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#112](https://github.com/ibexa/calendar/pull/112))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#114](https://github.com/ibexa/calendar/pull/114))
- [IBX-12693](https://issues.support.ibexa.co/issue/IBX-12693): Fixed Load More btn overlapping hour separator ([#113](https://github.com/ibexa/calendar/pull/113))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Added liip/imagine-bundle deprecations to PHPUnit integration baseline
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#116](https://github.com/ibexa/calendar/pull/116))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#100](https://github.com/ibexa/calendar/pull/100))
- [IBX-12993](https://issues.support.ibexa.co/issue/IBX-12993): Removed the frame from the calendar view ([#117](https://github.com/ibexa/calendar/pull/117))
- [IBX-12856](https://issues.support.ibexa.co/issue/IBX-12856): Fixed events duplicated when loading more in the Calendar day view ([#118](https://github.com/ibexa/calendar/pull/118))
- [IBX-12856](https://issues.support.ibexa.co/issue/IBX-12856): Adapted the merged-up tests to PHPUnit 11
- [IBX-12430](https://issues.support.ibexa.co/issue/IBX-12430): Updated the calendar to reflect the new design ([#120](https://github.com/ibexa/calendar/pull/120))

## [ibexa/collaboration](https://github.com/ibexa/collaboration) changes between [v5.0.11](https://github.com/ibexa/collaboration/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/collaboration/releases/tag/v6.0.0)


### Improvements

- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#112](https://github.com/ibexa/collaboration/pull/112))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Add PHP Behat suite configuration ([#120](https://github.com/ibexa/collaboration/pull/120))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Imported the PHP Behat configuration and removed the YAML suites ([#123](https://github.com/ibexa/collaboration/pull/123))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#124](https://github.com/ibexa/collaboration/pull/124))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#128](https://github.com/ibexa/collaboration/pull/128))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#129](https://github.com/ibexa/collaboration/pull/129))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Regenerated the deprecation baseline against current 6.0 dependencies ([#131](https://github.com/ibexa/collaboration/pull/131))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#130](https://github.com/ibexa/collaboration/pull/130))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#132](https://github.com/ibexa/collaboration/pull/132))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped api-platform/core to ~4.2.12 for PHP service configuration ([#133](https://github.com/ibexa/collaboration/pull/133))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#134](https://github.com/ibexa/collaboration/pull/134))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#135](https://github.com/ibexa/collaboration/pull/135))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the Doctrine type comments and turned the SERIAL columns into identity columns on 6.0 ([#116](https://github.com/ibexa/collaboration/pull/116))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped removing the type comments when there are none ([#137](https://github.com/ibexa/collaboration/pull/137))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#139](https://github.com/ibexa/collaboration/pull/139))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Injected RepositoryConfigurationProviderInterface instead of the deprecated RepositoryConfigurationProvider service ([#141](https://github.com/ibexa/collaboration/pull/141))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#143](https://github.com/ibexa/collaboration/pull/143))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#142](https://github.com/ibexa/collaboration/pull/142))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#145](https://github.com/ibexa/collaboration/pull/145))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped test kernel overrides of deprecated IbexaTestKernel methods ([#144](https://github.com/ibexa/collaboration/pull/144))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#148](https://github.com/ibexa/collaboration/pull/148))
- [IBX-13138](https://issues.support.ibexa.co/issue/IBX-13138): Removed the collaboration onboarding modal and the real-time editing handler registry ([#150](https://github.com/ibexa/collaboration/pull/150))
- [IBX-13138](https://issues.support.ibexa.co/issue/IBX-13138): Removed the deprecated real-time editing HandlerInterface ([#154](https://github.com/ibexa/collaboration/pull/154))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Tagged provisioners for the Cohesivo edition ([#151](https://github.com/ibexa/collaboration/pull/151))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#117](https://github.com/ibexa/collaboration/pull/117))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added Doctrine Migrations baseline for ibexa/collaboration ([#157](https://github.com/ibexa/collaboration/pull/157))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Targeted the test example table migration at 5.0.0
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Tagged the provisioner for the Commerce SDK install type ([#160](https://github.com/ibexa/collaboration/pull/160))
- [IBX-13079](https://issues.support.ibexa.co/issue/IBX-13079): Bumped api-platform/core to 5.0 ([#161](https://github.com/ibexa/collaboration/pull/161))

## [ibexa/connect](https://github.com/ibexa/connect) changes between [v5.0.11](https://github.com/ibexa/connect/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/connect/releases/tag/v6.0.0)


### Improvements

- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#63](https://github.com/ibexa/connect/pull/63))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#68](https://github.com/ibexa/connect/pull/68))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Fixed PostgreSQL server version parameter in CI ([#69](https://github.com/ibexa/connect/pull/69))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#75](https://github.com/ibexa/connect/pull/75))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#76](https://github.com/ibexa/connect/pull/76))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#78](https://github.com/ibexa/connect/pull/78))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed dead service definitions, configured the test profiler and used named Url constraint arguments ([#79](https://github.com/ibexa/connect/pull/79))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Regenerated the deprecation baseline after the Symfony ([#80](https://github.com/ibexa/connect/pull/80))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Removed stale Symfony deprecation entries from the PHPUnit baseline ([#81](https://github.com/ibexa/connect/pull/81))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints and DoctrineBundle 3 ([#82](https://github.com/ibexa/connect/pull/82))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#83](https://github.com/ibexa/connect/pull/83))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Aligned 6.0 branch codebase with Ibexa Code Style v2.3.1
- [IBX-12811](https://issues.support.ibexa.co/issue/IBX-12811): Added `#[AsTaggedItem]` index to action handlers ([#85](https://github.com/ibexa/connect/pull/85))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#89](https://github.com/ibexa/connect/pull/89))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped test kernel overrides of deprecated IbexaTestKernel methods ([#90](https://github.com/ibexa/connect/pull/90))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#88](https://github.com/ibexa/connect/pull/88))
- [IBX-13374](https://issues.support.ibexa.co/issue/IBX-13374): Updated the PHPStan baseline ([#93](https://github.com/ibexa/connect/pull/93))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#66](https://github.com/ibexa/connect/pull/66))

## [ibexa/connector-ai](https://github.com/ibexa/connector-ai) changes between [v5.0.11](https://github.com/ibexa/connector-ai/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/connector-ai/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#180](https://github.com/ibexa/connector-ai/pull/180))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#193](https://github.com/ibexa/connector-ai/pull/193))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#202](https://github.com/ibexa/connector-ai/pull/202))
- [IBX-11413](https://issues.support.ibexa.co/issue/IBX-11413): Use design-system dropdown component ([#203](https://github.com/ibexa/connector-ai/pull/203))
- [IBX-11909](https://issues.support.ibexa.co/issue/IBX-11909): Adjusted Behat steps to renamed Administration menu item ([#207](https://github.com/ibexa/connector-ai/pull/207))
- [IBX-12251](https://issues.support.ibexa.co/issue/IBX-12251): Aligned low-emphasis table actions on `tertiary-alt` button type ([#206](https://github.com/ibexa/connector-ai/pull/206))
- [IBX-12293](https://issues.support.ibexa.co/issue/IBX-12293): Updated AI Action icon colour and placement ([#208](https://github.com/ibexa/connector-ai/pull/208))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Fixed PostgreSQL server version parameter in CI ([#214](https://github.com/ibexa/connector-ai/pull/214))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#212](https://github.com/ibexa/connector-ai/pull/212))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Imported the PHP Behat configuration and removed the YAML suites ([#216](https://github.com/ibexa/connector-ai/pull/216))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#205](https://github.com/ibexa/connector-ai/pull/205))
- [IBX-12188](https://issues.support.ibexa.co/issue/IBX-12188): Updated alert selector to the design-system Alert markup ([#210](https://github.com/ibexa/connector-ai/pull/210))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#217](https://github.com/ibexa/connector-ai/pull/217))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#225](https://github.com/ibexa/connector-ai/pull/225))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate #226
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#230](https://github.com/ibexa/connector-ai/pull/230))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Used the mapping form for the All constraint options in validation YAML ([#232](https://github.com/ibexa/connector-ai/pull/232))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Regenerated the deprecation baseline after the Symfony ([#233](https://github.com/ibexa/connector-ai/pull/233))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#234](https://github.com/ibexa/connector-ai/pull/234))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped api-platform/core to ~4.2.12 for PHP service configuration ([#235](https://github.com/ibexa/connector-ai/pull/235))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#239](https://github.com/ibexa/connector-ai/pull/239))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#246](https://github.com/ibexa/connector-ai/pull/246))
- [IBX-12811](https://issues.support.ibexa.co/issue/IBX-12811): Dropped `default_index_method` from AI tagged iterators ([#249](https://github.com/ibexa/connector-ai/pull/249))
- [IBX-12677](https://issues.support.ibexa.co/issue/IBX-12677): [Tests] Removed the synthetic Personalization services from the integration test kernel ([#236](https://github.com/ibexa/connector-ai/pull/236))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the Doctrine type comments and turned the SERIAL columns into identity columns on 6.0 ([#199](https://github.com/ibexa/connector-ai/pull/199))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped removing the type comments when there are none ([#251](https://github.com/ibexa/connector-ai/pull/251))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#253](https://github.com/ibexa/connector-ai/pull/253))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-10481](https://issues.support.ibexa.co/issue/IBX-10481): Targeted the design-system dropdown in AI action list filters
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Used core-search AbstractSortClause instead of deprecated product-catalog alias ([#265](https://github.com/ibexa/connector-ai/pull/265))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#266](https://github.com/ibexa/connector-ai/pull/266))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#264](https://github.com/ibexa/connector-ai/pull/264))
- [IBX-11704](https://issues.support.ibexa.co/issue/IBX-11704): Introduced guidelines prompt with an extension point ([#245](https://github.com/ibexa/connector-ai/pull/245))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#201](https://github.com/ibexa/connector-ai/pull/201))
- [IBX-12961](https://issues.support.ibexa.co/issue/IBX-12961): Added reloading AI model options on model change ([#272](https://github.com/ibexa/connector-ai/pull/272))
- [IBX-12597](https://issues.support.ibexa.co/issue/IBX-12597): Added commands aligning stored AI action configurations with their models ([#244](https://github.com/ibexa/connector-ai/pull/244))
- [IBX-12953](https://issues.support.ibexa.co/issue/IBX-12953): Explained what AI action translations cover ([#278](https://github.com/ibexa/connector-ai/pull/278))
- [IBX-12885](https://issues.support.ibexa.co/issue/IBX-12885): Renamed the resolved prompt to "Final prompt" and added prompt tooltips ([#277](https://github.com/ibexa/connector-ai/pull/277))
- [IBX-13121](https://issues.support.ibexa.co/issue/IBX-13121): Kept the "Any" content type selection in the Suggest taxonomy action ([#275](https://github.com/ibexa/connector-ai/pull/275))
- [IBX-12734](https://issues.support.ibexa.co/issue/IBX-12734): Used the design system small dropdown ([#273](https://github.com/ibexa/connector-ai/pull/273))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added Doctrine Migrations baseline for ibexa/connector-ai ([#259](https://github.com/ibexa/connector-ai/pull/259))
- [IBX-13303](https://issues.support.ibexa.co/issue/IBX-13303): Removed help cursor and focus trigger from AI action tooltips ([#281](https://github.com/ibexa/connector-ai/pull/281))
- [IBX-13218](https://issues.support.ibexa.co/issue/IBX-13218): Added provider authentication and quota exception interfaces ([#279](https://github.com/ibexa/connector-ai/pull/279))
- [IBX-13079](https://issues.support.ibexa.co/issue/IBX-13079): Bumped api-platform/core to 5.0 ([#290](https://github.com/ibexa/connector-ai/pull/290))

## [ibexa/connector-dam](https://github.com/ibexa/connector-dam) changes between [v5.0.11](https://github.com/ibexa/connector-dam/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/connector-dam/releases/tag/v6.0.0)


### Improvements

- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#96](https://github.com/ibexa/connector-dam/pull/96))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#102](https://github.com/ibexa/connector-dam/pull/102))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#103](https://github.com/ibexa/connector-dam/pull/103))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#107](https://github.com/ibexa/connector-dam/pull/107))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#108](https://github.com/ibexa/connector-dam/pull/108))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#110](https://github.com/ibexa/connector-dam/pull/110))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#111](https://github.com/ibexa/connector-dam/pull/111))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#113](https://github.com/ibexa/connector-dam/pull/113))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#101](https://github.com/ibexa/connector-dam/pull/101))
- [IBX-12429](https://issues.support.ibexa.co/issue/IBX-12429): Aligned the DAM image asset preview with the redesigned image field view ([#114](https://github.com/ibexa/connector-dam/pull/114))
- [IBX-13384](https://issues.support.ibexa.co/issue/IBX-13384): Used DS button component for Select from DAM ([#116](https://github.com/ibexa/connector-dam/pull/116))
- [IBX-13378](https://issues.support.ibexa.co/issue/IBX-13378): Fixed DAM search crashing on form fields without brackets ([#117](https://github.com/ibexa/connector-dam/pull/117))
- [IBX-13421](https://issues.support.ibexa.co/issue/IBX-13421): Disabled DAM selection in read-only Image asset field ([#118](https://github.com/ibexa/connector-dam/pull/118))

## [ibexa/connector-openai](https://github.com/ibexa/connector-openai) changes between [v5.0.11](https://github.com/ibexa/connector-openai/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/connector-openai/releases/tag/v6.0.0)


### Improvements

- [IBX-11506](https://issues.support.ibexa.co/issue/IBX-11506): Update AI action toggle selectors ([#76](https://github.com/ibexa/connector-openai/pull/76)) ([#80](https://github.com/ibexa/connector-openai/pull/80))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#84](https://github.com/ibexa/connector-openai/pull/84))
- [IBX-11909](https://issues.support.ibexa.co/issue/IBX-11909): Adjusted Behat steps to renamed Administration menu item ([#85](https://github.com/ibexa/connector-openai/pull/85))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Fixed PostgreSQL server version parameter in CI ([#91](https://github.com/ibexa/connector-openai/pull/91))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#87](https://github.com/ibexa/connector-openai/pull/87))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Imported the PHP Behat configuration and removed the YAML suites ([#93](https://github.com/ibexa/connector-openai/pull/93))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#97](https://github.com/ibexa/connector-openai/pull/97))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#99](https://github.com/ibexa/connector-openai/pull/99))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#102](https://github.com/ibexa/connector-openai/pull/102))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Made the OpenAI action config nodes optional as they carry defaults ([#103](https://github.com/ibexa/connector-openai/pull/103))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#105](https://github.com/ibexa/connector-openai/pull/105))
- [IBX-12677](https://issues.support.ibexa.co/issue/IBX-12677): [Tests] Removed the synthetic Personalization services from the integration test kernel ([#104](https://github.com/ibexa/connector-openai/pull/104))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#107](https://github.com/ibexa/connector-openai/pull/107))
- [IBX-12811](https://issues.support.ibexa.co/issue/IBX-12811): Added `#[AsTaggedItem]` index to action handlers ([#110](https://github.com/ibexa/connector-openai/pull/110))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#114](https://github.com/ibexa/connector-openai/pull/114))
- [IBX-11704](https://issues.support.ibexa.co/issue/IBX-11704): Extended prompt factory with guidelines prompt ([#106](https://github.com/ibexa/connector-openai/pull/106))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Tagged provisioners for the Cohesivo edition ([#119](https://github.com/ibexa/connector-openai/pull/119))
- [IBX-12885](https://issues.support.ibexa.co/issue/IBX-12885): Adjusted browser tests to the "Final prompt" label ([#120](https://github.com/ibexa/connector-openai/pull/120))
- [IBX-13218](https://issues.support.ibexa.co/issue/IBX-13218): Added OpenAI authentication and quota exceptions ([#121](https://github.com/ibexa/connector-openai/pull/121))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#83](https://github.com/ibexa/connector-openai/pull/83))
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Tagged the provisioners for the Commerce SDK install type ([#122](https://github.com/ibexa/connector-openai/pull/122))

## [ibexa/content-forms](https://github.com/ibexa/content-forms) changes between [v5.0.11](https://github.com/ibexa/content-forms/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/content-forms/releases/tag/v6.0.0)


### Improvements

- [IBX-11780](https://issues.support.ibexa.co/issue/IBX-11780): Integrated ContentPublicationStrategyInterface into ContentFormProcessor publish flow ([#113](https://github.com/ibexa/content-forms/pull/113))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#116](https://github.com/ibexa/content-forms/pull/116))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Dropped the SnippetAcceptingContext interface from Behat contexts ([#119](https://github.com/ibexa/content-forms/pull/119))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#120](https://github.com/ibexa/content-forms/pull/120))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#121](https://github.com/ibexa/content-forms/pull/121))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#122](https://github.com/ibexa/content-forms/pull/122))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#123](https://github.com/ibexa/content-forms/pull/123))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#126](https://github.com/ibexa/content-forms/pull/126))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#127](https://github.com/ibexa/content-forms/pull/127))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#129](https://github.com/ibexa/content-forms/pull/129))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped deprecated GroupedContentFormFieldsProvider ([#132](https://github.com/ibexa/content-forms/pull/132))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#133](https://github.com/ibexa/content-forms/pull/133))
- [IBX-13119](https://issues.support.ibexa.co/issue/IBX-13119): Stopped casting an empty image asset ID to 0 in the content form ([#136](https://github.com/ibexa/content-forms/pull/136))
- [IBX-13129](https://issues.support.ibexa.co/issue/IBX-13129): Fixed draft cancel redirecting to the main Location the editor cannot read ([#137](https://github.com/ibexa/content-forms/pull/137))

## [ibexa/content-tree](https://github.com/ibexa/content-tree) changes between [v5.0.11](https://github.com/ibexa/content-tree/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/content-tree/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#121](https://github.com/ibexa/content-tree/pull/121))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#124](https://github.com/ibexa/content-tree/pull/124))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#128](https://github.com/ibexa/content-tree/pull/128))
- [IBX-11413](https://issues.support.ibexa.co/issue/IBX-11413): Use design-system dropdown component ([#122](https://github.com/ibexa/content-tree/pull/122))
- [IBX-12236](https://issues.support.ibexa.co/issue/IBX-12236): Renamed Bookmarks to Favourites in bulk actions ([#130](https://github.com/ibexa/content-tree/pull/130))
- [IBX-11701](https://issues.support.ibexa.co/issue/IBX-11701): Provided extension point for item labels ([#132](https://github.com/ibexa/content-tree/pull/132))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#129](https://github.com/ibexa/content-tree/pull/129))
- [IBX-12418](https://issues.support.ibexa.co/issue/IBX-12418): Aligned trash confirmation modal body with the design system ([#134](https://github.com/ibexa/content-tree/pull/134))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#137](https://github.com/ibexa/content-tree/pull/137))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#138](https://github.com/ibexa/content-tree/pull/138))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#141](https://github.com/ibexa/content-tree/pull/141))
- [IBX-12297](https://issues.support.ibexa.co/issue/IBX-12297): Fixed the Create action in the content tree ([#136](https://github.com/ibexa/content-tree/pull/136))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#145](https://github.com/ibexa/content-tree/pull/145))
- [IBX-12771](https://issues.support.ibexa.co/issue/IBX-12771): Added itemPlugins extension point to Content Tree ([#146](https://github.com/ibexa/content-tree/pull/146))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#147](https://github.com/ibexa/content-tree/pull/147))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#149](https://github.com/ibexa/content-tree/pull/149))
- [IBX-13019](https://issues.support.ibexa.co/issue/IBX-13019): Fixed preselected languages in content tree Add translation modal ([#150](https://github.com/ibexa/content-tree/pull/150))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#127](https://github.com/ibexa/content-tree/pull/127))
- [IBX-12859](https://issues.support.ibexa.co/issue/IBX-12859): Passed the opened context menu state to content tree item plugins ([#151](https://github.com/ibexa/content-tree/pull/151))

## [ibexa/core](https://github.com/ibexa/core) changes between [v5.0.11](https://github.com/ibexa/core/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/core/releases/tag/v6.0.0)


### Improvements

- [IBX-12029](https://issues.support.ibexa.co/issue/IBX-12029): Added content publication strategy contract with synchronous default strategy ([#781](https://github.com/ibexa/core/pull/781))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#773](https://github.com/ibexa/core/pull/773))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Removed DBAL 3.10-deprecated API usage ahead of DBAL 4 upgrade ([#790](https://github.com/ibexa/core/pull/790))
- [IBX-11959](https://issues.support.ibexa.co/issue/IBX-11959): Added message template accessors to Translation value objects ([#795](https://github.com/ibexa/core/pull/795))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Migrated core to Doctrine ORM 3 ([#793](https://github.com/ibexa/core/pull/793))
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Added unified deptrac layers configuration ([#803](https://github.com/ibexa/core/pull/803))
- [IBX-12078](https://issues.support.ibexa.co/issue/IBX-12078): Adjusted index of content id and version to be unique ([#780](https://github.com/ibexa/core/pull/780))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#800](https://github.com/ibexa/core/pull/800))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Convert Behat annotations to attributes and add PHP suite configuration ([#812](https://github.com/ibexa/core/pull/812))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Drop the removed SnippetAcceptingContext interface ([#820](https://github.com/ibexa/core/pull/820))
- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): [GHA] Passed php-version to the Deptrac composer-install
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#822](https://github.com/ibexa/core/pull/822))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#831](https://github.com/ibexa/core/pull/831))
- [IBX-12594](https://issues.support.ibexa.co/issue/IBX-12594): Bumped ibexa/jms-translation-bundle to ^3.0 ([#829](https://github.com/ibexa/core/pull/829))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#837](https://github.com/ibexa/core/pull/837))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#839](https://github.com/ibexa/core/pull/839))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Configured the legacy integration test kernel for property-info and Doctrine native lazy objects ([#840](https://github.com/ibexa/core/pull/840))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Replaced deprecated DBAL quoteIdentifier() calls with quoteSingleIdentifier() ([#841](https://github.com/ibexa/core/pull/841))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped friendsofsymfony/http-cache-bundle to ^3.3 and friendsofsymfony/jsrouting-bundle to ^3.6 for PHP service configuration ([#845](https://github.com/ibexa/core/pull/845))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Required behat/behat ^4.0 and friends-of-behat/mink-extension ^3.0 ([#850](https://github.com/ibexa/core/pull/850))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#851](https://github.com/ibexa/core/pull/851))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#865](https://github.com/ibexa/core/pull/865))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): [Doctrine Migrations] Added Doctrine Migrations-based schema and data install path (inlined SQL) ([#788](https://github.com/ibexa/core/pull/788))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Turned the PostgreSQL SERIAL columns into identity columns ([#866](https://github.com/ibexa/core/pull/866))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped the MariaDB JSON conversion on columns already in 6.0's form ([#876](https://github.com/ibexa/core/pull/876))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#880](https://github.com/ibexa/core/pull/880))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Replaced the SERIAL conversion loop with plain SQL statements ([#881](https://github.com/ibexa/core/pull/881))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Typed the class constants ([#882](https://github.com/ibexa/core/pull/882))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Updated PHPUnit baseline line numbers after php-cs-fixer changes
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Updated PHPStan baseline after merge-up
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Shrunk the PHPUnit deprecation baselines and dropped long-deprecated properties ([#883](https://github.com/ibexa/core/pull/883))
- [IBX-6773](https://issues.support.ibexa.co/issue/IBX-6773): Adapted IdSortClauseQueryBuilderTest to DBAL 4 ([#834](https://github.com/ibexa/core/pull/834))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939), IBX-12861: Merged branch '5.0' into 6.0 ([#899](https://github.com/ibexa/core/pull/899))
- [IBX-12909](https://issues.support.ibexa.co/issue/IBX-12909): Used $this matcher calls in sudo() tests as required by 6.0 code style
- [IBX-12909](https://issues.support.ibexa.co/issue/IBX-12909): Built the CachedPermissionService sudo() test from plain mocks to avoid PHPUnit 11 MockBuilder deprecations
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped long overdue deprecations ([#888](https://github.com/ibexa/core/pull/888))
- [IBX-12271](https://issues.support.ibexa.co/issue/IBX-12271): Migrated Solr image to version 10.0 ([#828](https://github.com/ibexa/core/pull/828))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Stopped setting the deprecated X-Location-Id header ([#891](https://github.com/ibexa/core/pull/891))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#904](https://github.com/ibexa/core/pull/904))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#919](https://github.com/ibexa/core/pull/919))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped getSchemaFiles() and getFixtures() from IbexaTestKernelInterface ([#917](https://github.com/ibexa/core/pull/917))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Moved the integration test fixture from TestKernel::getFixtures() to ibexa.test.fixture_files ([#928](https://github.com/ibexa/core/pull/928))
- [IBX-12847](https://issues.support.ibexa.co/issue/IBX-12847): Aligned the merged UserService decorator test with 6.0 code style and PHPStan baseline
- [IBX-12289](https://issues.support.ibexa.co/issue/IBX-12289): Made the Image field of the Image content type required in clean installs ([#862](https://github.com/ibexa/core/pull/862))
- [IBX-12910](https://issues.support.ibexa.co/issue/IBX-12910): Rolled back transactions on any Throwable, not only Exception ([#902](https://github.com/ibexa/core/pull/902))
- [IBX-12637](https://issues.support.ibexa.co/issue/IBX-12637): Switched the default Article content type's image field to ibexa_image_asset ([#884](https://github.com/ibexa/core/pull/884))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#935](https://github.com/ibexa/core/pull/935))
- [IBX-11315](https://issues.support.ibexa.co/issue/IBX-11315): Made the default language code follow the current SiteAccess languages ([#911](https://github.com/ibexa/core/pull/911))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Fixed ObjectStateLimitation evaluating ContentCreateStruct against the wrong default state ([#885](https://github.com/ibexa/core/pull/885))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the ORM entities' tables without the DBAL API that 4.5 deprecated ([#936](https://github.com/ibexa/core/pull/936))
- [IBX-13117](https://issues.support.ibexa.co/issue/IBX-13117): Skipped image asset thumbnails the current user cannot read ([#950](https://github.com/ibexa/core/pull/950))
- [IBX-13070](https://issues.support.ibexa.co/issue/IBX-13070): Allowed doctrine/orm 3.6.8+ and required doctrine/dbal 4.5 ([#954](https://github.com/ibexa/core/pull/954))
- [IBX-12460](https://issues.support.ibexa.co/issue/IBX-12460): Fixed external storage data not being deleted for legacy field type identifiers ([#827](https://github.com/ibexa/core/pull/827))
- [IBX-13070](https://issues.support.ibexa.co/issue/IBX-13070): Replaced ManagedTablesSchemaAssetFilter with a postGenerateSchema listener ([#939](https://github.com/ibexa/core/pull/939))
- [IBX-12614](https://issues.support.ibexa.co/issue/IBX-12614): Fixed download of files with "#" in name ([#903](https://github.com/ibexa/core/pull/903))
- [IBX-13147](https://issues.support.ibexa.co/issue/IBX-13147): Upgraded Pagerfanta to v4 ([#957](https://github.com/ibexa/core/pull/957))
- [IBX-12964](https://issues.support.ibexa.co/issue/IBX-12964): Rolled back legacy search word index transactions on failure ([#959](https://github.com/ibexa/core/pull/959))
- [IBX-13115](https://issues.support.ibexa.co/issue/IBX-13115): Skipped ImportDataMigration when any content exists ([#962](https://github.com/ibexa/core/pull/962))
- [IBX-13212](https://issues.support.ibexa.co/issue/IBX-13212): Used configured user group content type identifiers in UserService ([#969](https://github.com/ibexa/core/pull/969))
- [IBX-12912](https://issues.support.ibexa.co/issue/IBX-12912): Reset the current user and the cached permission criterion on kernel.reset ([#970](https://github.com/ibexa/core/pull/970))
- [IBX-12912](https://issues.support.ibexa.co/issue/IBX-12912): Replaced the @covers annotations with CoversClass attributes in the reset test
- [IBX-12912](https://issues.support.ibexa.co/issue/IBX-12912): Stopped SchemaBuilderTablesSchemaListenerTest from wiping the shared test database's fixtures
- [IBX-12912](https://issues.support.ibexa.co/issue/IBX-12912): Excluded SchemaBuilderTablesSchemaListenerTest from the legacy integration configs
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Moved content and version languages from the bitmask to join tables ([#941](https://github.com/ibexa/core/pull/941))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Moved the legacy search engine off the language bitmask ([#942](https://github.com/ibexa/core/pull/942))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Moved URL aliases off the language bitmask ([#943](https://github.com/ibexa/core/pull/943))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Moved content types off the language bitmask ([#944](https://github.com/ibexa/core/pull/944))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Moved object states off MaskGenerator ([#945](https://github.com/ibexa/core/pull/945))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Removed the language bitmask ([#946](https://github.com/ibexa/core/pull/946))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Added foreign keys from the language id columns to the language table ([#964](https://github.com/ibexa/core/pull/964))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Renumbered the languages 2, 3, 4… in the order of their ids ([#965](https://github.com/ibexa/core/pull/965))
- [IBX-13101](https://issues.support.ibexa.co/issue/IBX-13101): Fixed the placeholders of the field type validation errors for settings and unknown validators ([#984](https://github.com/ibexa/core/pull/984))
- [IBX-13101](https://issues.support.ibexa.co/issue/IBX-13101): Declared NotFoundException in ContentTypeService::removeFieldDefinition() ([#987](https://github.com/ibexa/core/pull/987))
- [IBX-13101](https://issues.support.ibexa.co/issue/IBX-13101): Sorted content type field definitions by position, then by identifier ([#983](https://github.com/ibexa/core/pull/983))
- [IBX-12913](https://issues.support.ibexa.co/issue/IBX-12913): Reset the matched SiteAccess in the SiteAccess router on kernel.reset ([#985](https://github.com/ibexa/core/pull/985))
- [IBX-12792](https://issues.support.ibexa.co/issue/IBX-12792): Fixed BinaryStreamResponse ([#930](https://github.com/ibexa/core/pull/930))
- [IBX-12792](https://issues.support.ibexa.co/issue/IBX-12792): Used the DataProvider attribute in BinaryStreamResponseTest for 6.0
- [IBX-12907](https://issues.support.ibexa.co/issue/IBX-12907): Migrated backend CI to Blacksmith runners ([#997](https://github.com/ibexa/core/pull/997))
- [IBX-13234](https://issues.support.ibexa.co/issue/IBX-13234): Documented UnauthorizedException on LocationResolver::resolveLocation() ([#973](https://github.com/ibexa/core/pull/973))
- [IBX-13268](https://issues.support.ibexa.co/issue/IBX-13268): Added field and content details to the image thumbnail failure message ([#1004](https://github.com/ibexa/core/pull/1004))
- [IBX-13248](https://issues.support.ibexa.co/issue/IBX-13248): Deprecated running "ibexa:install" without "ibexa.installer.doctrine_migrations" enabled ([#975](https://github.com/ibexa/core/pull/975))
- [IBX-13248](https://issues.support.ibexa.co/issue/IBX-13248): Removed installing without "ibexa.installer.doctrine_migrations" enabled ([#976](https://github.com/ibexa/core/pull/976))
- [IBX-12637](https://issues.support.ibexa.co/issue/IBX-12637): Installed the Article image field as ibexa_image_asset in ImportDataMigration ([#1010](https://github.com/ibexa/core/pull/1010))
- [IBX-13396](https://issues.support.ibexa.co/issue/IBX-13396): Fixed version number collision on concurrent draft creation ([#999](https://github.com/ibexa/core/pull/999))
- [IBX-12914](https://issues.support.ibexa.co/issue/IBX-12914): Reset the SiteAccessService stack and the preview helper's SiteAccess on kernel.reset ([#992](https://github.com/ibexa/core/pull/992))
- [IBX-12914](https://issues.support.ibexa.co/issue/IBX-12914): Used static createStub() calls in the reset tests as required by 5.0 code style
- [IBX-13433](https://issues.support.ibexa.co/issue/IBX-13433): Moved the always available alternative into the translation EXISTS ([#1007](https://github.com/ibexa/core/pull/1007))
- [IBX-12915](https://issues.support.ibexa.co/issue/IBX-12915): Reset the SiteAccess config resolvers' default scope on kernel.reset ([#1016](https://github.com/ibexa/core/pull/1016))
- [IBX-13509](https://issues.support.ibexa.co/issue/IBX-13509): Replaced Ibexa DXP with Cohesivo in the generator meta and the profiler header ([#1022](https://github.com/ibexa/core/pull/1022))
- [IBX-13182](https://issues.support.ibexa.co/issue/IBX-13182): Switched the browser tests to the Cohesivo workflow ([#1023](https://github.com/ibexa/core/pull/1023))
- [IBX-13531](https://issues.support.ibexa.co/issue/IBX-13531): Registered PersonalizationAccess as a blocking limitation ([#1025](https://github.com/ibexa/core/pull/1025))

## [ibexa/core-persistence](https://github.com/ibexa/core-persistence) changes between [v5.0.11](https://github.com/ibexa/core-persistence/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/core-persistence/releases/tag/v6.0.0)


### Improvements

- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replaced deprecated getConnection()/getCountExpression()/getNotExpression() in ExpressionVisitor ([#38](https://github.com/ibexa/core-persistence/pull/38))
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Added unified deptrac layers configuration
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Aligned CI jobs to ubuntu-26.04, PHP 8.4 and actions/checkout v7
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Allowed php-cs-fixer to run on PHP 8.4
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Removed InternalContract attribute
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Added deptrac baseline suppressing current violations
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#39](https://github.com/ibexa/core-persistence/pull/39))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#46](https://github.com/ibexa/core-persistence/pull/46))
- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): [GHA][Backend CI] Passed php-version to the Deptrac composer-install
- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): [GHA][Backend CI] Dropped the dead main push trigger
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#47](https://github.com/ibexa/core-persistence/pull/47))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#49](https://github.com/ibexa/core-persistence/pull/49))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Regenerated the deprecation baseline after the Symfony deprecation fixes ([#50](https://github.com/ibexa/core-persistence/pull/50))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#51](https://github.com/ibexa/core-persistence/pull/51))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#53](https://github.com/ibexa/core-persistence/pull/53))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Restored SQLite integration test suite in CI ([#56](https://github.com/ibexa/core-persistence/pull/56))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Aligned the frontend lint scripts and CI triggers ([#57](https://github.com/ibexa/core-persistence/pull/57))
- [IBX-12756](https://issues.support.ibexa.co/issue/IBX-12756): Ran the integration tests on the Doctrine Migrations install path as well ([#52](https://github.com/ibexa/core-persistence/pull/52))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#55](https://github.com/ibexa/core-persistence/pull/55))

## [ibexa/core-search](https://github.com/ibexa/core-search) changes between [v5.0.11](https://github.com/ibexa/core-search/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/core-search/releases/tag/v6.0.0)


### Improvements

- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Imported the PHP Behat configuration and removed the YAML suites ([#24](https://github.com/ibexa/core-search/pull/24))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#27](https://github.com/ibexa/core-search/pull/27))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#28](https://github.com/ibexa/core-search/pull/28))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan to the PHPStan configuration ([#29](https://github.com/ibexa/core-search/pull/29))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#30](https://github.com/ibexa/core-search/pull/30))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#32](https://github.com/ibexa/core-search/pull/32))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped class aliases for removed product-catalog query classes ([#36](https://github.com/ibexa/core-search/pull/36))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#38](https://github.com/ibexa/core-search/pull/38))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Aligned the frontend lint scripts and CI triggers ([#35](https://github.com/ibexa/core-search/pull/35))

## [ibexa/corporate-account](https://github.com/ibexa/corporate-account) changes between [v5.0.11](https://github.com/ibexa/corporate-account/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/corporate-account/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#361](https://github.com/ibexa/corporate-account/pull/361))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated PARAM_INT_ARRAY with ArrayParameterType ([#373](https://github.com/ibexa/corporate-account/pull/373))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#368](https://github.com/ibexa/corporate-account/pull/368))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#374](https://github.com/ibexa/corporate-account/pull/374))
- [IBX-12251](https://issues.support.ibexa.co/issue/IBX-12251): Aligned low-emphasis table actions on `tertiary-alt` button type ([#377](https://github.com/ibexa/corporate-account/pull/377))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Stated the length of every string column in the schema ([#379](https://github.com/ibexa/corporate-account/pull/379))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Convert Behat annotations to attributes and add PHP suite configuration ([#378](https://github.com/ibexa/corporate-account/pull/378))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#383](https://github.com/ibexa/corporate-account/pull/383))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#375](https://github.com/ibexa/corporate-account/pull/375))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#384](https://github.com/ibexa/corporate-account/pull/384))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#388](https://github.com/ibexa/corporate-account/pull/388))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#389](https://github.com/ibexa/corporate-account/pull/389))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#391](https://github.com/ibexa/corporate-account/pull/391))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed dead REST param converter services and type-hinted the rate limiter by its interface ([#392](https://github.com/ibexa/corporate-account/pull/392))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#394](https://github.com/ibexa/corporate-account/pull/394))
- [IBX-12760](https://issues.support.ibexa.co/issue/IBX-12760): Moved segment value objects from lib to contracts ([#397](https://github.com/ibexa/corporate-account/pull/397))
- [IBX-12677](https://issues.support.ibexa.co/issue/IBX-12677): [Tests] Dropped the Personalization bundle from the integration test kernel ([#398](https://github.com/ibexa/corporate-account/pull/398))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#401](https://github.com/ibexa/corporate-account/pull/401))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#407](https://github.com/ibexa/corporate-account/pull/407))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the Doctrine type comments and turned the SERIAL columns into identity columns on 6.0 ([#371](https://github.com/ibexa/corporate-account/pull/371))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped removing the type comments when there are none ([#411](https://github.com/ibexa/corporate-account/pull/411))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#413](https://github.com/ibexa/corporate-account/pull/413))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Embedded migration Action data alongside "action" ([#415](https://github.com/ibexa/corporate-account/pull/415))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#420](https://github.com/ibexa/corporate-account/pull/420))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#417](https://github.com/ibexa/corporate-account/pull/417))
- [IBX-12797](https://issues.support.ibexa.co/issue/IBX-12797): Dropped Flysystem 2.x from the league/flysystem-memory dev constraint ([#423](https://github.com/ibexa/corporate-account/pull/423))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#424](https://github.com/ibexa/corporate-account/pull/424))
- [IBX-12710](https://issues.support.ibexa.co/issue/IBX-12710): Simplified main menu naming ([#418](https://github.com/ibexa/corporate-account/pull/418))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#430](https://github.com/ibexa/corporate-account/pull/430))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Restored #[CoversNothing] on SchemaAlignmentTest ([#436](https://github.com/ibexa/corporate-account/pull/436))
- [IBX-13072](https://issues.support.ibexa.co/issue/IBX-13072): Added Sales representative block name ([#434](https://github.com/ibexa/corporate-account/pull/434))
- [IBX-13041](https://issues.support.ibexa.co/issue/IBX-13041): Dropped cron/cron dev-master pin ([#431](https://github.com/ibexa/corporate-account/pull/431))
- [IBX-13147](https://issues.support.ibexa.co/issue/IBX-13147): Fixed Pagerfanta adapter generics for shipping addresses ([#438](https://github.com/ibexa/corporate-account/pull/438))
- [IBX-12826](https://issues.support.ibexa.co/issue/IBX-12826): Replaced default index method in company reference resolver locator with #[AsTaggedItem] ([#439](https://github.com/ibexa/corporate-account/pull/439))
- [IBX-12216](https://issues.support.ibexa.co/issue/IBX-12216): Adjusted customer portal password reset email to the new email layout ([#419](https://github.com/ibexa/corporate-account/pull/419))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Tagged provisioners for the Cohesivo edition ([#440](https://github.com/ibexa/corporate-account/pull/440))
- [IBX-12734](https://issues.support.ibexa.co/issue/IBX-12734): Matched the member role dropdown in Behat with the DS dropdown ([#432](https://github.com/ibexa/corporate-account/pull/432))
- [IBX-13090](https://issues.support.ibexa.co/issue/IBX-13090): Registered the customer_portal block category ([#435](https://github.com/ibexa/corporate-account/pull/435))
- [IBX-13295](https://issues.support.ibexa.co/issue/IBX-13295): Passed the company content to the Basic information and Contact person edit forms ([#443](https://github.com/ibexa/corporate-account/pull/443))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#372](https://github.com/ibexa/corporate-account/pull/372))
- [IBX-13186](https://issues.support.ibexa.co/issue/IBX-13186): Removed the edition badges from the REST endpoints ([#446](https://github.com/ibexa/corporate-account/pull/446))
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Tagged the provisioners for the Commerce SDK install type ([#442](https://github.com/ibexa/corporate-account/pull/442))
- [IBX-13332](https://issues.support.ibexa.co/issue/IBX-13332): Used the design system dropdown in the role fields ([#444](https://github.com/ibexa/corporate-account/pull/444))
- [IBX-13296](https://issues.support.ibexa.co/issue/IBX-13296): Fixed company members action btns ([#447](https://github.com/ibexa/corporate-account/pull/447))
- [IBX-13182](https://issues.support.ibexa.co/issue/IBX-13182): Switched the browser tests to the Cohesivo workflow ([#448](https://github.com/ibexa/corporate-account/pull/448))

## [ibexa/cron](https://github.com/ibexa/cron) changes between [v5.0.11](https://github.com/ibexa/cron/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/cron/releases/tag/v6.0.0)


### Improvements

- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#29](https://github.com/ibexa/cron/pull/29))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#31](https://github.com/ibexa/cron/pull/31))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#32](https://github.com/ibexa/cron/pull/32))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-13041](https://issues.support.ibexa.co/issue/IBX-13041): Replaced cron/cron with dragonmantank/cron-expression ([#35](https://github.com/ibexa/cron/pull/35))
- [IBX-13041](https://issues.support.ibexa.co/issue/IBX-13041): Dropped the CronLibraryAdapter test helper ([#37](https://github.com/ibexa/cron/pull/37))
- [IBX-13041](https://issues.support.ibexa.co/issue/IBX-13041): Deprecated cron schedules changing behaviour in 6.0 ([#36](https://github.com/ibexa/cron/pull/36))
- [IBX-13041](https://issues.support.ibexa.co/issue/IBX-13041): Listed minute and hour steps beyond the field range in the 6.0 schedule changes

## [ibexa/dashboard](https://github.com/ibexa/dashboard) changes between [v5.0.11](https://github.com/ibexa/dashboard/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/dashboard/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#178](https://github.com/ibexa/dashboard/pull/178))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#182](https://github.com/ibexa/dashboard/pull/182))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#188](https://github.com/ibexa/dashboard/pull/188))
- [IBX-11780](https://issues.support.ibexa.co/issue/IBX-11780): Switched DashboardPublishFormProcessor to content_type event payload ([#186](https://github.com/ibexa/dashboard/pull/186))
- [IBX-12317](https://issues.support.ibexa.co/issue/IBX-12317): Hid the Page Builder preview links in Dashboard Builder ([#190](https://github.com/ibexa/dashboard/pull/190))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Add PHP Behat suite configuration ([#193](https://github.com/ibexa/dashboard/pull/193))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#196](https://github.com/ibexa/dashboard/pull/196))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#189](https://github.com/ibexa/dashboard/pull/189))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#197](https://github.com/ibexa/dashboard/pull/197))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#201](https://github.com/ibexa/dashboard/pull/201))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#203](https://github.com/ibexa/dashboard/pull/203))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#207](https://github.com/ibexa/dashboard/pull/207))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Regenerated the deprecation baseline after the Symfony deprecation fixes ([#208](https://github.com/ibexa/dashboard/pull/208))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped ibexa/templated-uri-bundle to ^6.0 and friendsofsymfony/http-cache-bundle to ^3.3 for PHP service configuration ([#209](https://github.com/ibexa/dashboard/pull/209))
- [IBX-12677](https://issues.support.ibexa.co/issue/IBX-12677): Dropped ibexa/personalization from require-dev ([#210](https://github.com/ibexa/dashboard/pull/210))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#212](https://github.com/ibexa/dashboard/pull/212))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#213](https://github.com/ibexa/dashboard/pull/213))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Embedded migration Action data alongside "action" ([#219](https://github.com/ibexa/dashboard/pull/219))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped ibexa/templated-uri-bundle dependency ([#224](https://github.com/ibexa/dashboard/pull/224))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped the DefaultRouter alias deprecation from the integration baseline ([#225](https://github.com/ibexa/dashboard/pull/225))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#228](https://github.com/ibexa/dashboard/pull/228))
- [IBX-12694](https://issues.support.ibexa.co/issue/IBX-12694): Fixed the Ibexa news block for the ibexa.ai feed ([#215](https://github.com/ibexa/dashboard/pull/215))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#229](https://github.com/ibexa/dashboard/pull/229))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#187](https://github.com/ibexa/dashboard/pull/187))
- [IBX-12767](https://issues.support.ibexa.co/issue/IBX-12767): Updated the dashboard banner view ([#223](https://github.com/ibexa/dashboard/pull/223))
- [IBX-8221](https://issues.support.ibexa.co/issue/IBX-8221) Preserve existing field settings when adding a block to available blocks ([#191](https://github.com/ibexa/dashboard/pull/191))
- [IBX-12993](https://issues.support.ibexa.co/issue/IBX-12993): Zeroed the card container margin inside dashboard blocks ([#230](https://github.com/ibexa/dashboard/pull/230))
- [IBX-13094](https://issues.support.ibexa.co/issue/IBX-13094): Hid the page name in the Dashboard Builder header ([#232](https://github.com/ibexa/dashboard/pull/232))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Tagged provisioners for the Cohesivo edition ([#234](https://github.com/ibexa/dashboard/pull/234))
- [IBX-13084](https://issues.support.ibexa.co/issue/IBX-13084): Hid the Ibexa news image when the feed item has none ([#236](https://github.com/ibexa/dashboard/pull/236))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#216](https://github.com/ibexa/dashboard/pull/216))
- [IBX-13355](https://issues.support.ibexa.co/issue/IBX-13355): Used the Neutral/30 token for the dashboard background ([#240](https://github.com/ibexa/dashboard/pull/240))
- [IBX-13354](https://issues.support.ibexa.co/issue/IBX-13354): Removed the old-theme decorative circles from the dashboard header ([#239](https://github.com/ibexa/dashboard/pull/239))
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Tagged the provisioners for the Commerce SDK install type ([#237](https://github.com/ibexa/dashboard/pull/237))
- [IBX-13182](https://issues.support.ibexa.co/issue/IBX-13182): Switched the browser tests to the Cohesivo workflow ([#245](https://github.com/ibexa/dashboard/pull/245))
- [IBX-13531](https://issues.support.ibexa.co/issue/IBX-13531): Dropped stored blocks without definition in add_block_to_available_blocks ([#246](https://github.com/ibexa/dashboard/pull/246))

## [ibexa/design-engine](https://github.com/ibexa/design-engine) changes between [v5.0.11](https://github.com/ibexa/design-engine/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/design-engine/releases/tag/v6.0.0)


### Improvements

- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#44](https://github.com/ibexa/design-engine/pull/44))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#45](https://github.com/ibexa/design-engine/pull/45))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#46](https://github.com/ibexa/design-engine/pull/46))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan to the PHPStan configuration ([#48](https://github.com/ibexa/design-engine/pull/48))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#49](https://github.com/ibexa/design-engine/pull/49))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#50](https://github.com/ibexa/design-engine/pull/50))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up

## [ibexa/doctrine-migrations](https://github.com/ibexa/doctrine-migrations) changes between [v5.0.11](https://github.com/ibexa/doctrine-migrations/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/doctrine-migrations/releases/tag/v6.0.0)


### Improvements

- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added AbstractSqlMigration base class with platform-check helpers and addSqlFile()
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Addressed PR review feedback
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed PHPStan return.type errors in DBAL platform test helpers
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added AbstractSqlMigration base class with platform-check helpers and addSqlFile()
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Addressed PR review feedback
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed CI runner corruption from rebase auto-merge
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Converted SqlPlatform to a PHP enum
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#6](https://github.com/ibexa/doctrine-migrations/pull/6))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#11](https://github.com/ibexa/doctrine-migrations/pull/11))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Fixed MariaDB not being recognized as MySQL on DBAL 4 ([#12](https://github.com/ibexa/doctrine-migrations/pull/12))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#22](https://github.com/ibexa/doctrine-migrations/pull/22))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Lifted the schema assets filter for the migrations commands ([#23](https://github.com/ibexa/doctrine-migrations/pull/23))
- [IBX-13070](https://issues.support.ibexa.co/issue/IBX-13070): Removed the schema assets filter subscriber ([#42](https://github.com/ibexa/doctrine-migrations/pull/42))
- [IBX-13225](https://issues.support.ibexa.co/issue/IBX-13225): Exposed AbstractSqlMigration::readSqlFile() for SQL files with parameterized statements ([#44](https://github.com/ibexa/doctrine-migrations/pull/44))
- [IBX-13225](https://issues.support.ibexa.co/issue/IBX-13225): Exposed AbstractSqlMigration::readSqlFile() for SQL files with parameterized statements ([#45](https://github.com/ibexa/doctrine-migrations/pull/45))
- [IBX-13057](https://issues.support.ibexa.co/issue/IBX-13057): Recorded Ibexa migrations in a versions table of their own ([#41](https://github.com/ibexa/doctrine-migrations/pull/41))

## [ibexa/doctrine-schema](https://github.com/ibexa/doctrine-schema) changes between [v5.0.11](https://github.com/ibexa/doctrine-schema/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/doctrine-schema/releases/tag/v6.0.0)


### Improvements

- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Added SchemaAssetsFilterBypassInterface service ([#44](https://github.com/ibexa/doctrine-schema/pull/44))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#45](https://github.com/ibexa/doctrine-schema/pull/45))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#50](https://github.com/ibexa/doctrine-schema/pull/50))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#51](https://github.com/ibexa/doctrine-schema/pull/51))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#53](https://github.com/ibexa/doctrine-schema/pull/53))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#54](https://github.com/ibexa/doctrine-schema/pull/54))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#55](https://github.com/ibexa/doctrine-schema/pull/55))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Added ibexa/doctrine-migrations to require-dev
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Required ibexa/doctrine-migrations explicitly for dev-stability resolution ([#60](https://github.com/ibexa/doctrine-schema/pull/60))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Imported schemas without the DBAL API that 4.5 deprecated ([#61](https://github.com/ibexa/doctrine-schema/pull/61))
- [IBX-13070](https://issues.support.ibexa.co/issue/IBX-13070): Made SchemaBuilder::buildSchema() safe to call while a schema is being built ([#62](https://github.com/ibexa/doctrine-schema/pull/62))
- [IBX-13152](https://issues.support.ibexa.co/issue/IBX-13152): Removed the dead Cross Org PR workflow ([#64](https://github.com/ibexa/doctrine-schema/pull/64))
- [IBX-13070](https://issues.support.ibexa.co/issue/IBX-13070): Removed the unused SchemaAssetsFilterBypass ([#63](https://github.com/ibexa/doctrine-schema/pull/63))

## [ibexa/elasticsearch](https://github.com/ibexa/elasticsearch) changes between [v5.0.11](https://github.com/ibexa/elasticsearch/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/elasticsearch/releases/tag/v6.0.0)


### Improvements

- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#83](https://github.com/ibexa/elasticsearch/pull/83))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#84](https://github.com/ibexa/elasticsearch/pull/84))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#86](https://github.com/ibexa/elasticsearch/pull/86))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#88](https://github.com/ibexa/elasticsearch/pull/88))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#90](https://github.com/ibexa/elasticsearch/pull/90))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Added ibexa/doctrine-migrations to require-dev for CI install parity
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12267](https://issues.support.ibexa.co/issue/IBX-12267): Added Elasticsearch 9 support ([#87](https://github.com/ibexa/elasticsearch/pull/87))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped loading of removed core utils.yml in test setup ([#92](https://github.com/ibexa/elasticsearch/pull/92))

## [ibexa/fastly](https://github.com/ibexa/fastly) changes between [v5.0.11](https://github.com/ibexa/fastly/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/fastly/releases/tag/v6.0.0)


### Improvements

- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#55](https://github.com/ibexa/fastly/pull/55))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#56](https://github.com/ibexa/fastly/pull/56))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#58](https://github.com/ibexa/fastly/pull/58))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped friendsofsymfony/http-cache-bundle to ^3.3 for PHP service configuration ([#59](https://github.com/ibexa/fastly/pull/59))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#60](https://github.com/ibexa/fastly/pull/60))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#61](https://github.com/ibexa/fastly/pull/61))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up

## [ibexa/fieldtype-address](https://github.com/ibexa/fieldtype-address) changes between [v5.0.11](https://github.com/ibexa/fieldtype-address/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/fieldtype-address/releases/tag/v6.0.0)


### Improvements

- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Added the Behat 4 prerelease stability flags to the dev dependencies ([#76](https://github.com/ibexa/fieldtype-address/pull/76))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#69](https://github.com/ibexa/fieldtype-address/pull/69))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#77](https://github.com/ibexa/fieldtype-address/pull/77))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#78](https://github.com/ibexa/fieldtype-address/pull/78))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#79](https://github.com/ibexa/fieldtype-address/pull/79))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#83](https://github.com/ibexa/fieldtype-address/pull/83))
- [IBX-12659](https://issues.support.ibexa.co/issue/IBX-12659): Fields are not validated for Company ([#81](https://github.com/ibexa/fieldtype-address/pull/81))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Applied php-cs-fixer 3.90 fixes ([#85](https://github.com/ibexa/fieldtype-address/pull/85))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#86](https://github.com/ibexa/fieldtype-address/pull/86))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#87](https://github.com/ibexa/fieldtype-address/pull/87))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#89](https://github.com/ibexa/fieldtype-address/pull/89))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#90](https://github.com/ibexa/fieldtype-address/pull/90))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Dropped behat/behat dev dependency ([#91](https://github.com/ibexa/fieldtype-address/pull/91))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#68](https://github.com/ibexa/fieldtype-address/pull/68))
- [IBX-13332](https://issues.support.ibexa.co/issue/IBX-13332): Initialised the design system components of the reloaded address form ([#92](https://github.com/ibexa/fieldtype-address/pull/92))

## [ibexa/fieldtype-matrix](https://github.com/ibexa/fieldtype-matrix) changes between [v5.0.11](https://github.com/ibexa/fieldtype-matrix/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/fieldtype-matrix/releases/tag/v6.0.0)


### Improvements

- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#91](https://github.com/ibexa/fieldtype-matrix/pull/91))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#98](https://github.com/ibexa/fieldtype-matrix/pull/98))
- [IBX-12156](https://issues.support.ibexa.co/issue/IBX-12156): Fix readonly value type to boolean only- #1985 ([#99](https://github.com/ibexa/fieldtype-matrix/pull/99))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#100](https://github.com/ibexa/fieldtype-matrix/pull/100))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#104](https://github.com/ibexa/fieldtype-matrix/pull/104))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#105](https://github.com/ibexa/fieldtype-matrix/pull/105))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#107](https://github.com/ibexa/fieldtype-matrix/pull/107))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#108](https://github.com/ibexa/fieldtype-matrix/pull/108))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#109](https://github.com/ibexa/fieldtype-matrix/pull/109))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped loading of removed core utils.yml in test setup ([#112](https://github.com/ibexa/fieldtype-matrix/pull/112))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#111](https://github.com/ibexa/fieldtype-matrix/pull/111))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#113](https://github.com/ibexa/fieldtype-matrix/pull/113))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#96](https://github.com/ibexa/fieldtype-matrix/pull/96))

## [ibexa/fieldtype-page](https://github.com/ibexa/fieldtype-page) changes between [v5.0.11](https://github.com/ibexa/fieldtype-page/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/fieldtype-page/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#198](https://github.com/ibexa/fieldtype-page/pull/198))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated PARAM_STR_ARRAY/PARAM_INT_ARRAY with ArrayParameterType ([#212](https://github.com/ibexa/fieldtype-page/pull/212))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#203](https://github.com/ibexa/fieldtype-page/pull/203))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#213](https://github.com/ibexa/fieldtype-page/pull/213))
- [IBX-11985](https://issues.support.ibexa.co/issue/IBX-11985): Added headless editing flag to the landing page field settings ([#214](https://github.com/ibexa/fieldtype-page/pull/214))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#218](https://github.com/ibexa/fieldtype-page/pull/218))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#222](https://github.com/ibexa/fieldtype-page/pull/222))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#226](https://github.com/ibexa/fieldtype-page/pull/226))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#217](https://github.com/ibexa/fieldtype-page/pull/217))
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): Dropped SQLite-backed integration tests from CI
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#228](https://github.com/ibexa/fieldtype-page/pull/228))
- [IBX-12603](https://issues.support.ibexa.co/issue/IBX-12603): [GHA][Backend CI] Restored SQLite integration tests ([#233](https://github.com/ibexa/fieldtype-page/pull/233))
- [IBX-12664](https://issues.support.ibexa.co/issue/IBX-12664): Removed the "Edit in the headless Page Builder" field definition setting ([#234](https://github.com/ibexa/fieldtype-page/pull/234))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#235](https://github.com/ibexa/fieldtype-page/pull/235))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed service definitions of classes that no longer exist ([#236](https://github.com/ibexa/fieldtype-page/pull/236))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Replaced deprecated DBAL quoteIdentifier() calls with quoteSingleIdentifier() ([#237](https://github.com/ibexa/fieldtype-page/pull/237))
- [IBX-11634](https://issues.support.ibexa.co/issue/IBX-11634): Adapted the incoming validator tests to PHPUnit 11
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#244](https://github.com/ibexa/fieldtype-page/pull/244))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#252](https://github.com/ibexa/fieldtype-page/pull/252))
- [IBX-12693](https://issues.support.ibexa.co/issue/IBX-12693): Fixed scheduled blocks count ([#247](https://github.com/ibexa/fieldtype-page/pull/247))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Turned the PostgreSQL SERIAL columns into identity columns on 6.0 ([#210](https://github.com/ibexa/fieldtype-page/pull/210))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#257](https://github.com/ibexa/fieldtype-page/pull/257))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#263](https://github.com/ibexa/fieldtype-page/pull/263))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#260](https://github.com/ibexa/fieldtype-page/pull/260))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#264](https://github.com/ibexa/fieldtype-page/pull/264))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#271](https://github.com/ibexa/fieldtype-page/pull/271))
- [IBX-4600](https://issues.support.ibexa.co/issue/IBX-4600): Generated missing zone and block ids in landing page migration ([#254](https://github.com/ibexa/fieldtype-page/pull/254))
- [IBX-4600](https://issues.support.ibexa.co/issue/IBX-4600): Typed constants in LandingPage TypeTest
- [IBX-4600](https://issues.support.ibexa.co/issue/IBX-4600): Aligned missing ids generation with 5.0 codebase
- [IBX-4600](https://issues.support.ibexa.co/issue/IBX-4600): Applied code review suggestions
- [IBX-4600](https://issues.support.ibexa.co/issue/IBX-4600): Aligned LandingPage Type tests with 6.0 codebase
- [IBX-13072](https://issues.support.ibexa.co/issue/IBX-13072): Added block tooltips and marketing block names
- [IBX-12968](https://issues.support.ibexa.co/issue/IBX-12968): Fixed scheduled blocks ([#261](https://github.com/ibexa/fieldtype-page/pull/261))
- [IBX-12984](https://issues.support.ibexa.co/issue/IBX-12984): Added Page Builder block usage reports to the Data Intelligence Layer ([#262](https://github.com/ibexa/fieldtype-page/pull/262))
- [IBX-13090](https://issues.support.ibexa.co/issue/IBX-13090): Added block categories with thumbnails and order ([#275](https://github.com/ibexa/fieldtype-page/pull/275))
- [IBX-13132](https://issues.support.ibexa.co/issue/IBX-13132): Excluded configured content types from block usage reports ([#284](https://github.com/ibexa/fieldtype-page/pull/284))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#211](https://github.com/ibexa/fieldtype-page/pull/211))
- [IBX-12856](https://issues.support.ibexa.co/issue/IBX-12856): Fixed scheduled block events duplicated or skipped when loading more in the Calendar ([#278](https://github.com/ibexa/fieldtype-page/pull/278))
- [IBX-12693](https://issues.support.ibexa.co/issue/IBX-12693): Fixed scheduled blocks count ([#290](https://github.com/ibexa/fieldtype-page/pull/290))
- [IBX-13093](https://issues.support.ibexa.co/issue/IBX-13093): Added a fallback thumbnail for blocks without their own icon ([#286](https://github.com/ibexa/fieldtype-page/pull/286))
- [IBX-13093](https://issues.support.ibexa.co/issue/IBX-13093): Removed redundant admin-ui-assets dependency ([#294](https://github.com/ibexa/fieldtype-page/pull/294))
- [IBX-12430](https://issues.support.ibexa.co/issue/IBX-12430): Updated the calendar event colours to the new design ([#283](https://github.com/ibexa/fieldtype-page/pull/283))
- [IBX-13307](https://issues.support.ibexa.co/issue/IBX-13307): Made the built-in block icons and order independent of the bundle registration order ([#293](https://github.com/ibexa/fieldtype-page/pull/293))
- [IBX-13509](https://issues.support.ibexa.co/issue/IBX-13509): Replaced Ibexa DXP with Cohesivo in the configuration reference ([#297](https://github.com/ibexa/fieldtype-page/pull/297))
- [IBX-13182](https://issues.support.ibexa.co/issue/IBX-13182): Switched the browser tests to the Cohesivo workflow ([#299](https://github.com/ibexa/fieldtype-page/pull/299))
- [IBX-13531](https://issues.support.ibexa.co/issue/IBX-13531): Skipped Page blocks without definition on load and added ibexa:page:remove-undefined-blocks ([#300](https://github.com/ibexa/fieldtype-page/pull/300))

## [ibexa/fieldtype-query](https://github.com/ibexa/fieldtype-query) changes between [v5.0.11](https://github.com/ibexa/fieldtype-query/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/fieldtype-query/releases/tag/v6.0.0)


### Improvements

- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#56](https://github.com/ibexa/fieldtype-query/pull/56))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#58](https://github.com/ibexa/fieldtype-query/pull/58))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#59](https://github.com/ibexa/fieldtype-query/pull/59))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Added ibexa/doctrine-migrations to require-dev
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up

## [ibexa/fieldtype-richtext](https://github.com/ibexa/fieldtype-richtext) changes between [v5.0.11](https://github.com/ibexa/fieldtype-richtext/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/fieldtype-richtext/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#304](https://github.com/ibexa/fieldtype-richtext/pull/304))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated PARAM_STR_ARRAY/PARAM_INT_ARRAY with ArrayParameterType ([#335](https://github.com/ibexa/fieldtype-richtext/pull/335))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#329](https://github.com/ibexa/fieldtype-richtext/pull/329))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#336](https://github.com/ibexa/fieldtype-richtext/pull/336))
- [IBX-12343](https://issues.support.ibexa.co/issue/IBX-12343): Fixed RichText field focus outline colour ([#345](https://github.com/ibexa/fieldtype-richtext/pull/345))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Replaced Admin UI translation test dependency ([#339](https://github.com/ibexa/fieldtype-richtext/pull/339))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Casted rich text migration result to int ([#348](https://github.com/ibexa/fieldtype-richtext/pull/348))
- [IBX-12106](https://issues.support.ibexa.co/issue/IBX-12106): Removed string support from RichText Value and made DOMDocumentLoaderInterface required
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#349](https://github.com/ibexa/fieldtype-richtext/pull/349))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#352](https://github.com/ibexa/fieldtype-richtext/pull/352))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#354](https://github.com/ibexa/fieldtype-richtext/pull/354))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Regenerated the deprecation baseline against current 6.0 dependencies ([#357](https://github.com/ibexa/fieldtype-richtext/pull/357))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#356](https://github.com/ibexa/fieldtype-richtext/pull/356))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Replaced deprecated DBAL quoteIdentifier() calls with quoteSingleIdentifier() ([#358](https://github.com/ibexa/fieldtype-richtext/pull/358))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Removed stale Symfony deprecation entries from the PHPUnit baseline ([#360](https://github.com/ibexa/fieldtype-richtext/pull/360))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#361](https://github.com/ibexa/fieldtype-richtext/pull/361))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#364](https://github.com/ibexa/fieldtype-richtext/pull/364))
- [IBX-12705](https://issues.support.ibexa.co/issue/IBX-12705): Changed base font size to 16px ([#359](https://github.com/ibexa/fieldtype-richtext/pull/359))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Fixed PHPStan errors after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Used RelationType instead of the deprecated Relation constants ([#370](https://github.com/ibexa/fieldtype-richtext/pull/370))
- [IBX-12864](https://issues.support.ibexa.co/issue/IBX-12864): Applied the 6.0 code style to ValidatorDispatcherTest
- [IBX-12271](https://issues.support.ibexa.co/issue/IBX-12271): Switched Solr integration tests to the Solr 10 image ([#376](https://github.com/ibexa/fieldtype-richtext/pull/376))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#377](https://github.com/ibexa/fieldtype-richtext/pull/377))
- [IBX-12289](https://issues.support.ibexa.co/issue/IBX-12289): Added placeholder for unavailable embedded images in richtext editor ([#363](https://github.com/ibexa/fieldtype-richtext/pull/363))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#369](https://github.com/ibexa/fieldtype-richtext/pull/369))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#334](https://github.com/ibexa/fieldtype-richtext/pull/334))
- [IBX-12545](https://issues.support.ibexa.co/issue/IBX-12545): Kept the rich text label neutral in error state ([#375](https://github.com/ibexa/fieldtype-richtext/pull/375))
- [IBX-11843](https://issues.support.ibexa.co/issue/IBX-11843): Removed the red error background from rich text ([#384](https://github.com/ibexa/fieldtype-richtext/pull/384))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Added the language to the RichText storage gateway test fixture ([#391](https://github.com/ibexa/fieldtype-richtext/pull/391))
- [IBX-8962](https://issues.support.ibexa.co/issue/IBX-8962): Fixed saving RichText links with `[`, `]`, stray `%` or extra `#` ([#374](https://github.com/ibexa/fieldtype-richtext/pull/374))

## [ibexa/form-builder](https://github.com/ibexa/form-builder) changes between [v5.0.11](https://github.com/ibexa/form-builder/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/form-builder/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#229](https://github.com/ibexa/form-builder/pull/229))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated PARAM_STR_ARRAY/PARAM_INT_ARRAY with ArrayParameterType ([#244](https://github.com/ibexa/form-builder/pull/244))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#236](https://github.com/ibexa/form-builder/pull/236))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#245](https://github.com/ibexa/form-builder/pull/245))
- [IBX-12056](https://issues.support.ibexa.co/issue/IBX-12056): Applied dark mode to the form builder modal header ([#246](https://github.com/ibexa/form-builder/pull/246))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Removed deprecated sequence-name argument from lastInsertId() ([#253](https://github.com/ibexa/form-builder/pull/253))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#250](https://github.com/ibexa/form-builder/pull/250))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#255](https://github.com/ibexa/form-builder/pull/255))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#247](https://github.com/ibexa/form-builder/pull/247))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#256](https://github.com/ibexa/form-builder/pull/256))
- [IBX-11611](https://issues.support.ibexa.co/issue/IBX-11611): Added dedicated form submissions policies ([#249](https://github.com/ibexa/form-builder/pull/249))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#259](https://github.com/ibexa/form-builder/pull/259))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#260](https://github.com/ibexa/form-builder/pull/260))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#266](https://github.com/ibexa/form-builder/pull/266))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed a dead provider service and declared the class of the field type serializer service ([#267](https://github.com/ibexa/form-builder/pull/267))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Replaced deprecated DBAL quoteIdentifier() calls with quoteSingleIdentifier() ([#268](https://github.com/ibexa/form-builder/pull/268))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#270](https://github.com/ibexa/form-builder/pull/270))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#275](https://github.com/ibexa/form-builder/pull/275))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Turned the PostgreSQL SERIAL columns into identity columns on 6.0 ([#242](https://github.com/ibexa/form-builder/pull/242))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#280](https://github.com/ibexa/form-builder/pull/280))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#290](https://github.com/ibexa/form-builder/pull/290))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#285](https://github.com/ibexa/form-builder/pull/285))
- [IBX-12691](https://issues.support.ibexa.co/issue/IBX-12691): Removed the number input height override in favour of the design system ([#286](https://github.com/ibexa/form-builder/pull/286))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#302](https://github.com/ibexa/form-builder/pull/302))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#243](https://github.com/ibexa/form-builder/pull/243))
- [IBX-11843](https://issues.support.ibexa.co/issue/IBX-11843): Matched the form field invalid rule to the rebranded field type class ([#301](https://github.com/ibexa/form-builder/pull/301))
- [IBX-11843](https://issues.support.ibexa.co/issue/IBX-11843): Kept the invalid form area text neutral ([#298](https://github.com/ibexa/form-builder/pull/298))
- [IBX-13090](https://issues.support.ibexa.co/issue/IBX-13090): Moved the Form block to the forms_campaigns category ([#304](https://github.com/ibexa/form-builder/pull/304))
- [IBX-12684](https://issues.support.ibexa.co/issue/IBX-12684): Removed the app switcher panel from the form preview ([#309](https://github.com/ibexa/form-builder/pull/309))
- [IBX-13332](https://issues.support.ibexa.co/issue/IBX-13332): Initialised the design system components of the added field options ([#310](https://github.com/ibexa/form-builder/pull/310))
- [IBX-8090](https://issues.support.ibexa.co/issue/IBX-8090): Resolved the forms and upload locations by remote ID ([#312](https://github.com/ibexa/form-builder/pull/312))

## [ibexa/graphql](https://github.com/ibexa/graphql) changes between [v5.0.11](https://github.com/ibexa/graphql/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/graphql/releases/tag/v6.0.0)


### Improvements

- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#105](https://github.com/ibexa/graphql/pull/105))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#107](https://github.com/ibexa/graphql/pull/107))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#109](https://github.com/ibexa/graphql/pull/109))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped lexik/jwt-authentication-bundle to ^3.2 for PHP service configuration ([#110](https://github.com/ibexa/graphql/pull/110))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#111](https://github.com/ibexa/graphql/pull/111))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#113](https://github.com/ibexa/graphql/pull/113))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Replaced deprecated object state defaultLanguageCode with mainLanguageCode ([#115](https://github.com/ibexa/graphql/pull/115))
- [IBX-13509](https://issues.support.ibexa.co/issue/IBX-13509): Replaced Ibexa DXP with Cohesivo in the ibexa:graphql:generate-schema descriptions ([#119](https://github.com/ibexa/graphql/pull/119))

## [ibexa/headless-assets](https://github.com/ibexa/headless-assets) changes between [v5.0.11](https://github.com/ibexa/headless-assets/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/headless-assets/releases/tag/v6.0.0)


### Improvements

- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted the Behat suites to PHP configuration ([#27](https://github.com/ibexa/headless-assets/pull/27))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#28](https://github.com/ibexa/headless-assets/pull/28))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#29](https://github.com/ibexa/headless-assets/pull/29))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan to the PHPStan configuration ([#31](https://github.com/ibexa/headless-assets/pull/31))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Replaced minimum-stability with ibexa/core dev requirement ([#32](https://github.com/ibexa/headless-assets/pull/32))
- [IBX-12749](https://issues.support.ibexa.co/issue/IBX-12749): Added frontend-kit packages to the bundle ([#33](https://github.com/ibexa/headless-assets/pull/33))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#36](https://github.com/ibexa/headless-assets/pull/36))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#38](https://github.com/ibexa/headless-assets/pull/38))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Required ibexa/doctrine-migrations for CI install
- [IBX-13036](https://issues.support.ibexa.co/issue/IBX-13036): Removed @qntmgroup/app-switcher from the shipped assets ([#41](https://github.com/ibexa/headless-assets/pull/41))
- [IBX-13065](https://issues.support.ibexa.co/issue/IBX-13065): Removed the @ibexa/ai-assistant-ui vendoring from headless-assets ([#42](https://github.com/ibexa/headless-assets/pull/42))

## [ibexa/http-cache](https://github.com/ibexa/http-cache) changes between [v5.0.11](https://github.com/ibexa/http-cache/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/http-cache/releases/tag/v6.0.0)


### Improvements

- [IBX-11826](https://issues.support.ibexa.co/issue/IBX-11826): Cleaned up http-cache ResponseTagger deprecations ([#82](https://github.com/ibexa/http-cache/pull/82))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Add PHP Behat suite configuration ([#89](https://github.com/ibexa/http-cache/pull/89))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#91](https://github.com/ibexa/http-cache/pull/91))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#92](https://github.com/ibexa/http-cache/pull/92))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suite to PHPUnit 11 ([#93](https://github.com/ibexa/http-cache/pull/93))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#94](https://github.com/ibexa/http-cache/pull/94))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#95](https://github.com/ibexa/http-cache/pull/95))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped friendsofsymfony/http-cache-bundle to ^3.3 and friendsofsymfony/http-cache to ^3.1.2 for PHP service configuration ([#96](https://github.com/ibexa/http-cache/pull/96))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#97](https://github.com/ibexa/http-cache/pull/97))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Applied php-cs-fixer 3.90 fixes ([#98](https://github.com/ibexa/http-cache/pull/98))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#99](https://github.com/ibexa/http-cache/pull/99))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Set PHP 8.5 image for Varnish 9 browser tests ([#106](https://github.com/ibexa/http-cache/pull/106))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped varnish5.vcl ([#107](https://github.com/ibexa/http-cache/pull/107))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Tagged REST CachedValue and Location redirects directly instead of rewriting the X-Location-Id header ([#105](https://github.com/ibexa/http-cache/pull/105))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#109](https://github.com/ibexa/http-cache/pull/109))
- [IBX-13012](https://issues.support.ibexa.co/issue/IBX-13012): Removed Varnish 7 support ([#113](https://github.com/ibexa/http-cache/pull/113))

## [ibexa/i18n](https://github.com/ibexa/i18n) changes between [v5.0.11](https://github.com/ibexa/i18n/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/i18n/releases/tag/v6.0.0)


### Improvements

- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): Updated GitHub Actions workflows to org standard ([#102](https://github.com/ibexa/i18n/pull/102))
- [IBX-12763](https://issues.support.ibexa.co/issue/IBX-12763): Removed the ibexa/personalization translations ([#105](https://github.com/ibexa/i18n/pull/105))
- [IBX-13159](https://issues.support.ibexa.co/issue/IBX-13159): Removed the real-time collaborative editing translations ([#113](https://github.com/ibexa/i18n/pull/113))
- [IBX-10768](https://issues.support.ibexa.co/issue/IBX-10768): Removed the automated translation translations ([#119](https://github.com/ibexa/i18n/pull/119))
- [IBX-13439](https://issues.support.ibexa.co/issue/IBX-13439): Added the source strings of ibexa/api-platform ([#126](https://github.com/ibexa/i18n/pull/126))

## [ibexa/image-editor](https://github.com/ibexa/image-editor) changes between [v5.0.11](https://github.com/ibexa/image-editor/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/image-editor/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#130](https://github.com/ibexa/image-editor/pull/130))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#133](https://github.com/ibexa/image-editor/pull/133))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#136](https://github.com/ibexa/image-editor/pull/136))
- [IBX-12056](https://issues.support.ibexa.co/issue/IBX-12056): Applied dark mode to the image editor header ([#137](https://github.com/ibexa/image-editor/pull/137))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#139](https://github.com/ibexa/image-editor/pull/139))
- [IBX-12188](https://issues.support.ibexa.co/issue/IBX-12188): Replaced hand-rolled alert markup with the design-system Alert ([#144](https://github.com/ibexa/image-editor/pull/144))
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): Dropped SQLite-backed integration tests from CI
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): Declared DATABASE_URL in the integration PHPUnit config
- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): [GHA] Standardized the 6.0-only integration test jobs
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#150](https://github.com/ibexa/image-editor/pull/150))
- [IBX-12603](https://issues.support.ibexa.co/issue/IBX-12603): [GHA][Backend CI] Restored SQLite integration tests ([#151](https://github.com/ibexa/image-editor/pull/151))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#152](https://github.com/ibexa/image-editor/pull/152))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Fixed dynamic calls to static methods ([#153](https://github.com/ibexa/image-editor/pull/153))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#154](https://github.com/ibexa/image-editor/pull/154))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#155](https://github.com/ibexa/image-editor/pull/155))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#158](https://github.com/ibexa/image-editor/pull/158))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#135](https://github.com/ibexa/image-editor/pull/135))
- [IBX-12670](https://issues.support.ibexa.co/issue/IBX-12670): Fixed missing flip action icon ([#159](https://github.com/ibexa/image-editor/pull/159))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#157](https://github.com/ibexa/image-editor/pull/157))
- [IBX-12717](https://issues.support.ibexa.co/issue/IBX-12717): Aligned image editor header with the design system ([#160](https://github.com/ibexa/image-editor/pull/160))

## [ibexa/image-picker](https://github.com/ibexa/image-picker) changes between [v5.0.11](https://github.com/ibexa/image-picker/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/image-picker/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#135](https://github.com/ibexa/image-picker/pull/135))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#138](https://github.com/ibexa/image-picker/pull/138))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#141](https://github.com/ibexa/image-picker/pull/141))
- [IBX-12236](https://issues.support.ibexa.co/issue/IBX-12236): Renamed Bookmarks to Favourites in the image picker ([#145](https://github.com/ibexa/image-picker/pull/145))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Fixed PostgreSQL server version parameter in CI ([#148](https://github.com/ibexa/image-picker/pull/148))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Added the Behat 4 prerelease stability flags to the dev dependencies ([#150](https://github.com/ibexa/image-picker/pull/150))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#142](https://github.com/ibexa/image-picker/pull/142))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#151](https://github.com/ibexa/image-picker/pull/151))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#152](https://github.com/ibexa/image-picker/pull/152))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan to the PHPStan configuration ([#155](https://github.com/ibexa/image-picker/pull/155))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#156](https://github.com/ibexa/image-picker/pull/156))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#157](https://github.com/ibexa/image-picker/pull/157))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Added ibexa/doctrine-migrations to require-dev for CI install parity
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#159](https://github.com/ibexa/image-picker/pull/159))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Dropped behat/behat dev dependency ([#161](https://github.com/ibexa/image-picker/pull/161))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Tagged provisioners for the Cohesivo edition ([#162](https://github.com/ibexa/image-picker/pull/162))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#140](https://github.com/ibexa/image-picker/pull/140))
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Tagged the provisioners for the Commerce SDK install type ([#163](https://github.com/ibexa/image-picker/pull/163))

## [ibexa/installer](https://github.com/ibexa/installer) changes between [v5.0.11](https://github.com/ibexa/installer/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/installer/releases/tag/v6.0.0)


### Improvements

- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replaced deprecated platform getName() checks with instanceof ([#214](https://github.com/ibexa/installer/pull/214))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Passed SchemaAssetsFilterBypassInterface through to CoreInstaller ([#216](https://github.com/ibexa/installer/pull/216))
- [IBX-12078](https://issues.support.ibexa.co/issue/IBX-12078): Added unique key for content and version columns ([#212](https://github.com/ibexa/installer/pull/212))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#217](https://github.com/ibexa/installer/pull/217))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the unused Behat dev dependencies ([#223](https://github.com/ibexa/installer/pull/223))
- [IBX-12065](https://issues.support.ibexa.co/issue/IBX-12065): Added ibexa_segment_metadata table to 5.0-to-6.0 upgrade scripts ([#219](https://github.com/ibexa/installer/pull/219))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#226](https://github.com/ibexa/installer/pull/226))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#227](https://github.com/ibexa/installer/pull/227))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#228](https://github.com/ibexa/installer/pull/228))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped friendsofsymfony/jsrouting-bundle to ^3.6 for PHP service configuration ([#229](https://github.com/ibexa/installer/pull/229))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints and DoctrineBundle 3 ([#230](https://github.com/ibexa/installer/pull/230))
- [IBX-12501](https://issues.support.ibexa.co/issue/IBX-12501): Added auto translation review status and creation date index to 5.0-to-6.0 upgrade scripts ([#231](https://github.com/ibexa/installer/pull/231))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#232](https://github.com/ibexa/installer/pull/232))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed gaps in the 5.0 to 6.0 upgrade scripts ([#236](https://github.com/ibexa/installer/pull/236))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped support for the deprecated ibexa.installer.provisioner.content service tag ([#244](https://github.com/ibexa/installer/pull/244))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Embedded migration Action data alongside "action" instead of under "value" ([#245](https://github.com/ibexa/installer/pull/245))
- [IBX-13070](https://issues.support.ibexa.co/issue/IBX-13070): Dropped the schema assets filter bypass from the product installers ([#248](https://github.com/ibexa/installer/pull/248))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Added Cohesivo edition installer ([#251](https://github.com/ibexa/installer/pull/251))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Rewrote the Experience content data for core's language join tables ([#246](https://github.com/ibexa/installer/pull/246))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the schema checks from the Experience content data ([#250](https://github.com/ibexa/installer/pull/250))
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Added the ibexa-cohesivo-commerce-sdk install type ([#254](https://github.com/ibexa/installer/pull/254))
- [IBX-13183](https://issues.support.ibexa.co/issue/IBX-13183): Renamed the landing page to Cohesivo
- [IBX-8090](https://issues.support.ibexa.co/issue/IBX-8090): Added ibexa:install:provision to run an edition's provisioners on an existing database ([#256](https://github.com/ibexa/installer/pull/256))
- [IBX-13509](https://issues.support.ibexa.co/issue/IBX-13509): Replaced Ibexa DXP with Cohesivo in the ibexa:upgrade messages ([#258](https://github.com/ibexa/installer/pull/258))

## [ibexa/jms-translation-bundle](https://github.com/ibexa/jms-translation-bundle) changes between [2.6.2](https://github.com/ibexa/jms-translation-bundle/releases/tag/2.6.2) and [3.0.0](https://github.com/ibexa/jms-translation-bundle/releases/tag/3.0.0)


### Improvements

- [IBX-12594](https://issues.support.ibexa.co/issue/IBX-12594): Add Symfony 8 support and drop older Symfony versions ([#10](https://github.com/ibexa/jms-translation-bundle/pull/10))

## [ibexa/measurement](https://github.com/ibexa/measurement) changes between [v5.0.11](https://github.com/ibexa/measurement/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/measurement/releases/tag/v6.0.0)


### Improvements

- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated PARAM_STR_ARRAY/PARAM_INT_ARRAY with ArrayParameterType ([#137](https://github.com/ibexa/measurement/pull/137))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#131](https://github.com/ibexa/measurement/pull/131))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#138](https://github.com/ibexa/measurement/pull/138))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Forward JoinedTablesTracker to CriterionHandler constructor ([#139](https://github.com/ibexa/measurement/pull/139))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#141](https://github.com/ibexa/measurement/pull/141))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the unused Behat dev dependencies ([#147](https://github.com/ibexa/measurement/pull/147))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#140](https://github.com/ibexa/measurement/pull/140))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Switched product-catalog constraint call sites to named arguments ([#150](https://github.com/ibexa/measurement/pull/150))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#152](https://github.com/ibexa/measurement/pull/152))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate #153
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan to the PHPStan configuration ([#155](https://github.com/ibexa/measurement/pull/155))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Regenerated the deprecation baseline against current 6.0 dependencies ([#156](https://github.com/ibexa/measurement/pull/156))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Removed stale Symfony deprecation entries from the PHPUnit baseline ([#159](https://github.com/ibexa/measurement/pull/159))
- [IBX-12677](https://issues.support.ibexa.co/issue/IBX-12677): Removed the Personalization attribute converters ([#157](https://github.com/ibexa/measurement/pull/157))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#161](https://github.com/ibexa/measurement/pull/161))
- [IBX-12677](https://issues.support.ibexa.co/issue/IBX-12677): [Tests] Dropped the remaining ibexa/personalization references ([#160](https://github.com/ibexa/measurement/pull/160))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#168](https://github.com/ibexa/measurement/pull/168))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Turned the PostgreSQL SERIAL columns into identity columns on 6.0 ([#135](https://github.com/ibexa/measurement/pull/135))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#172](https://github.com/ibexa/measurement/pull/172))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12267](https://issues.support.ibexa.co/issue/IBX-12267): Switched the Elasticsearch integration tests to Elasticsearch 9 ([#158](https://github.com/ibexa/measurement/pull/158))
- [IBX-12271](https://issues.support.ibexa.co/issue/IBX-12271): Switched Solr integration tests to the Solr 10 image ([#175](https://github.com/ibexa/measurement/pull/175))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#178](https://github.com/ibexa/measurement/pull/178))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#174](https://github.com/ibexa/measurement/pull/174))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#136](https://github.com/ibexa/measurement/pull/136))
- [IBX-13440](https://issues.support.ibexa.co/issue/IBX-13440): Increased priority for ProductAttributeConversionSubscriber ([#190](https://github.com/ibexa/measurement/pull/190))

## [ibexa/messenger](https://github.com/ibexa/messenger) changes between [v5.0.11](https://github.com/ibexa/messenger/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/messenger/releases/tag/v6.0.0)


### Improvements

- [IBX-11974](https://issues.support.ibexa.co/issue/IBX-11974): Removed deprecated logic in SudoMiddleware ([#18](https://github.com/ibexa/messenger/pull/18))
- [IBX-11974](https://issues.support.ibexa.co/issue/IBX-11974): Removed deprecated DeduplicateStamp from Bundle namespace ([#21](https://github.com/ibexa/messenger/pull/21))
- [IBX-11974](https://issues.support.ibexa.co/issue/IBX-11974): Replaced backported message deduplication with Symfony native implementation and lock release listener ([#24](https://github.com/ibexa/messenger/pull/24))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Fixed PostgreSQL server version parameter in CI ([#32](https://github.com/ibexa/messenger/pull/32))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Add PHP Behat suite configuration ([#29](https://github.com/ibexa/messenger/pull/29))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Imported the PHP Behat configuration and removed the YAML suites ([#35](https://github.com/ibexa/messenger/pull/35))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Finished the PHPUnit 12 migration of the integration configuration ([#40](https://github.com/ibexa/messenger/pull/40))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Downgraded PHPUnit to 11.5 to match ibexa/test-core ([#41](https://github.com/ibexa/messenger/pull/41))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#42](https://github.com/ibexa/messenger/pull/42))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed the service definition of a subscriber class that no longer exists ([#43](https://github.com/ibexa/messenger/pull/43))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Removed stale Symfony deprecation entries from the PHPUnit baseline ([#44](https://github.com/ibexa/messenger/pull/44))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#45](https://github.com/ibexa/messenger/pull/45))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#46](https://github.com/ibexa/messenger/pull/46))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the Doctrine type comments and turned the SERIAL columns into identity columns on 6.0 ([#23](https://github.com/ibexa/messenger/pull/23))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped removing the type comments when there are none ([#48](https://github.com/ibexa/messenger/pull/48))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#50](https://github.com/ibexa/messenger/pull/50))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#53](https://github.com/ibexa/messenger/pull/53))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#60](https://github.com/ibexa/messenger/pull/60))
- [IBX-12911](https://issues.support.ibexa.co/issue/IBX-12911): Restored the previous SiteAccess after handling a stamped message ([#61](https://github.com/ibexa/messenger/pull/61))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added Doctrine Migrations baseline for ibexa/messenger ([#51](https://github.com/ibexa/messenger/pull/51))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Aligned the frontend lint scripts and CI triggers ([#54](https://github.com/ibexa/messenger/pull/54))

## [ibexa/migrations](https://github.com/ibexa/migrations) changes between [v5.0.11](https://github.com/ibexa/migrations/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/migrations/releases/tag/v6.0.0)


### Improvements

- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replaced deprecated platform getName() and getSchemaManager() usages ([#441](https://github.com/ibexa/migrations/pull/441))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Bypassed schema-assets filter for migration metadata table checks ([#443](https://github.com/ibexa/migrations/pull/443))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Fixed MetadataStorageTest table existence check hidden by schema-assets filter ([#450](https://github.com/ibexa/migrations/pull/450))
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Added unified deptrac layers configuration ([#448](https://github.com/ibexa/migrations/pull/448))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#447](https://github.com/ibexa/migrations/pull/447))
- [IBX-12358](https://issues.support.ibexa.co/issue/IBX-12358): Fixed Deptrac violation and stale GenerateCommandTest snapshots ([#453](https://github.com/ibexa/migrations/pull/453))
- [IBX-12424](https://issues.support.ibexa.co/issue/IBX-12424): Added references_directory config, independent of migration_directory ([#455](https://github.com/ibexa/migrations/pull/455))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Convert Behat annotations to attributes and add PHP suite configuration ([#452](https://github.com/ibexa/migrations/pull/452))
- [IBX-12470](https://issues.support.ibexa.co/issue/IBX-12470): Added support for multiple migration directories ([#457](https://github.com/ibexa/migrations/pull/457))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#462](https://github.com/ibexa/migrations/pull/462))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#464](https://github.com/ibexa/migrations/pull/464))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Replaced deprecated DBAL quoteIdentifier() calls with quoteSingleIdentifier() ([#466](https://github.com/ibexa/migrations/pull/466))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped friendsofsymfony/jsrouting-bundle to ^3.6 for PHP service configuration ([#470](https://github.com/ibexa/migrations/pull/470))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Required behat/behat ^4.0 and friends-of-behat/mink-extension ^3.0 ([#473](https://github.com/ibexa/migrations/pull/473))
- [IBX-12168](https://issues.support.ibexa.co/issue/IBX-12168): Baselined Deptrac violation in RoleCreateWithActionsIntegrationTest
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 and DoctrineBundle 3 ([#475](https://github.com/ibexa/migrations/pull/475))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Used explicit tag keys instead of default index methods in tagged locators ([#476](https://github.com/ibexa/migrations/pull/476))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#480](https://github.com/ibexa/migrations/pull/480))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Fixed imports after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped deprecations due before 6.0 ([#488](https://github.com/ibexa/migrations/pull/488))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#494](https://github.com/ibexa/migrations/pull/494))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Built the migration metadata table without the DBAL API that 4.5 deprecated ([#495](https://github.com/ibexa/migrations/pull/495))
- [IBX-12865](https://issues.support.ibexa.co/issue/IBX-12865): Added conditional "if" migration step ([#485](https://github.com/ibexa/migrations/pull/485))
- [IBX-12865](https://issues.support.ibexa.co/issue/IBX-12865): Applied the 5.0 code style to the merged "if" step tests
- [IBX-12865](https://issues.support.ibexa.co/issue/IBX-12865): Adapted the merged "if" step tests to 6.0
- [IBX-13070](https://issues.support.ibexa.co/issue/IBX-13070): Dropped SchemaAssetsFilterBypass usage from migrations metadata gateway ([#496](https://github.com/ibexa/migrations/pull/496))
- [IBX-12826](https://issues.support.ibexa.co/issue/IBX-12826): Moved tagged locator keys from YAML tag attributes to #[AsTaggedItem] ([#501](https://github.com/ibexa/migrations/pull/501))
- [IBX-13210](https://issues.support.ibexa.co/issue/IBX-13210): Marked IfStepNormalizer support as cacheable ([#502](https://github.com/ibexa/migrations/pull/502))
- [IBX-13469](https://issues.support.ibexa.co/issue/IBX-13469): Updated role snapshots of GenerateCommandTest for the sorted role loading ([#504](https://github.com/ibexa/migrations/pull/504))
- [IBX-8090](https://issues.support.ibexa.co/issue/IBX-8090): Added section_exists, content_type_exists and location_exists expression functions ([#506](https://github.com/ibexa/migrations/pull/506))
- [IBX-8090](https://issues.support.ibexa.co/issue/IBX-8090): Added location_path and location_content_id expression functions ([#510](https://github.com/ibexa/migrations/pull/510))

## [ibexa/notifications](https://github.com/ibexa/notifications) changes between [v5.0.11](https://github.com/ibexa/notifications/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/notifications/releases/tag/v6.0.0)


### Improvements

- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#33](https://github.com/ibexa/notifications/pull/33))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#34](https://github.com/ibexa/notifications/pull/34))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#37](https://github.com/ibexa/notifications/pull/37))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#38](https://github.com/ibexa/notifications/pull/38))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#40](https://github.com/ibexa/notifications/pull/40))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#29](https://github.com/ibexa/notifications/pull/29))

## [ibexa/oauth2-client](https://github.com/ibexa/oauth2-client) changes between [v5.0.11](https://github.com/ibexa/oauth2-client/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/oauth2-client/releases/tag/v6.0.0)


### Improvements

- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#50](https://github.com/ibexa/oauth2-client/pull/50))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#51](https://github.com/ibexa/oauth2-client/pull/51))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#53](https://github.com/ibexa/oauth2-client/pull/53))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Regenerated the deprecation baseline after the Symfony ([#54](https://github.com/ibexa/oauth2-client/pull/54))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#55](https://github.com/ibexa/oauth2-client/pull/55))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#56](https://github.com/ibexa/oauth2-client/pull/56))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Required ibexa/doctrine-migrations in require-dev
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#59](https://github.com/ibexa/oauth2-client/pull/59))

## [ibexa/page-builder](https://github.com/ibexa/page-builder) changes between [v5.0.11](https://github.com/ibexa/page-builder/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/page-builder/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#512](https://github.com/ibexa/page-builder/pull/512))
- [IBX-12064](https://issues.support.ibexa.co/issue/IBX-12064): Changed rgba to color.change ([#548](https://github.com/ibexa/page-builder/pull/548))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#539](https://github.com/ibexa/page-builder/pull/539))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#558](https://github.com/ibexa/page-builder/pull/558))
- [IBX-12063](https://issues.support.ibexa.co/issue/IBX-12063): Fixed Behat after DS tag change ([#572](https://github.com/ibexa/page-builder/pull/572))
- [IBX-12246](https://issues.support.ibexa.co/issue/IBX-12246): Migrated Page Builder action bar buttons to DS buttons ([#573](https://github.com/ibexa/page-builder/pull/573))
- [IBX-12056](https://issues.support.ibexa.co/issue/IBX-12056): Switched Page Builder menu bar to the design system dark mode ([#570](https://github.com/ibexa/page-builder/pull/570))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#556](https://github.com/ibexa/page-builder/pull/556))
- [IBX-12209](https://issues.support.ibexa.co/issue/IBX-12209): Remove purple shadow from Page Builder action bar ([#574](https://github.com/ibexa/page-builder/pull/574))
- [IBX-12317](https://issues.support.ibexa.co/issue/IBX-12317): Updated Page Builder header and action bar ([#582](https://github.com/ibexa/page-builder/pull/582))
- [IBX-12063](https://issues.support.ibexa.co/issue/IBX-12063): Adjusted Behat to audience picker changes ([#580](https://github.com/ibexa/page-builder/pull/580))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#581](https://github.com/ibexa/page-builder/pull/581))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#590](https://github.com/ibexa/page-builder/pull/590))
- [IBX-12407](https://issues.support.ibexa.co/issue/IBX-12407): Adjust timeline date and time display to design ([#598](https://github.com/ibexa/page-builder/pull/598))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#613](https://github.com/ibexa/page-builder/pull/613))
- [IBX-12377](https://issues.support.ibexa.co/issue/IBX-12377): Changed Page Builder copy-link tooltip to "Copy link" ([#597](https://github.com/ibexa/page-builder/pull/597))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#571](https://github.com/ibexa/page-builder/pull/571))
- [IBX-12188](https://issues.support.ibexa.co/issue/IBX-12188): Replaced Page Builder notifications with the design-system Alert ([#588](https://github.com/ibexa/page-builder/pull/588))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#616](https://github.com/ibexa/page-builder/pull/616))
- [IBX-11829](https://issues.support.ibexa.co/issue/IBX-11829): Updated audience picker button name ([#604](https://github.com/ibexa/page-builder/pull/604))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#622](https://github.com/ibexa/page-builder/pull/622))
- [IBX-11985](https://issues.support.ibexa.co/issue/IBX-11985): Provided headless mode ([#550](https://github.com/ibexa/page-builder/pull/550))
- [IBX-12605](https://issues.support.ibexa.co/issue/IBX-12605): Normalized storage-generated ids in the page field value snapshot ([#627](https://github.com/ibexa/page-builder/pull/627))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#626](https://github.com/ibexa/page-builder/pull/626))
- [IBX-12664](https://issues.support.ibexa.co/issue/IBX-12664): Replaced page_builder.headless settings with the admin-ui headless configuration ([#630](https://github.com/ibexa/page-builder/pull/630))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#631](https://github.com/ibexa/page-builder/pull/631))
- [IBX-12391](https://issues.support.ibexa.co/issue/IBX-12391) [Behat]: Save and close visibility panel after selecting a segment ([#632](https://github.com/ibexa/page-builder/pull/632))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Declared the class of the factory-built timeline serializer service ([#634](https://github.com/ibexa/page-builder/pull/634))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#640](https://github.com/ibexa/page-builder/pull/640))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped lexik/jwt-authentication-bundle to ^3.2 for PHP service configuration ([#639](https://github.com/ibexa/page-builder/pull/639))
- [IBX-12731](https://issues.support.ibexa.co/issue/IBX-12731): Sent the CustomEvent detail to the headless preview as eventDetail ([#642](https://github.com/ibexa/page-builder/pull/642))
- [IBX-12730](https://issues.support.ibexa.co/issue/IBX-12730): Sent the full field data snapshot to the headless preview on timeline changes ([#641](https://github.com/ibexa/page-builder/pull/641))
- [IBX-12765](https://issues.support.ibexa.co/issue/IBX-12765): Narrowed the headless drop response nextBlockId to string | null ([#645](https://github.com/ibexa/page-builder/pull/645))
- [IBX-12677](https://issues.support.ibexa.co/issue/IBX-12677): Dropped ibexa/personalization from require-dev ([#644](https://github.com/ibexa/page-builder/pull/644))
- [IBX-12781](https://issues.support.ibexa.co/issue/IBX-12781): Used frontend-kit contracts and types in the headless Page Builder ([#651](https://github.com/ibexa/page-builder/pull/651))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#654](https://github.com/ibexa/page-builder/pull/654))
- [IBX-12641](https://issues.support.ibexa.co/issue/IBX-12641): Updated targeting block selectors after rename ([#643](https://github.com/ibexa/page-builder/pull/643))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Ran the frontend job on package.json changes ([#583](https://github.com/ibexa/page-builder/pull/583))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#658](https://github.com/ibexa/page-builder/pull/658))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12836](https://issues.support.ibexa.co/issue/IBX-12836): Prevented Page Builder validation notifications from stacking on repeated Publish clicks ([#661](https://github.com/ibexa/page-builder/pull/661))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#668](https://github.com/ibexa/page-builder/pull/668))
- [IBX-12707](https://issues.support.ibexa.co/issue/IBX-12707): Updated the layout switcher design ([#649](https://github.com/ibexa/page-builder/pull/649))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Injected ibexa.rest.templated_router instead of the deprecated DefaultRouter alias ([#669](https://github.com/ibexa/page-builder/pull/669))
- [IBX-12809](https://issues.support.ibexa.co/issue/IBX-12809): Disabled the headless Page Builder for admin siteaccesses ([#655](https://github.com/ibexa/page-builder/pull/655))
- [IBX-12837](https://issues.support.ibexa.co/issue/IBX-12837): Built the headless preview URL from previewUrl with ibx-prefixed location, language and version params ([#652](https://github.com/ibexa/page-builder/pull/652))
- [IBX-12652](https://issues.support.ibexa.co/issue/IBX-12652): Added a placeholder screen for the not configured headless Page Builder ([#629](https://github.com/ibexa/page-builder/pull/629))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#664](https://github.com/ibexa/page-builder/pull/664))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#673](https://github.com/ibexa/page-builder/pull/673))
- [IBX-13001](https://issues.support.ibexa.co/issue/IBX-13001): Declared the dependency on ibexa/api-platform ([#682](https://github.com/ibexa/page-builder/pull/682))
- [IBX-12710](https://issues.support.ibexa.co/issue/IBX-12710): Aligned the Site Factory page title assertion with the new menu naming ([#688](https://github.com/ibexa/page-builder/pull/688))
- [IBX-13072](https://issues.support.ibexa.co/issue/IBX-13072): Added block tooltips to the Page Builder toolbox ([#676](https://github.com/ibexa/page-builder/pull/676))
- [IBX-11843](https://issues.support.ibexa.co/issue/IBX-11843): Removed the red error background from block form rich text ([#672](https://github.com/ibexa/page-builder/pull/672))
- [IBX-12475](https://issues.support.ibexa.co/issue/IBX-12475): Matched the DS dropdown in the Content List block content-type locator ([#656](https://github.com/ibexa/page-builder/pull/656))
- [IBX-13001](https://issues.support.ibexa.co/issue/IBX-13001): Realigned the page field value resource and its client to the v3 profile ([#687](https://github.com/ibexa/page-builder/pull/687))
- [IBX-12993](https://issues.support.ibexa.co/issue/IBX-12993): Dropped the tab content frame reset the shared panel no longer needs ([#675](https://github.com/ibexa/page-builder/pull/675))
- [IBX-13094](https://issues.support.ibexa.co/issue/IBX-13094): Showed the page name next to the Page Builder title ([#677](https://github.com/ibexa/page-builder/pull/677))
- [IBX-13258](https://issues.support.ibexa.co/issue/IBX-13258): Guarded the v3 endpoints with a committed endpoint list ([#695](https://github.com/ibexa/page-builder/pull/695))
- [IBX-13090](https://issues.support.ibexa.co/issue/IBX-13090): Added the category rail and thumbnails to the Page Builder toolbox ([#679](https://github.com/ibexa/page-builder/pull/679))
- [IBX-13275](https://issues.support.ibexa.co/issue/IBX-13275): Fixed landing page actions in content on the fly ([#696](https://github.com/ibexa/page-builder/pull/696))
- [IBX-13275](https://issues.support.ibexa.co/issue/IBX-13275): Changed content on the fly buttons to the design system
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Aligned the frontend lint scripts and CI triggers ([#667](https://github.com/ibexa/page-builder/pull/667))
- [IBX-13103](https://issues.support.ibexa.co/issue/IBX-13103): Refactored get_page_builder_structure MCP tool to class-typed output ([#678](https://github.com/ibexa/page-builder/pull/678))
- [IBX-13104](https://issues.support.ibexa.co/issue/IBX-13104): Adapted get_page_builder_structure MCP tool test to always validated tool calls ([#683](https://github.com/ibexa/page-builder/pull/683))
- [IBX-13103](https://issues.support.ibexa.co/issue/IBX-13103): Aligned the expected richtext block category with the 6.0 block categories
- [IBX-12874](https://issues.support.ibexa.co/issue/IBX-12874): Added tooltip to truncated block config panel title ([#674](https://github.com/ibexa/page-builder/pull/674))
- [IBX-13096](https://issues.support.ibexa.co/issue/IBX-13096): Updated the canvas drop zone and block toolbar colours ([#697](https://github.com/ibexa/page-builder/pull/697))
- [IBX-13183](https://issues.support.ibexa.co/issue/IBX-13183): Adapted the Behat tests to the Cohesivo landing page name
- [IBX-13307](https://issues.support.ibexa.co/issue/IBX-13307): Removed the duplicated built-in block thumbnails ([#702](https://github.com/ibexa/page-builder/pull/702))
- [IBX-13338](https://issues.support.ibexa.co/issue/IBX-13338): Fixed drop zone placeholder vertical alignment ([#710](https://github.com/ibexa/page-builder/pull/710))
- [IBX-13476](https://issues.support.ibexa.co/issue/IBX-13476): Switched the v3 tests to ibexa/test-api-platform ([#713](https://github.com/ibexa/page-builder/pull/713))
- [IBX-13182](https://issues.support.ibexa.co/issue/IBX-13182): Switched the browser tests to the Cohesivo workflow ([#711](https://github.com/ibexa/page-builder/pull/711))
- [IBX-13079](https://issues.support.ibexa.co/issue/IBX-13079): Adapted the v3 integration tests to api-platform/core 5.0 ([#715](https://github.com/ibexa/page-builder/pull/715))

## [ibexa/permissions](https://github.com/ibexa/permissions) changes between [v5.0.11](https://github.com/ibexa/permissions/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/permissions/releases/tag/v6.0.0)


### Improvements

- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted the Behat suites to PHP configuration ([#47](https://github.com/ibexa/permissions/pull/47))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): [Tests] Bumped PHPUnit to 11.5 to match ibexa/test-core
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#52](https://github.com/ibexa/permissions/pull/52))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#53](https://github.com/ibexa/permissions/pull/53))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#56](https://github.com/ibexa/permissions/pull/56))

## [ibexa/post-install](https://github.com/ibexa/post-install) changes between [v5.0.11](https://github.com/ibexa/post-install/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/post-install/releases/tag/v6.0.0)


### Improvements

- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan to the PHPStan configuration ([#111](https://github.com/ibexa/post-install/pull/111))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Replaced minimum-stability with ibexa/core dev requirement ([#112](https://github.com/ibexa/post-install/pull/112))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#113](https://github.com/ibexa/post-install/pull/113))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#114](https://github.com/ibexa/post-install/pull/114))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Required ibexa/doctrine-migrations for CI install parity
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped the deprecated ibexa:setup command in favour of ibexa:cloud:setup ([#116](https://github.com/ibexa/post-install/pull/116))
- [IBX-13183](https://issues.support.ibexa.co/issue/IBX-13183): Added the Cohesivo editions to IbexaProductVersion

## [ibexa/product-catalog](https://github.com/ibexa/product-catalog) changes between [v5.0.11](https://github.com/ibexa/product-catalog/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/product-catalog/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#1501](https://github.com/ibexa/product-catalog/pull/1501))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated PARAM_INT_ARRAY and SUM/COUNT expression helpers ([#1549](https://github.com/ibexa/product-catalog/pull/1549))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#1532](https://github.com/ibexa/product-catalog/pull/1532))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#1552](https://github.com/ibexa/product-catalog/pull/1552))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Forwarded JoinedTablesTracker to CriterionHandler constructor ([#1556](https://github.com/ibexa/product-catalog/pull/1556))
- [IBX-11413](https://issues.support.ibexa.co/issue/IBX-11413): Use design-system dropdown component ([#1504](https://github.com/ibexa/product-catalog/pull/1504))
- [IBX-11685](https://issues.support.ibexa.co/issue/IBX-11685): Fix ids tags missing ([#1530](https://github.com/ibexa/product-catalog/pull/1530))
- [IBX-11909](https://issues.support.ibexa.co/issue/IBX-11909): new main menu ([#1521](https://github.com/ibexa/product-catalog/pull/1521))
- [IBX-12232](https://issues.support.ibexa.co/issue/IBX-12232): Fixed missing icon and label on product table header actions ([#1567](https://github.com/ibexa/product-catalog/pull/1567))
- [IBX-12251](https://issues.support.ibexa.co/issue/IBX-12251): Aligned low-emphasis table actions on `tertiary-alt` button type ([#1565](https://github.com/ibexa/product-catalog/pull/1565))
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Added unified deptrac layers configuration ([#1564](https://github.com/ibexa/product-catalog/pull/1564))
- [IBX-12285](https://issues.support.ibexa.co/issue/IBX-12285): Aligned the Add button with the design ([#1576](https://github.com/ibexa/product-catalog/pull/1576))
- [IBX-12346](https://issues.support.ibexa.co/issue/IBX-12346): Aligned Prices tab create button with currency dropdown ([#1582](https://github.com/ibexa/product-catalog/pull/1582))
- [IBX-12344](https://issues.support.ibexa.co/issue/IBX-12344): Fixed alignment of the unit sign next to number inputs ([#1579](https://github.com/ibexa/product-catalog/pull/1579))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#1563](https://github.com/ibexa/product-catalog/pull/1563))
- [IBX-12420](https://issues.support.ibexa.co/issue/IBX-12420): Wrapped the products selector roots in DesignSystemProvider ([#1584](https://github.com/ibexa/product-catalog/pull/1584))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Convert Behat annotations to attributes and add PHP suite configuration ([#1578](https://github.com/ibexa/product-catalog/pull/1578))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#1587](https://github.com/ibexa/product-catalog/pull/1587))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#1562](https://github.com/ibexa/product-catalog/pull/1562))
- [IBX-12492](https://issues.support.ibexa.co/issue/IBX-12492): Open side-by-side button is not disabled when no target language is available ([#1589](https://github.com/ibexa/product-catalog/pull/1589))
- [IBX-12188](https://issues.support.ibexa.co/issue/IBX-12188): Updated alert selector to the design-system Alert markup ([#1577](https://github.com/ibexa/product-catalog/pull/1577))
- [IBX-10639](https://issues.support.ibexa.co/issue/IBX-10639): Aligned the catalog filters panel icons with their labels ([#1585](https://github.com/ibexa/product-catalog/pull/1585))
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): [GHA][Backend CI] Dropped SQLite-backed integration tests from CI
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#1588](https://github.com/ibexa/product-catalog/pull/1588))
- [IBX-12603](https://issues.support.ibexa.co/issue/IBX-12603): [GHA][Backend CI] Restored SQLite integration tests ([#1597](https://github.com/ibexa/product-catalog/pull/1597))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#1599](https://github.com/ibexa/product-catalog/pull/1599))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#1602](https://github.com/ibexa/product-catalog/pull/1602))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Registered the GraphQL product content resolving strategy only when fieldtype-matrix is installed ([#1603](https://github.com/ibexa/product-catalog/pull/1603))
- [IBX-11564](https://issues.support.ibexa.co/issue/IBX-11564): Merged branch '5.0' into 6.0 ([#1606](https://github.com/ibexa/product-catalog/pull/1606))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Enabled raw field value access for the Doctrine Criteria in RegionService ([#1605](https://github.com/ibexa/product-catalog/pull/1605))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#1611](https://github.com/ibexa/product-catalog/pull/1611))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped friendsofsymfony/http-cache to ^3.1.2 for Symfony 8 support ([#1609](https://github.com/ibexa/product-catalog/pull/1609))
- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): [GHA][Backend CI] Passed php-version to composer-install in deptrac
- [IBX-12675](https://issues.support.ibexa.co/issue/IBX-12675): Removed the ibexa/personalization integration layer ([#1610](https://github.com/ibexa/product-catalog/pull/1610))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#1617](https://github.com/ibexa/product-catalog/pull/1617))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Compared parsed YAML in migration normalizer tests ([#1632](https://github.com/ibexa/product-catalog/pull/1632))
- [IBX-12776](https://issues.support.ibexa.co/issue/IBX-12776): Allowed product catalog engines to explain their failures in the back office ([#1622](https://github.com/ibexa/product-catalog/pull/1622))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#1634](https://github.com/ibexa/product-catalog/pull/1634))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the Doctrine type comments and turned the SERIAL columns into identity columns on 6.0 ([#1545](https://github.com/ibexa/product-catalog/pull/1545))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped removing the type comments when there are none ([#1641](https://github.com/ibexa/product-catalog/pull/1641))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#1643](https://github.com/ibexa/product-catalog/pull/1643))
- [IBX-12683](https://issues.support.ibexa.co/issue/IBX-12683): Fixed catalog's form product type filter ([#1629](https://github.com/ibexa/product-catalog/pull/1629))
- [IBX-12267](https://issues.support.ibexa.co/issue/IBX-12267): Switched the Elasticsearch integration tests to Elasticsearch 9 ([#1612](https://github.com/ibexa/product-catalog/pull/1612))
- [IBX-12776](https://issues.support.ibexa.co/issue/IBX-12776): Translated the reasons of engine failures only when they are shown ([#1638](https://github.com/ibexa/product-catalog/pull/1638))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Made UpdatedAtTest data provider static
- [IBX-12475](https://issues.support.ibexa.co/issue/IBX-12475): Kept the dropdown search at full width in catalog edit forms ([#1652](https://github.com/ibexa/product-catalog/pull/1652))
- [IBX-12271](https://issues.support.ibexa.co/issue/IBX-12271): Switched Solr integration tests to the Solr 10 image ([#1658](https://github.com/ibexa/product-catalog/pull/1658))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped 4.x deprecations ([#1657](https://github.com/ibexa/product-catalog/pull/1657))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#1659](https://github.com/ibexa/product-catalog/pull/1659))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#1656](https://github.com/ibexa/product-catalog/pull/1656))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#1663](https://github.com/ibexa/product-catalog/pull/1663))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Passed the product categories taxonomy to TaxonomyEntryId criteria ([#1661](https://github.com/ibexa/product-catalog/pull/1661))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped remaining deprecations due before 6.0 ([#1668](https://github.com/ibexa/product-catalog/pull/1668))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Rendered field group names from identifiers in product forms ([#1669](https://github.com/ibexa/product-catalog/pull/1669))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Created the long descriptions as VARCHAR(10000) on SQLite ([#1680](https://github.com/ibexa/product-catalog/pull/1680))
- [IBX-12710](https://issues.support.ibexa.co/issue/IBX-12710): Simplified main menu naming ([#1654](https://github.com/ibexa/product-catalog/pull/1654))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Fixed Behat step definitions for behat/behat 4.0 ([#1679](https://github.com/ibexa/product-catalog/pull/1679))
- [IBX-13009](https://issues.support.ibexa.co/issue/IBX-13009): Fixed IsProductBased Legacy criterion when product variants exist ([#1665](https://github.com/ibexa/product-catalog/pull/1665))
- [IBX-13082](https://issues.support.ibexa.co/issue/IBX-13082): Reset region, VAT category and currency caches on config scope restore ([#1683](https://github.com/ibexa/product-catalog/pull/1683))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#1547](https://github.com/ibexa/product-catalog/pull/1547))
- [IBX-13072](https://issues.support.ibexa.co/issue/IBX-13072): Added marketing names and tooltips to catalog blocks ([#1684](https://github.com/ibexa/product-catalog/pull/1684))
- [IBX-13147](https://issues.support.ibexa.co/issue/IBX-13147): Aligned Pagerfanta adapters with Pagerfanta 4 types ([#1686](https://github.com/ibexa/product-catalog/pull/1686))
- [IBX-12993](https://issues.support.ibexa.co/issue/IBX-12993): Kept the frame on the lowest stock widget and removed the product details group underline ([#1681](https://github.com/ibexa/product-catalog/pull/1681))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Tagged provisioners for the Cohesivo edition ([#1688](https://github.com/ibexa/product-catalog/pull/1688))
- [IBX-12734](https://issues.support.ibexa.co/issue/IBX-12734): Used the design system small dropdown ([#1682](https://github.com/ibexa/product-catalog/pull/1682))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Added foreign keys from the catalog and customer group translations to the language table ([#1687](https://github.com/ibexa/product-catalog/pull/1687))
- [IBX-13090](https://issues.support.ibexa.co/issue/IBX-13090): Registered the products block category ([#1685](https://github.com/ibexa/product-catalog/pull/1685))
- [IBX-12429](https://issues.support.ibexa.co/issue/IBX-12429): Redesigned the product details tab ([#1671](https://github.com/ibexa/product-catalog/pull/1671))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the CatalogId sort clause and applied catalog query sort clauses in CatalogService::findCatalogs() ([#1700](https://github.com/ibexa/product-catalog/pull/1700))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the optional ibexa/mcp integration for product catalog MCP tools ([#1701](https://github.com/ibexa/product-catalog/pull/1701))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added ProductLoader for the product catalog MCP tools ([#1703](https://github.com/ibexa/product-catalog/pull/1703))
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Tagged the provisioners for the Commerce SDK install type ([#1696](https://github.com/ibexa/product-catalog/pull/1696))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the get_product MCP tool returning a product with its attributes, base prices and availability ([#1704](https://github.com/ibexa/product-catalog/pull/1704))
- [IBX-13058](https://issues.support.ibexa.co/issue/IBX-13058): Showed the selected product category in the page header and breadcrumbs ([#1694](https://github.com/ibexa/product-catalog/pull/1694))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the set_product_price MCP tool setting a product's base price in one currency ([#1705](https://github.com/ibexa/product-catalog/pull/1705))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the set_product_availability MCP tool setting a product's availability and stock ([#1706](https://github.com/ibexa/product-catalog/pull/1706))
- [IBX-13311](https://issues.support.ibexa.co/issue/IBX-13311): Fixed variant filtering when one attribute filter is left empty ([#1697](https://github.com/ibexa/product-catalog/pull/1697))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Removed the product catalog migration references generated by the integration tests ([#1724](https://github.com/ibexa/product-catalog/pull/1724))
- [IBX-13332](https://issues.support.ibexa.co/issue/IBX-13332): Let the design system initialise the toggles of the added attributes ([#1699](https://github.com/ibexa/product-catalog/pull/1699))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added prioritized languages to CatalogServiceInterface::findCatalogs() ([#1710](https://github.com/ibexa/product-catalog/pull/1710))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the list_catalogs MCP tool listing product catalogs, paginated and ordered by ID ([#1707](https://github.com/ibexa/product-catalog/pull/1707))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the create_catalog MCP tool creating a draft product catalog of all products ([#1708](https://github.com/ibexa/product-catalog/pull/1708))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the publish_catalog MCP tool publishing a draft product catalog ([#1713](https://github.com/ibexa/product-catalog/pull/1713))
- [IBX-13362](https://issues.support.ibexa.co/issue/IBX-13362): Aligned the Assets tab content with the other product view tabs ([#1719](https://github.com/ibexa/product-catalog/pull/1719))
- [IBX-13360](https://issues.support.ibexa.co/issue/IBX-13360): Fixed filters panel overlapping the tabs in product catalog tabs ([#1720](https://github.com/ibexa/product-catalog/pull/1720))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added ProductServiceResolver returning the product service of the configured product catalog engine ([#1717](https://github.com/ibexa/product-catalog/pull/1717))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the update_product MCP tool changing a product's code and attribute values ([#1715](https://github.com/ibexa/product-catalog/pull/1715))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the list_product_categories MCP tool listing product categories, paginated and ordered by ID ([#1726](https://github.com/ibexa/product-catalog/pull/1726))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Added the list_products MCP tool listing products, paginated and sorted by code ([#1727](https://github.com/ibexa/product-catalog/pull/1727))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Removed the product catalog migration references re-added by the update_product MCP tool PR ([#1731](https://github.com/ibexa/product-catalog/pull/1731))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Marked the multilanguage product variant test as modifying the search index ([#1733](https://github.com/ibexa/product-catalog/pull/1733))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Marked the IsProductBased criterion tests as modifying the search index ([#1735](https://github.com/ibexa/product-catalog/pull/1735))
- [IBX-13404](https://issues.support.ibexa.co/issue/IBX-13404): Removed the list_products negative total count guard made redundant by the 6.0 product list contract
- [IBX-13337](https://issues.support.ibexa.co/issue/IBX-13337): Fixed variant attributes order in tables ([#1722](https://github.com/ibexa/product-catalog/pull/1722))
- [IBX-13182](https://issues.support.ibexa.co/issue/IBX-13182): Switched the browser tests to the Cohesivo workflow ([#1729](https://github.com/ibexa/product-catalog/pull/1729))
- [IBX-13504](https://issues.support.ibexa.co/issue/IBX-13504): [Behat] Waited for the category modal to close after confirming ([#1734](https://github.com/ibexa/product-catalog/pull/1734))

## [ibexa/product-catalog-date-time-attribute](https://github.com/ibexa/product-catalog-date-time-attribute) changes between [v5.0.11](https://github.com/ibexa/product-catalog-date-time-attribute/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/product-catalog-date-time-attribute/releases/tag/v6.0.0)


### Improvements

- [IBX-11922](https://issues.support.ibexa.co/issue/IBX-11922): Design System introduction fixes ([#48](https://github.com/ibexa/product-catalog-date-time-attribute/pull/48)) ([#50](https://github.com/ibexa/product-catalog-date-time-attribute/pull/50))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#56](https://github.com/ibexa/product-catalog-date-time-attribute/pull/56))
- [IBX-10731](https://issues.support.ibexa.co/issue/IBX-10731): [Behat] Fixed Design System selectors for Date and time attributes ([#58](https://github.com/ibexa/product-catalog-date-time-attribute/pull/58))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#59](https://github.com/ibexa/product-catalog-date-time-attribute/pull/59))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Imported the PHP Behat configuration and removed the YAML suites ([#64](https://github.com/ibexa/product-catalog-date-time-attribute/pull/64))
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): [GHA][Backend CI] Dropped SQLite-backed integration tests from CI
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): [GHA][Backend CI] Ran the Tests job against PostgreSQL
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Switched product-catalog constraint call site to named arguments ([#67](https://github.com/ibexa/product-catalog-date-time-attribute/pull/67))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#69](https://github.com/ibexa/product-catalog-date-time-attribute/pull/69))
- [IBX-12603](https://issues.support.ibexa.co/issue/IBX-12603): [GHA][Backend CI] Restored SQLite-backed test runs ([#70](https://github.com/ibexa/product-catalog-date-time-attribute/pull/70))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#71](https://github.com/ibexa/product-catalog-date-time-attribute/pull/71))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#74](https://github.com/ibexa/product-catalog-date-time-attribute/pull/74))
- [IBX-12677](https://issues.support.ibexa.co/issue/IBX-12677): [Tests] Removed the synthetic Personalization services from the integration test kernel ([#73](https://github.com/ibexa/product-catalog-date-time-attribute/pull/73))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#76](https://github.com/ibexa/product-catalog-date-time-attribute/pull/76))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the Doctrine type comments on 6.0 ([#54](https://github.com/ibexa/product-catalog-date-time-attribute/pull/54))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped removing the type comments when there are none ([#78](https://github.com/ibexa/product-catalog-date-time-attribute/pull/78))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#80](https://github.com/ibexa/product-catalog-date-time-attribute/pull/80))
- [IBX-12267](https://issues.support.ibexa.co/issue/IBX-12267): Switched the Elasticsearch integration tests to Elasticsearch 9 ([#72](https://github.com/ibexa/product-catalog-date-time-attribute/pull/72))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12271](https://issues.support.ibexa.co/issue/IBX-12271): Switched Solr integration tests to the Solr 10 image ([#82](https://github.com/ibexa/product-catalog-date-time-attribute/pull/82))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#83](https://github.com/ibexa/product-catalog-date-time-attribute/pull/83))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#81](https://github.com/ibexa/product-catalog-date-time-attribute/pull/81))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#90](https://github.com/ibexa/product-catalog-date-time-attribute/pull/90))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#55](https://github.com/ibexa/product-catalog-date-time-attribute/pull/55))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added Doctrine Migrations baseline for ibexa/product-catalog-date-time-attribute ([#91](https://github.com/ibexa/product-catalog-date-time-attribute/pull/91))

## [ibexa/product-catalog-symbol-attribute](https://github.com/ibexa/product-catalog-symbol-attribute) changes between [v5.0.11](https://github.com/ibexa/product-catalog-symbol-attribute/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/product-catalog-symbol-attribute/releases/tag/v6.0.0)


### Improvements

- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted the Behat suites to PHP configuration ([#28](https://github.com/ibexa/product-catalog-symbol-attribute/pull/28))
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): [GHA][Backend CI] Dropped SQLite-backed integration tests from CI
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): [GHA][Backend CI] Ran the Tests job against PostgreSQL
- [IBX-12603](https://issues.support.ibexa.co/issue/IBX-12603): [GHA][Backend CI] Restored SQLite-backed test runs ([#31](https://github.com/ibexa/product-catalog-symbol-attribute/pull/31))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Passed the validator constraints their named arguments
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): [Tests] Bumped PHPUnit to 11.5 to match ibexa/test-core
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#34](https://github.com/ibexa/product-catalog-symbol-attribute/pull/34))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#37](https://github.com/ibexa/product-catalog-symbol-attribute/pull/37))
- [IBX-12677](https://issues.support.ibexa.co/issue/IBX-12677): [Tests] Removed the synthetic Personalization services from the integration test kernel ([#36](https://github.com/ibexa/product-catalog-symbol-attribute/pull/36))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#38](https://github.com/ibexa/product-catalog-symbol-attribute/pull/38))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#42](https://github.com/ibexa/product-catalog-symbol-attribute/pull/42))
- [IBX-12267](https://issues.support.ibexa.co/issue/IBX-12267): Switched the Elasticsearch integration tests to Elasticsearch 9 ([#35](https://github.com/ibexa/product-catalog-symbol-attribute/pull/35))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12271](https://issues.support.ibexa.co/issue/IBX-12271): Switched Solr integration tests to the Solr 10 image ([#45](https://github.com/ibexa/product-catalog-symbol-attribute/pull/45))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Used core Pool instead of deprecated product-catalog one ([#44](https://github.com/ibexa/product-catalog-symbol-attribute/pull/44))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#46](https://github.com/ibexa/product-catalog-symbol-attribute/pull/46))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#53](https://github.com/ibexa/product-catalog-symbol-attribute/pull/53))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added Doctrine Migrations baseline for ibexa/product-catalog-symbol-attribute ([#54](https://github.com/ibexa/product-catalog-symbol-attribute/pull/54))

## [ibexa/rest](https://github.com/ibexa/rest) changes between [v5.0.11](https://github.com/ibexa/rest/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/rest/releases/tag/v6.0.0)


### Improvements

- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#237](https://github.com/ibexa/rest/pull/237))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Adapted templated router to DefaultRouter decorator ([#236](https://github.com/ibexa/rest/pull/236))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#238](https://github.com/ibexa/rest/pull/238))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#240](https://github.com/ibexa/rest/pull/240))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#241](https://github.com/ibexa/rest/pull/241))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Declared the class of the abstract REST input parser service definition ([#242](https://github.com/ibexa/rest/pull/242))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Regenerated the deprecation baseline after the Symfony deprecation fixes ([#243](https://github.com/ibexa/rest/pull/243))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#245](https://github.com/ibexa/rest/pull/245))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped templated-uri-bundle, lexik/jwt-authentication-bundle and api-platform/core to their PHP-configured releases ([#244](https://github.com/ibexa/rest/pull/244))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Configured Collection and AtLeastOneOf constraints with named arguments ([#247](https://github.com/ibexa/rest/pull/247))
- [IBX-12751](https://issues.support.ibexa.co/issue/IBX-12751): Registered the Swagger UI provider only when API Platform provides it ([#250](https://github.com/ibexa/rest/pull/250))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#251](https://github.com/ibexa/rest/pull/251))
- [IBX-12745](https://issues.support.ibexa.co/issue/IBX-12745): Fixed the unresolved schema reference of the is-bookmarked GET operation ([#249](https://github.com/ibexa/rest/pull/249))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#254](https://github.com/ibexa/rest/pull/254))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Replaced deprecated object state defaultLanguageCode with mainLanguageCode ([#259](https://github.com/ibexa/rest/pull/259))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Used RelationType instead of the deprecated Relation constants ([#260](https://github.com/ibexa/rest/pull/260))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Fixed PHPStan errors after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Updated PHPUnit baseline line numbers after php-cs-fixer changes
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Added expectations to mocks in tests touched by merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Moved RFC 6570 templated URI generator into REST ([#264](https://github.com/ibexa/rest/pull/264))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped ibexa/templated-uri-bundle dependency ([#268](https://github.com/ibexa/rest/pull/268))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Stopped setting the deprecated X-Location-Id header on cached REST responses ([#261](https://github.com/ibexa/rest/pull/261))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped deprecations due before 6.0 ([#267](https://github.com/ibexa/rest/pull/267))
- [IBX-12821](https://issues.support.ibexa.co/issue/IBX-12821): Narrowed ibexa/rest to the v2 surface ([#273](https://github.com/ibexa/rest/pull/273))
- [IBX-13117](https://issues.support.ibexa.co/issue/IBX-13117): Skipped image asset variations the current user cannot read ([#277](https://github.com/ibexa/rest/pull/277))
- [IBX-13118](https://issues.support.ibexa.co/issue/IBX-13118): Adjusted RelationTest to the image asset field of the default Article ([#278](https://github.com/ibexa/rest/pull/278))
- [IBX-13152](https://issues.support.ibexa.co/issue/IBX-13152): Removed the dead Cross Org PR workflow ([#281](https://github.com/ibexa/rest/pull/281))
- [IBX-12752](https://issues.support.ibexa.co/issue/IBX-12752): Fixed REST error responses being returned to clients expecting HTML ([#258](https://github.com/ibexa/rest/pull/258))
- [IBX-12752](https://issues.support.ibexa.co/issue/IBX-12752): [Tests] Added type to ErrorMessageTest constant
- [IBX-12752](https://issues.support.ibexa.co/issue/IBX-12752): [Tests] Adapted ResponseListenerTest to 6.0
- [IBX-12752](https://issues.support.ibexa.co/issue/IBX-12752): [Tests] Aligned REST error tests with the v2 scope on 6.0
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Updated the language list snapshots after the language bitmask removal ([#288](https://github.com/ibexa/rest/pull/288))
- [IBX-13186](https://issues.support.ibexa.co/issue/IBX-13186): Added the Commerce SDK edition badge ([#290](https://github.com/ibexa/rest/pull/290))
- [IBX-13186](https://issues.support.ibexa.co/issue/IBX-13186): Removed the Experience and Commerce edition badges ([#292](https://github.com/ibexa/rest/pull/292))
- [IBX-13509](https://issues.support.ibexa.co/issue/IBX-13509): Renamed the OpenAPI documentation to Cohesivo REST API ([#295](https://github.com/ibexa/rest/pull/295))
- [IBX-13079](https://issues.support.ibexa.co/issue/IBX-13079): Bumped api-platform/core to 5.0 and kept v2 controllers out of API Platform resources ([#296](https://github.com/ibexa/rest/pull/296))

## [ibexa/scheduler](https://github.com/ibexa/scheduler) changes between [v5.0.11](https://github.com/ibexa/scheduler/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/scheduler/releases/tag/v6.0.0)


### Improvements

- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated PARAM_STR_ARRAY/PARAM_INT_ARRAY with ArrayParameterType ([#172](https://github.com/ibexa/scheduler/pull/172))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#165](https://github.com/ibexa/scheduler/pull/165))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#173](https://github.com/ibexa/scheduler/pull/173))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#178](https://github.com/ibexa/scheduler/pull/178))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#181](https://github.com/ibexa/scheduler/pull/181))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#176](https://github.com/ibexa/scheduler/pull/176))
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): [GHA][Backend CI] Dropped SQLite-backed integration tests from CI
- [IBX-12530](https://issues.support.ibexa.co/issue/IBX-12530): Declared DATABASE_URL in the integration PHPUnit config
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#187](https://github.com/ibexa/scheduler/pull/187))
- [IBX-12603](https://issues.support.ibexa.co/issue/IBX-12603): [GHA][Backend CI] Restored SQLite integration tests ([#188](https://github.com/ibexa/scheduler/pull/188))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#189](https://github.com/ibexa/scheduler/pull/189))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Regenerated the deprecation baseline after the Symfony ([#192](https://github.com/ibexa/scheduler/pull/192))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Removed stale Symfony deprecation entries from the PHPUnit baseline ([#193](https://github.com/ibexa/scheduler/pull/193))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#194](https://github.com/ibexa/scheduler/pull/194))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#203](https://github.com/ibexa/scheduler/pull/203))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Turned the PostgreSQL SERIAL columns into identity columns on 6.0 ([#170](https://github.com/ibexa/scheduler/pull/170))
- [IBX-12693](https://issues.support.ibexa.co/issue/IBX-12693): Fixed scheduled entries count ([#198](https://github.com/ibexa/scheduler/pull/198))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Replaced the SERIAL conversion loop with plain SQL statements ([#207](https://github.com/ibexa/scheduler/pull/207))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Moved ScheduleHideForm to twig-components ([#208](https://github.com/ibexa/scheduler/pull/208))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#211](https://github.com/ibexa/scheduler/pull/211))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#209](https://github.com/ibexa/scheduler/pull/209))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#219](https://github.com/ibexa/scheduler/pull/219))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#171](https://github.com/ibexa/scheduler/pull/171))
- [IBX-13041](https://issues.support.ibexa.co/issue/IBX-13041): Dropped cron/cron dev-master pin ([#220](https://github.com/ibexa/scheduler/pull/220))
- [IBX-13257](https://issues.support.ibexa.co/issue/IBX-13257): Included entries due in the current second in the scheduled run ([#226](https://github.com/ibexa/scheduler/pull/226))
- [IBX-12875](https://issues.support.ibexa.co/issue/IBX-12875): Restored table head and spacing in scheduler modals ([#217](https://github.com/ibexa/scheduler/pull/217))
- [IBX-12856](https://issues.support.ibexa.co/issue/IBX-12856): Fixed scheduled events duplicated or skipped when loading more in the Calendar ([#222](https://github.com/ibexa/scheduler/pull/222))
- [IBX-12693](https://issues.support.ibexa.co/issue/IBX-12693): Fixed scheduled entries count ([#230](https://github.com/ibexa/scheduler/pull/230))
- [IBX-12856](https://issues.support.ibexa.co/issue/IBX-12856): Used typed constants in DateBasedActionEventSourcePaginationTest
- [IBX-12856](https://issues.support.ibexa.co/issue/IBX-12856): Used or() instead of orX() removed in DBAL 4
- [IBX-12430](https://issues.support.ibexa.co/issue/IBX-12430): Updated the calendar event colours to the new design ([#224](https://github.com/ibexa/scheduler/pull/224))
- [IBX-13417](https://issues.support.ibexa.co/issue/IBX-13417): Moved Scheduler REST routes under the REST v2 prefix ([#233](https://github.com/ibexa/scheduler/pull/233))

## [ibexa/search](https://github.com/ibexa/search) changes between [v5.0.11](https://github.com/ibexa/search/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/search/releases/tag/v6.0.0)


### Improvements

- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#71](https://github.com/ibexa/search/pull/71))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#72](https://github.com/ibexa/search/pull/72))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#74](https://github.com/ibexa/search/pull/74))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Made the suggestion config nodes optional as they carry defaults ([#75](https://github.com/ibexa/search/pull/75))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#76](https://github.com/ibexa/search/pull/76))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#77](https://github.com/ibexa/search/pull/77))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Added expectations to mocks in tests touched by merge-up
- [IBX-13147](https://issues.support.ibexa.co/issue/IBX-13147): Upgraded Pagerfanta to v4 ([#79](https://github.com/ibexa/search/pull/79))

## [ibexa/segmentation](https://github.com/ibexa/segmentation) changes between [v5.0.11](https://github.com/ibexa/segmentation/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/segmentation/releases/tag/v6.0.0)


### Improvements

- [IBX-11997](https://issues.support.ibexa.co/issue/IBX-11997): Extended segments metadata with missing components ([#181](https://github.com/ibexa/segmentation/pull/181))
- [IBX-11920](https://issues.support.ibexa.co/issue/IBX-11920): Enabled multi-audience selection in targeting block ([#177](https://github.com/ibexa/segmentation/pull/177))
- [IBX-11997](https://issues.support.ibexa.co/issue/IBX-11997): Added segment list metadata columns ([#184](https://github.com/ibexa/segmentation/pull/184))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#182](https://github.com/ibexa/segmentation/pull/182))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#194](https://github.com/ibexa/segmentation/pull/194))
- [IBX-11920](https://issues.support.ibexa.co/issue/IBX-11920): Renamed files to .ts/.tsx ([#180](https://github.com/ibexa/segmentation/pull/180))
- [IBX-12063](https://issues.support.ibexa.co/issue/IBX-12063): Extracted reusable content preview from segmentation widget ([#195](https://github.com/ibexa/segmentation/pull/195))
- [IBX-12246](https://issues.support.ibexa.co/issue/IBX-12246): Fixed segment switcher radios and visibility toggler in Page Builder ([#201](https://github.com/ibexa/segmentation/pull/201))
- [IBX-12112](https://issues.support.ibexa.co/issue/IBX-12112): Added segments query API to SegmentationService ([#193](https://github.com/ibexa/segmentation/pull/193))
- [IBX-12112](https://issues.support.ibexa.co/issue/IBX-12112): Added REST endpoint for listing segments grouped by segment groups ([#202](https://github.com/ibexa/segmentation/pull/202))
- [IBX-12229](https://issues.support.ibexa.co/issue/IBX-12229): Added unified deptrac layers configuration ([#200](https://github.com/ibexa/segmentation/pull/200))
- [IBX-12317](https://issues.support.ibexa.co/issue/IBX-12317): Aligned the visibility toolbar button with the slimmer action bar ([#205](https://github.com/ibexa/segmentation/pull/205))
- [IBX-12063](https://issues.support.ibexa.co/issue/IBX-12063): Added new audience picker UI with backend integration ([#198](https://github.com/ibexa/segmentation/pull/198))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Stated the length of every string column in the schema ([#213](https://github.com/ibexa/segmentation/pull/213))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#209](https://github.com/ibexa/segmentation/pull/209))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#221](https://github.com/ibexa/segmentation/pull/221))
- [IBX-12065](https://issues.support.ibexa.co/issue/IBX-12065): Added generic segment metadata storage exposed in the segment view API ([#214](https://github.com/ibexa/segmentation/pull/214))
- [IBX-12403](https://issues.support.ibexa.co/issue/IBX-12403): Added filtering segments by metadata values in the segment view API ([#218](https://github.com/ibexa/segmentation/pull/218))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#197](https://github.com/ibexa/segmentation/pull/197))
- [IBX-12491](https://issues.support.ibexa.co/issue/IBX-12491): Renamed default segment source from "ibexa" to "cohesivo" ([#222](https://github.com/ibexa/segmentation/pull/222))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#225](https://github.com/ibexa/segmentation/pull/225))
- [IBX-11829](https://issues.support.ibexa.co/issue/IBX-11829): Updated copy & extracted shared audience helpers ([#211](https://github.com/ibexa/segmentation/pull/211))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#236](https://github.com/ibexa/segmentation/pull/236))
- [IBX-12558](https://issues.support.ibexa.co/issue/IBX-12558): Exposed a source-specific management link for segments in the segment view REST endpoint ([#235](https://github.com/ibexa/segmentation/pull/235))
- [IBX-12615](https://issues.support.ibexa.co/issue/IBX-12615):  Exposed segment and segment group permissions in the segment view API ([#237](https://github.com/ibexa/segmentation/pull/237))
- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): [GHA] Passed php-version to the Deptrac composer-install
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#238](https://github.com/ibexa/segmentation/pull/238))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#242](https://github.com/ibexa/segmentation/pull/242))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed the service definition of a form type that no longer exists ([#244](https://github.com/ibexa/segmentation/pull/244))
- [IBX-12391](https://issues.support.ibexa.co/issue/IBX-12391): Reworked visibility panel saving behavior ([#223](https://github.com/ibexa/segmentation/pull/223))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Replaced deprecated DBAL quoteIdentifier() calls with quoteSingleIdentifier() ([#245](https://github.com/ibexa/segmentation/pull/245))
- [IBX-12661](https://issues.support.ibexa.co/issue/IBX-12661): Renamed the sources to source in the segment view REST API ([#240](https://github.com/ibexa/segmentation/pull/240))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#249](https://github.com/ibexa/segmentation/pull/249))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped lexik/jwt-authentication-bundle to ^3.2 and friendsofsymfony/http-cache-bundle to ^3.3 for PHP service configuration ([#248](https://github.com/ibexa/segmentation/pull/248))
- [IBX-12715](https://issues.support.ibexa.co/issue/IBX-12715): Removed the legacy Symfony Forms-based segment group admin views ([#250](https://github.com/ibexa/segmentation/pull/250))
- [IBX-12675](https://issues.support.ibexa.co/issue/IBX-12675): Removed the Personalization user segments subscriber ([#252](https://github.com/ibexa/segmentation/pull/252))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Applied php-cs-fixer 3.90 fixes ([#256](https://github.com/ibexa/segmentation/pull/256))
- [IBX-12366](https://issues.support.ibexa.co/issue/IBX-12366): Applied segment permissions ([#247](https://github.com/ibexa/segmentation/pull/247))
- [IBX-12668](https://issues.support.ibexa.co/issue/IBX-12668): Exposed segment metadata, link and last-updated-by label in the segment REST endpoints ([#246](https://github.com/ibexa/segmentation/pull/246))
- [IBX-12783](https://issues.support.ibexa.co/issue/IBX-12783): Stopped exposing the management link for Cohesivo segments in the segment REST endpoints ([#260](https://github.com/ibexa/segmentation/pull/260))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#258](https://github.com/ibexa/segmentation/pull/258))
- [IBX-12779](https://issues.support.ibexa.co/issue/IBX-12779): Required segment remove permission to delete a segment group with segments ([#261](https://github.com/ibexa/segmentation/pull/261))
- [IBX-12794](https://issues.support.ibexa.co/issue/IBX-12794): Added segment count to source filter ([#259](https://github.com/ibexa/segmentation/pull/259))
- [IBX-12641](https://issues.support.ibexa.co/issue/IBX-12641): Renamed segments to audiences across frontend ([#243](https://github.com/ibexa/segmentation/pull/243))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#267](https://github.com/ibexa/segmentation/pull/267))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added Doctrine Migrations for the segmentation schema ([#188](https://github.com/ibexa/segmentation/pull/188))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the Doctrine type comments and turned the SERIAL columns into identity columns ([#268](https://github.com/ibexa/segmentation/pull/268))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped removing the type comments when there are none ([#271](https://github.com/ibexa/segmentation/pull/271))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Removed duplicated imports after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Stopped unpacking Action data passed as "value" ([#275](https://github.com/ibexa/segmentation/pull/275))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Used REST's Rfc6570Generator in the test kernel ([#279](https://github.com/ibexa/segmentation/pull/279))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#277](https://github.com/ibexa/segmentation/pull/277))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped test kernel overrides of deprecated IbexaTestKernel methods ([#280](https://github.com/ibexa/segmentation/pull/280))
- [IBX-12759](https://issues.support.ibexa.co/issue/IBX-12759): Moved the Audiences menu entry from Admin to Personalization ([#278](https://github.com/ibexa/segmentation/pull/278))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the targeting block fixture onto content both install paths create
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#287](https://github.com/ibexa/segmentation/pull/287))
- [IBX-13002](https://issues.support.ibexa.co/issue/IBX-13002): Declared the dependency on ibexa/api-platform ([#290](https://github.com/ibexa/segmentation/pull/290))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#192](https://github.com/ibexa/segmentation/pull/192))
- [IBX-13072](https://issues.support.ibexa.co/issue/IBX-13072): Added Audience targeting name and tooltip ([#288](https://github.com/ibexa/segmentation/pull/288))
- [IBX-12826](https://issues.support.ibexa.co/issue/IBX-12826): Replaced default index methods in tagged locators with #[AsTaggedItem] ([#293](https://github.com/ibexa/segmentation/pull/293))
- [IBX-13002](https://issues.support.ibexa.co/issue/IBX-13002): Realigned the segment view resource and its client to the v3 profile ([#295](https://github.com/ibexa/segmentation/pull/295))
- [IBX-13269](https://issues.support.ibexa.co/issue/IBX-13269) Used shared BO locale helper ([#296](https://github.com/ibexa/segmentation/pull/296))
- [IBX-13090](https://issues.support.ibexa.co/issue/IBX-13090): Moved the Targeting block to the content category ([#289](https://github.com/ibexa/segmentation/pull/289))
- [IBX-13186](https://issues.support.ibexa.co/issue/IBX-13186): Removed the edition badges from the REST endpoints ([#298](https://github.com/ibexa/segmentation/pull/298))
- [IBX-13353](https://issues.support.ibexa.co/issue/IBX-13353): Fixed empty error notification in audience group modal ([#297](https://github.com/ibexa/segmentation/pull/297))
- [IBX-13476](https://issues.support.ibexa.co/issue/IBX-13476): Switched the v3 tests to ibexa/test-api-platform ([#301](https://github.com/ibexa/segmentation/pull/301))
- [IBX-13079](https://issues.support.ibexa.co/issue/IBX-13079): Adapted the v3 integration tests to api-platform/core 5.0 ([#304](https://github.com/ibexa/segmentation/pull/304))

## [ibexa/seo](https://github.com/ibexa/seo) changes between [v5.0.11](https://github.com/ibexa/seo/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/seo/releases/tag/v6.0.0)


### Improvements

- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#63](https://github.com/ibexa/seo/pull/63))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#66](https://github.com/ibexa/seo/pull/66))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#74](https://github.com/ibexa/seo/pull/74))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#75](https://github.com/ibexa/seo/pull/75))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#77](https://github.com/ibexa/seo/pull/77))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#78](https://github.com/ibexa/seo/pull/78))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#79](https://github.com/ibexa/seo/pull/79))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Added expectations to mocks in tests touched by merge-up
- [IBX-12106](https://issues.support.ibexa.co/issue/IBX-12106): Adapted tests to the DOMDocument-only RichText Value constructor ([#73](https://github.com/ibexa/seo/pull/73))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#83](https://github.com/ibexa/seo/pull/83))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#82](https://github.com/ibexa/seo/pull/82))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#65](https://github.com/ibexa/seo/pull/65))

## [ibexa/share](https://github.com/ibexa/share) changes between [v5.0.11](https://github.com/ibexa/share/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/share/releases/tag/v6.0.0)


### Improvements

- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#186](https://github.com/ibexa/share/pull/186))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#193](https://github.com/ibexa/share/pull/193))
- [IBX-12247](https://issues.support.ibexa.co/issue/IBX-12247): Fixed invite modal people input styling ([#196](https://github.com/ibexa/share/pull/196))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Fixed PostgreSQL server version parameter in CI ([#200](https://github.com/ibexa/share/pull/200))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted the Behat suites to PHP configuration ([#202](https://github.com/ibexa/share/pull/202))
- [IBX-12188](https://issues.support.ibexa.co/issue/IBX-12188): Replaced hand-rolled alert markup with the design-system Alert ([#198](https://github.com/ibexa/share/pull/198))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed the unused data-session-id attribute from the share widget ([#206](https://github.com/ibexa/share/pull/206))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#207](https://github.com/ibexa/share/pull/207))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#208](https://github.com/ibexa/share/pull/208))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#214](https://github.com/ibexa/share/pull/214))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#219](https://github.com/ibexa/share/pull/219))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#222](https://github.com/ibexa/share/pull/222))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Set field language code in RedirectToContentDraftEditSubscriberTest
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#226](https://github.com/ibexa/share/pull/226))
- [IBX-12696](https://issues.support.ibexa.co/issue/IBX-12696): Fixed separator position in share access popup menu ([#223](https://github.com/ibexa/share/pull/223))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#233](https://github.com/ibexa/share/pull/233))
- [IBX-11843](https://issues.support.ibexa.co/issue/IBX-11843): Matched the invite widget panel radius to the 8px input ([#232](https://github.com/ibexa/share/pull/232))
- [IBX-13138](https://issues.support.ibexa.co/issue/IBX-13138): Restricted content sharing to preview only ([#234](https://github.com/ibexa/share/pull/234))
- [IBX-13138](https://issues.support.ibexa.co/issue/IBX-13138): Fixed code style and PHPStan issues after the merge-up
- [IBX-12216](https://issues.support.ibexa.co/issue/IBX-12216): Adjusted invitation email templates to the new email layout ([#224](https://github.com/ibexa/share/pull/224))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added the schema alignment test ([#236](https://github.com/ibexa/share/pull/236))
- [IBX-13138](https://issues.support.ibexa.co/issue/IBX-13138): Adapted the merged tests to PHPUnit 11, Symfony 8.1 and DBAL 4
- [IBX-13138](https://issues.support.ibexa.co/issue/IBX-13138): Moved the validation service definitions to PHP ([#239](https://github.com/ibexa/share/pull/239))
- [IBX-13142](https://issues.support.ibexa.co/issue/IBX-13142): Added a foreign key from the collaboration content to the language table ([#235](https://github.com/ibexa/share/pull/235))
- [IBX-13138](https://issues.support.ibexa.co/issue/IBX-13138): Removed the deprecated ContentSessionScope::EDIT constant ([#241](https://github.com/ibexa/share/pull/241))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#192](https://github.com/ibexa/share/pull/192))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added Doctrine Migrations baseline for ibexa/share ([#242](https://github.com/ibexa/share/pull/242))
- [IBX-13507](https://issues.support.ibexa.co/issue/IBX-13507): Renamed Ibexa users to Cohesivo users in the share dialog ([#245](https://github.com/ibexa/share/pull/245))

## [ibexa/site-context](https://github.com/ibexa/site-context) changes between [v5.0.11](https://github.com/ibexa/site-context/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/site-context/releases/tag/v6.0.0)


### Improvements

- [IBX-11708](https://issues.support.ibexa.co/issue/IBX-11708): Implemented attribute groups and attribute definitions CRUD contracts and persistence ([#100](https://github.com/ibexa/site-context/pull/100))
- [IBX-11759](https://issues.support.ibexa.co/issue/IBX-11759): Fixed missing YAML config import ([#101](https://github.com/ibexa/site-context/pull/101))
- [IBX-11772](https://issues.support.ibexa.co/issue/IBX-11772): Implemented attribute types services and form types ([#102](https://github.com/ibexa/site-context/pull/102))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Implemented Site Context's instance CRUD ([#104](https://github.com/ibexa/site-context/pull/104))
- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#99](https://github.com/ibexa/site-context/pull/99))
- [IBX-11846](https://issues.support.ibexa.co/issue/IBX-11846): Added AttributeGroupService implementation and simplified domain mappers ([#105](https://github.com/ibexa/site-context/pull/105))
- [IBX-11846](https://issues.support.ibexa.co/issue/IBX-11846): Implemented migrations support for attribute groups ([#106](https://github.com/ibexa/site-context/pull/106))
- [IBX-11846](https://issues.support.ibexa.co/issue/IBX-11846): Implemented migrations support for attribute definitions ([#107](https://github.com/ibexa/site-context/pull/107))
- [IBX-11707](https://issues.support.ibexa.co/issue/IBX-11707): Implemented site context assignment API with persistence ([#108](https://github.com/ibexa/site-context/pull/108))
- [IBX-11706](https://issues.support.ibexa.co/issue/IBX-11706): Added policies and limitations protecting site context's CRUD and assignment API ([#109](https://github.com/ibexa/site-context/pull/109))
- [IBX-11708](https://issues.support.ibexa.co/issue/IBX-11708): Implemented UI interface for attribute group CRUD ([#110](https://github.com/ibexa/site-context/pull/110))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Added additional metadata fields to site context instance ([#115](https://github.com/ibexa/site-context/pull/115))
- [IBX-11708](https://issues.support.ibexa.co/issue/IBX-11708): Added attribute definitions UI CRUD support ([#114](https://github.com/ibexa/site-context/pull/114))
- [IBX-11708](https://issues.support.ibexa.co/issue/IBX-11708): Added unit tests for `IdentifierPrefixCriterion` and `UniqueAttributeDefinitionIdentifierValidator` ([#116](https://github.com/ibexa/site-context/pull/116))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Implemented list UI for Site Context instances ([#120](https://github.com/ibexa/site-context/pull/120))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#118](https://github.com/ibexa/site-context/pull/118))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Implemented view UI for Site Context instances ([#122](https://github.com/ibexa/site-context/pull/122))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#125](https://github.com/ibexa/site-context/pull/125))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Added Site Context create/edit form ([#124](https://github.com/ibexa/site-context/pull/124))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Added site context logo and content reference attribute field handling ([#126](https://github.com/ibexa/site-context/pull/126))
- [IBX-11708](https://issues.support.ibexa.co/issue/IBX-11708): Added configuration of attribute definition options ([#127](https://github.com/ibexa/site-context/pull/127))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Provided UI for Site Context instance translations ([#128](https://github.com/ibexa/site-context/pull/128))
- [IBX-11708](https://issues.support.ibexa.co/issue/IBX-11708): Implemented permission for managing attribute groups and attribute definitions ([#133](https://github.com/ibexa/site-context/pull/133))
- [IBX-11699](https://issues.support.ibexa.co/issue/IBX-11699): Provided initial set of attribute groups and definitions via migrations ([#134](https://github.com/ibexa/site-context/pull/134))
- [IBX-12224](https://issues.support.ibexa.co/issue/IBX-12224): Added autogeneration to identifier in context create/edit ([#135](https://github.com/ibexa/site-context/pull/135))
- [IBX-12198](https://issues.support.ibexa.co/issue/IBX-12198): Fixed main `null` values in site context form validation ([#137](https://github.com/ibexa/site-context/pull/137))
- [IBX-12199](https://issues.support.ibexa.co/issue/IBX-12199): Removed the `icon` property from attribute group ([#138](https://github.com/ibexa/site-context/pull/138))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Implemented Site Context's attribute value rendering ([#132](https://github.com/ibexa/site-context/pull/132))
- [IBX-12225](https://issues.support.ibexa.co/issue/IBX-12225): Introduced protected not-deletable AI attribute groups ([#136](https://github.com/ibexa/site-context/pull/136))
- [IBX-11707](https://issues.support.ibexa.co/issue/IBX-11707): Removed the possibility to assign site access groups to Brand Contexts ([#142](https://github.com/ibexa/site-context/pull/142))
- [IBX-12232](https://issues.support.ibexa.co/issue/IBX-12232): Fixed missing icon on Add buttons and converted them to DS components ([#141](https://github.com/ibexa/site-context/pull/141))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Prefilled missing attribute values on create and displayed all definitions in view ([#140](https://github.com/ibexa/site-context/pull/140))
- [IBX-11707](https://issues.support.ibexa.co/issue/IBX-11707): Implemented UI for assigning site accesses to brand contexts ([#144](https://github.com/ibexa/site-context/pull/144))
- [IBX-11707](https://issues.support.ibexa.co/issue/IBX-11707): Implemented UI for viewing site accesses assignments ([#146](https://github.com/ibexa/site-context/pull/146))
- [IBX-12301](https://issues.support.ibexa.co/issue/IBX-12301): Implemented brand context completion meters ([#147](https://github.com/ibexa/site-context/pull/147))
- [IBX-12207](https://issues.support.ibexa.co/issue/IBX-12207): Updated site context switcher states and geometry ([#148](https://github.com/ibexa/site-context/pull/148))
- [IBX-12342](https://issues.support.ibexa.co/issue/IBX-12342): Provided template for brand context limitations rendering ([#150](https://github.com/ibexa/site-context/pull/150))
- [IBX-12345](https://issues.support.ibexa.co/issue/IBX-12345): Remove filters on attribute group/definition lists ([#155](https://github.com/ibexa/site-context/pull/155))
- [IBX-12359](https://issues.support.ibexa.co/issue/IBX-12359): Fixed validation in attribute group/definition forms ([#156](https://github.com/ibexa/site-context/pull/156))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#149](https://github.com/ibexa/site-context/pull/149))
- [IBX-11701](https://issues.support.ibexa.co/issue/IBX-11701): Exposed brand context badges to frontend config provider ([#152](https://github.com/ibexa/site-context/pull/152))
- [IBX-12361](https://issues.support.ibexa.co/issue/IBX-12361): Implemented not blank richtext validator ([#157](https://github.com/ibexa/site-context/pull/157))
- [IBX-12200](https://issues.support.ibexa.co/issue/IBX-12200): Fixed embedding image into richtext attribute ([#158](https://github.com/ibexa/site-context/pull/158))
- [IBX-11701](https://issues.support.ibexa.co/issue/IBX-11701): Extended content tree with brand context badges ([#153](https://github.com/ibexa/site-context/pull/153))
- [IBX-12243](https://issues.support.ibexa.co/issue/IBX-12243): Implemented color attribute design ([#159](https://github.com/ibexa/site-context/pull/159))
- [IBX-12242](https://issues.support.ibexa.co/issue/IBX-12242): Implemented image attribute design ([#143](https://github.com/ibexa/site-context/pull/143))
- [IBX-12444](https://issues.support.ibexa.co/issue/IBX-12444): Implemented site context selector dropdown grouped by Brand Context ([#161](https://github.com/ibexa/site-context/pull/161))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#163](https://github.com/ibexa/site-context/pull/163))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#165](https://github.com/ibexa/site-context/pull/165))
- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): [GHA][Backend CI] Standardised the 6.0-only integration test jobs
- [IBX-11700](https://issues.support.ibexa.co/issue/IBX-11700): Handled nullable site template in context choice view factory ([#174](https://github.com/ibexa/site-context/pull/174))
- [IBX-12666](https://issues.support.ibexa.co/issue/IBX-12666): Aligned the languages +N tag with the site-factory chips pattern ([#173](https://github.com/ibexa/site-context/pull/173))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#167](https://github.com/ibexa/site-context/pull/167))
- [IBX-12655](https://issues.support.ibexa.co/issue/IBX-12655): Replaced legacy buttons with design system components in brand context views ([#170](https://github.com/ibexa/site-context/pull/170))
- [IBX-12688](https://issues.support.ibexa.co/issue/IBX-12688): Changed the empty label of the attribute definition type selector ([#176](https://github.com/ibexa/site-context/pull/176))
- [IBX-11700](https://issues.support.ibexa.co/issue/IBX-11700): Implemented brand context filter in the "Sites" module of `site-factory` bundle ([#166](https://github.com/ibexa/site-context/pull/166))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#175](https://github.com/ibexa/site-context/pull/175))
- [IBX-11700](https://issues.support.ibexa.co/issue/IBX-11700): Added brand context column in the "Sites" module of `site-factory` bundle ([#169](https://github.com/ibexa/site-context/pull/169))
- [IBX-12690](https://issues.support.ibexa.co/issue/IBX-12690): Reworked the empty state of the brand context assignments tab ([#178](https://github.com/ibexa/site-context/pull/178))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Regenerated the deprecation baseline after the Symfony ([#177](https://github.com/ibexa/site-context/pull/177))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Handle missing image for thumbnail in brand context form ([#182](https://github.com/ibexa/site-context/pull/182))
- [IBX-12252](https://issues.support.ibexa.co/issue/IBX-12252): Collapsed overflowing brand context tabs into the "More" dropdown ([#180](https://github.com/ibexa/site-context/pull/180))
- [IBX-12364](https://issues.support.ibexa.co/issue/IBX-12364): Changed the brand context side panel headings to sentence case ([#185](https://github.com/ibexa/site-context/pull/185))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Removed stale Symfony deprecation entries from the PHPUnit baseline ([#189](https://github.com/ibexa/site-context/pull/189))
- [IBX-12401](https://issues.support.ibexa.co/issue/IBX-12401): Added an info alert to the Assign sites modal for sites taken by another brand context ([#186](https://github.com/ibexa/site-context/pull/186))
- [IBX-12704](https://issues.support.ibexa.co/issue/IBX-12704): Aligned integration tests with the swapped fixture language IDs ([#190](https://github.com/ibexa/site-context/pull/190))
- [IBX-12362](https://issues.support.ibexa.co/issue/IBX-12362): Unified field validation in brand context, attribute group and attribute definition forms ([#184](https://github.com/ibexa/site-context/pull/184))
- [IBX-12364](https://issues.support.ibexa.co/issue/IBX-12364): Changed the brand context list title to sentence case ([#188](https://github.com/ibexa/site-context/pull/188))
- [IBX-11698](https://issues.support.ibexa.co/issue/IBX-11698): Handled brand context deletion ([#183](https://github.com/ibexa/site-context/pull/183))
- [IBX-12703](https://issues.support.ibexa.co/issue/IBX-12703): Removed site access group limitation ([#195](https://github.com/ibexa/site-context/pull/195))
- [IBX-12699](https://issues.support.ibexa.co/issue/IBX-12699): Added permission check for edit button in brand context list ([#194](https://github.com/ibexa/site-context/pull/194))
- [IBX-12697](https://issues.support.ibexa.co/issue/IBX-12697): Gated brand context menu item with the view policy ([#193](https://github.com/ibexa/site-context/pull/193))
- [IBX-11700](https://issues.support.ibexa.co/issue/IBX-11700): Added brand context column to the Public access list in site factory ([#181](https://github.com/ibexa/site-context/pull/181))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#191](https://github.com/ibexa/site-context/pull/191))
- [IBX-12363](https://issues.support.ibexa.co/issue/IBX-12363): Displayed Site Factory sites by name and domain in brand context assignments ([#187](https://github.com/ibexa/site-context/pull/187))
- [IBX-12729](https://issues.support.ibexa.co/issue/IBX-12729): Clamped the brand context header description to two lines ([#198](https://github.com/ibexa/site-context/pull/198))
- [IBX-12664](https://issues.support.ibexa.co/issue/IBX-12664): Added headless content preview to site context ([#192](https://github.com/ibexa/site-context/pull/192))
- [IBX-12802](https://issues.support.ibexa.co/issue/IBX-12802): Displayed Site Factory site domains in brand context assignments list ([#201](https://github.com/ibexa/site-context/pull/201))
- [IBX-12804](https://issues.support.ibexa.co/issue/IBX-12804): Clamped the brand context list card description to three lines ([#202](https://github.com/ibexa/site-context/pull/202))
- [IBX-12761](https://issues.support.ibexa.co/issue/IBX-12761): Truncated long brand context names in content tree badges ([#199](https://github.com/ibexa/site-context/pull/199))
- [IBX-12771](https://issues.support.ibexa.co/issue/IBX-12771): Integrated Content Tree location preview as a React Content Tree extension ([#196](https://github.com/ibexa/site-context/pull/196))
- [IBX-12805](https://issues.support.ibexa.co/issue/IBX-12805): Displayed all configured languages in the site switcher ([#203](https://github.com/ibexa/site-context/pull/203))
- [IBX-12808](https://issues.support.ibexa.co/issue/IBX-12808): Fixed language dropdown in the Assign sites modal ([#205](https://github.com/ibexa/site-context/pull/205))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#208](https://github.com/ibexa/site-context/pull/208))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added Doctrine Migrations baseline for ibexa/site-context ([#121](https://github.com/ibexa/site-context/pull/121))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Brought the install baseline in line with schema.yaml ([#209](https://github.com/ibexa/site-context/pull/209))
- [IBX-12884](https://issues.support.ibexa.co/issue/IBX-12884): Explained the AI context impact in the brand context AI banner ([#218](https://github.com/ibexa/site-context/pull/218))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12887](https://issues.support.ibexa.co/issue/IBX-12887): Added the selected brand context banner to the content create and edit forms ([#219](https://github.com/ibexa/site-context/pull/219))
- [IBX-12871](https://issues.support.ibexa.co/issue/IBX-12871): Replaced the alert in the brand context delete modal with plain text ([#216](https://github.com/ibexa/site-context/pull/216))
- [IBX-12832](https://issues.support.ibexa.co/issue/IBX-12832): Added the form builder generic types to LocationPreview ([#211](https://github.com/ibexa/site-context/pull/211))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#225](https://github.com/ibexa/site-context/pull/225))
- [IBX-11704](https://issues.support.ibexa.co/issue/IBX-11704): Introduced service providing AI guidelines based on brand context ([#204](https://github.com/ibexa/site-context/pull/204))
- [IBX-11704](https://issues.support.ibexa.co/issue/IBX-11704): Provided brand context AI guidelines to `connector-ai` prompts ([#206](https://github.com/ibexa/site-context/pull/206))
- [IBX-12970](https://issues.support.ibexa.co/issue/IBX-12970): Introduced the `list_brand_contexts` MCP tool ([#220](https://github.com/ibexa/site-context/pull/220))
- [IBX-12970](https://issues.support.ibexa.co/issue/IBX-12970): Introduced the `get_brand_context` MCP tool ([#221](https://github.com/ibexa/site-context/pull/221))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped test kernel overrides of deprecated IbexaTestKernel methods ([#227](https://github.com/ibexa/site-context/pull/227))
- [IBX-12837](https://issues.support.ibexa.co/issue/IBX-12837): Prefixed the headless preview URL parameters with ibx ([#212](https://github.com/ibexa/site-context/pull/212))
- [IBX-12400](https://issues.support.ibexa.co/issue/IBX-12400): Changed brand context assignments list to the new design ([#226](https://github.com/ibexa/site-context/pull/226))
- [IBX-12710](https://issues.support.ibexa.co/issue/IBX-12710): Renamed "Site management" breadcrumb to "Sites" ([#223](https://github.com/ibexa/site-context/pull/223))
- [IBX-12652](https://issues.support.ibexa.co/issue/IBX-12652): Added not configured placeholders to the location preview ([#210](https://github.com/ibexa/site-context/pull/210))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#123](https://github.com/ibexa/site-context/pull/123))
- [IBX-13078](https://issues.support.ibexa.co/issue/IBX-13078): Added format and length validation to brand context attribute values ([#232](https://github.com/ibexa/site-context/pull/232))
- [IBX-13080](https://issues.support.ibexa.co/issue/IBX-13080): Fixed the missing error for a select attribute definition without choices ([#233](https://github.com/ibexa/site-context/pull/233))
- [IBX-13070](https://issues.support.ibexa.co/issue/IBX-13070): Dropped SchemaAssetsFilterBypass from integration test config ([#231](https://github.com/ibexa/site-context/pull/231))
- [IBX-13045](https://issues.support.ibexa.co/issue/IBX-13045): Added alert about not selected Brand Context in content forms ([#235](https://github.com/ibexa/site-context/pull/235))
- [IBX-13173](https://issues.support.ibexa.co/issue/IBX-13173): Fixed the missing error for a structure attribute value that is not a JSON object or array ([#237](https://github.com/ibexa/site-context/pull/237))
- [IBX-13193](https://issues.support.ibexa.co/issue/IBX-13193): Restricted deletion of languages used by Brand Context translations ([#238](https://github.com/ibexa/site-context/pull/238))
- [IBX-13230](https://issues.support.ibexa.co/issue/IBX-13230): Allowed running code in a given site context ([#239](https://github.com/ibexa/site-context/pull/239))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Tagged provisioners for the Cohesivo edition ([#236](https://github.com/ibexa/site-context/pull/236))
- [IBX-13265](https://issues.support.ibexa.co/issue/IBX-13265): Fixed two tooltips shown at once on disabled brand context switcher ([#240](https://github.com/ibexa/site-context/pull/240))
- [IBX-13284](https://issues.support.ibexa.co/issue/IBX-13284): Fixed brand context attribute tabs to match the design ([#241](https://github.com/ibexa/site-context/pull/241))
- [IBX-13291](https://issues.support.ibexa.co/issue/IBX-13291): Moved Authors tab to the end of brand context view ([#243](https://github.com/ibexa/site-context/pull/243))
- [IBX-13290](https://issues.support.ibexa.co/issue/IBX-13290): Fixed brand context list design inconsistencies ([#242](https://github.com/ibexa/site-context/pull/242))
- [IBX-13293](https://issues.support.ibexa.co/issue/IBX-13293): Removed duplicated tab name from brand context view tabs ([#245](https://github.com/ibexa/site-context/pull/245))
- [IBX-13292](https://issues.support.ibexa.co/issue/IBX-13292): Added AI sign to the AI context section on brand context create and edit forms ([#244](https://github.com/ibexa/site-context/pull/244))
- [IBX-13104](https://issues.support.ibexa.co/issue/IBX-13104): [Tests] Dropped the removed validateOutputSchema argument from the MCP brand context tools tests
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Tagged the provisioners for the Commerce SDK install type ([#246](https://github.com/ibexa/site-context/pull/246))
- [IBX-13368](https://issues.support.ibexa.co/issue/IBX-13368): Aligned brand context Authors tab to the design ([#247](https://github.com/ibexa/site-context/pull/247))
- [IBX-13188](https://issues.support.ibexa.co/issue/IBX-13188): Used tilde dev-branch constraints for Ibexa siblings ([#251](https://github.com/ibexa/site-context/pull/251))
- [IBX-12859](https://issues.support.ibexa.co/issue/IBX-12859): Hid the location preview popover while an item context menu is open ([#230](https://github.com/ibexa/site-context/pull/230))
- [IBX-13473](https://issues.support.ibexa.co/issue/IBX-13473): Removed dead focus mode toggler script ([#250](https://github.com/ibexa/site-context/pull/250))
- [IBX-13517](https://issues.support.ibexa.co/issue/IBX-13517): Used a stable constraint for nyholm/psr7 ([#252](https://github.com/ibexa/site-context/pull/252))

## [ibexa/site-factory](https://github.com/ibexa/site-factory) changes between [v5.0.11](https://github.com/ibexa/site-factory/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/site-factory/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#162](https://github.com/ibexa/site-factory/pull/162))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated PARAM_STR_ARRAY with ArrayParameterType ([#176](https://github.com/ibexa/site-factory/pull/176))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#169](https://github.com/ibexa/site-factory/pull/169))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#178](https://github.com/ibexa/site-factory/pull/178))
- [IBX-5753](https://issues.support.ibexa.co/issue/IBX-5753): Adjusted 6.0 tests ([#183](https://github.com/ibexa/site-factory/pull/183))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#185](https://github.com/ibexa/site-factory/pull/185))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Convert Behat annotations to attributes and add PHP suite configuration ([#188](https://github.com/ibexa/site-factory/pull/188))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#191](https://github.com/ibexa/site-factory/pull/191))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#182](https://github.com/ibexa/site-factory/pull/182))
- [IBX-12279](https://issues.support.ibexa.co/issue/IBX-12279): Removed the status label override in favour of DS label styling ([#189](https://github.com/ibexa/site-factory/pull/189))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#197](https://github.com/ibexa/site-factory/pull/197))
- [IBX-11700](https://issues.support.ibexa.co/issue/IBX-11700): Implemented new UI for the "Sites" list ([#194](https://github.com/ibexa/site-factory/pull/194))
- [IBX-11700](https://issues.support.ibexa.co/issue/IBX-11700): Implemented language filter in the "Sites" list module with filter extension point ([#195](https://github.com/ibexa/site-factory/pull/195))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#200](https://github.com/ibexa/site-factory/pull/200))
- [IBX-11700](https://issues.support.ibexa.co/issue/IBX-11700): Implemented column extension point for the "Sites" module's list ([#199](https://github.com/ibexa/site-factory/pull/199))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#203](https://github.com/ibexa/site-factory/pull/203))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Regenerated the deprecation baseline after the Symfony deprecation fixes ([#204](https://github.com/ibexa/site-factory/pull/204))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Removed stale Symfony deprecation entries from the PHPUnit baseline ([#206](https://github.com/ibexa/site-factory/pull/206))
- [IBX-11700](https://issues.support.ibexa.co/issue/IBX-11700): Introduced public access list column extension point ([#205](https://github.com/ibexa/site-factory/pull/205))
- [IBX-12697](https://issues.support.ibexa.co/issue/IBX-12697): Remove the "Sites management" menu item if no children are present ([#208](https://github.com/ibexa/site-factory/pull/208))
- [IBX-12363](https://issues.support.ibexa.co/issue/IBX-12363): Resolved Site Factory public accesses to their site name and domain ([#207](https://github.com/ibexa/site-factory/pull/207))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#212](https://github.com/ibexa/site-factory/pull/212))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#217](https://github.com/ibexa/site-factory/pull/217))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Turned the PostgreSQL SERIAL columns into identity columns on 6.0 ([#174](https://github.com/ibexa/site-factory/pull/174))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Injected RepositoryConfigurationProviderInterface instead of the deprecated RepositoryConfigurationProvider service ([#221](https://github.com/ibexa/site-factory/pull/221))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#224](https://github.com/ibexa/site-factory/pull/224))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped the DefaultRouter alias deprecation from the integration baseline ([#226](https://github.com/ibexa/site-factory/pull/226))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#223](https://github.com/ibexa/site-factory/pull/223))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped test kernel overrides of deprecated IbexaTestKernel methods ([#228](https://github.com/ibexa/site-factory/pull/228))
- [IBX-12710](https://issues.support.ibexa.co/issue/IBX-12710): Simplified main menu naming ([#222](https://github.com/ibexa/site-factory/pull/222))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#237](https://github.com/ibexa/site-factory/pull/237))
- [IBX-11843](https://issues.support.ibexa.co/issue/IBX-11843): Removed the red error background from Site Factory widgets ([#235](https://github.com/ibexa/site-factory/pull/235))
- [IBX-13077](https://issues.support.ibexa.co/issue/IBX-13077): Fixed array parameter binding in the site list query ([#239](https://github.com/ibexa/site-factory/pull/239))
- [IBX-12993](https://issues.support.ibexa.co/issue/IBX-12993): Dropped the header border reset the shared title no longer needs ([#238](https://github.com/ibexa/site-factory/pull/238))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#175](https://github.com/ibexa/site-factory/pull/175))
- [IBX-13424](https://issues.support.ibexa.co/issue/IBX-13424): Fixed tree root location ID not saved on public access update ([#247](https://github.com/ibexa/site-factory/pull/247))
- [IBX-13464](https://issues.support.ibexa.co/issue/IBX-13464): Blocked deletion of the site tree's root node which is used for public access ([#250](https://github.com/ibexa/site-factory/pull/250))
- [IBX-13465](https://issues.support.ibexa.co/issue/IBX-13465): Validated that tree root locations exist on site update ([#249](https://github.com/ibexa/site-factory/pull/249))
- [IBX-13332](https://issues.support.ibexa.co/issue/IBX-13332): Initialised the design system components of the added public access ([#245](https://github.com/ibexa/site-factory/pull/245))
- [IBX-8090](https://issues.support.ibexa.co/issue/IBX-8090): Resolved the site skeletons location by remote ID ([#251](https://github.com/ibexa/site-factory/pull/251))
- [IBX-13342](https://issues.support.ibexa.co/issue/IBX-13342): Fixed required field validation in the site create and edit forms ([#246](https://github.com/ibexa/site-factory/pull/246))
- [IBX-13182](https://issues.support.ibexa.co/issue/IBX-13182): Switched the browser tests to the Cohesivo workflow ([#253](https://github.com/ibexa/site-factory/pull/253))
- [IBX-12853](https://issues.support.ibexa.co/issue/IBX-12853): [Behat] Waited for the site status toggle to switch ([#254](https://github.com/ibexa/site-factory/pull/254))

## [ibexa/solr](https://github.com/ibexa/solr) changes between [v5.0.11](https://github.com/ibexa/solr/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/solr/releases/tag/v6.0.0)


### Improvements

- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#122](https://github.com/ibexa/solr/pull/122))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#123](https://github.com/ibexa/solr/pull/123))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#124](https://github.com/ibexa/solr/pull/124))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed the service definition of an aggregation key mapper that no longer exists ([#125](https://github.com/ibexa/solr/pull/125))
- [IBX-12704](https://issues.support.ibexa.co/issue/IBX-12704): Swapped eng-GB and eng-US in the multi-core test endpoint mappings ([#127](https://github.com/ibexa/solr/pull/127))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#126](https://github.com/ibexa/solr/pull/126))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#128](https://github.com/ibexa/solr/pull/128))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Injected RepositoryConfigurationProviderInterface instead of the deprecated RepositoryConfigurationProvider service ([#132](https://github.com/ibexa/solr/pull/132))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12271](https://issues.support.ibexa.co/issue/IBX-12271): Implemented Solr 10 support ([#118](https://github.com/ibexa/solr/pull/118))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped deprecated ibexa.solr.result_extractor service and alias ([#135](https://github.com/ibexa/solr/pull/135))

## [ibexa/standard-design](https://github.com/ibexa/standard-design) changes between [v5.0.11](https://github.com/ibexa/standard-design/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/standard-design/releases/tag/v6.0.0)


### Improvements

- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#36](https://github.com/ibexa/standard-design/pull/36))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#37](https://github.com/ibexa/standard-design/pull/37))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#40](https://github.com/ibexa/standard-design/pull/40))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Added ibexa/doctrine-migrations to require-dev
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check

## [ibexa/system-info](https://github.com/ibexa/system-info) changes between [v5.0.11](https://github.com/ibexa/system-info/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/system-info/releases/tag/v6.0.0)


### Improvements

- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replaced deprecated platform getName() check with instanceof ([#86](https://github.com/ibexa/system-info/pull/86))
- [IBX-12240](https://issues.support.ibexa.co/issue/IBX-12240): Changed X-Powered-By header value to Cohesivo CMS ([#89](https://github.com/ibexa/system-info/pull/89))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#90](https://github.com/ibexa/system-info/pull/90))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#94](https://github.com/ibexa/system-info/pull/94))
- [IBX-11778](https://issues.support.ibexa.co/issue/IBX-11778): [GHA][Frontend build] Dropped the dead main push trigger
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#95](https://github.com/ibexa/system-info/pull/95))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Fixed dynamic calls to static methods ([#97](https://github.com/ibexa/system-info/pull/97))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Replaced deprecated DBAL quoteIdentifier() calls with quoteSingleIdentifier() ([#98](https://github.com/ibexa/system-info/pull/98))
- [IBX-12045](https://issues.support.ibexa.co/issue/IBX-12045): Bumped ibexa/templated-uri-bundle to ^6.0 for PHP service configuration ([#99](https://github.com/ibexa/system-info/pull/99))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required PHP 8.5 ([#100](https://github.com/ibexa/system-info/pull/100))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Injected RepositoryConfigurationProviderInterface instead of the deprecated RepositoryConfigurationProvider service ([#104](https://github.com/ibexa/system-info/pull/104))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped ibexa/templated-uri-bundle dependency ([#107](https://github.com/ibexa/system-info/pull/107))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#108](https://github.com/ibexa/system-info/pull/108))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#85](https://github.com/ibexa/system-info/pull/85))
- [IBX-13183](https://issues.support.ibexa.co/issue/IBX-13183): Recognized the Cohesivo editions in system info
- [IBX-13498](https://issues.support.ibexa.co/issue/IBX-13498): Replaced Ibexa DXP with Cohesivo in the Service Life note ([#110](https://github.com/ibexa/system-info/pull/110))
- [IBX-13509](https://issues.support.ibexa.co/issue/IBX-13509): Replaced Ibexa DXP with Cohesivo in the configuration reference ([#111](https://github.com/ibexa/system-info/pull/111))

## [ibexa/taxonomy](https://github.com/ibexa/taxonomy) changes between [v5.0.11](https://github.com/ibexa/taxonomy/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/taxonomy/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#411](https://github.com/ibexa/taxonomy/pull/411))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#419](https://github.com/ibexa/taxonomy/pull/419))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated DBAL array-param constants and getCountExpression() ([#425](https://github.com/ibexa/taxonomy/pull/425))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#430](https://github.com/ibexa/taxonomy/pull/430))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Forward JoinedTablesTracker to CriterionHandler constructor ([#434](https://github.com/ibexa/taxonomy/pull/434))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): ORM 3 migration for taxonomy ([#436](https://github.com/ibexa/taxonomy/pull/436))
- [IBX-12251](https://issues.support.ibexa.co/issue/IBX-12251): Aligned low-emphasis table actions on `tertiary-alt` button type ([#439](https://github.com/ibexa/taxonomy/pull/439))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#438](https://github.com/ibexa/taxonomy/pull/438))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#441](https://github.com/ibexa/taxonomy/pull/441))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#446](https://github.com/ibexa/taxonomy/pull/446))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#437](https://github.com/ibexa/taxonomy/pull/437))
- [IBX-12493](https://issues.support.ibexa.co/issue/IBX-12493): Scoped TagPicker confirm button to the visible taxonomy tree modal ([#451](https://github.com/ibexa/taxonomy/pull/451))
- [IBX-12348](https://issues.support.ibexa.co/issue/IBX-12348): Fixed vertical spacing below the taxonomy limitation field ([#442](https://github.com/ibexa/taxonomy/pull/442))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#448](https://github.com/ibexa/taxonomy/pull/448))
- [IBX-11842](https://issues.support.ibexa.co/issue/IBX-11842): Accepted the DBAL 4 LockMode enum in findById()
- [IBX-11842](https://issues.support.ibexa.co/issue/IBX-11842): [Tests] Captured SQL via Symfony's debug middleware on DBAL 4
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#455](https://github.com/ibexa/taxonomy/pull/455))
- [IBX-12594](https://issues.support.ibexa.co/issue/IBX-12594): Required ibexa/jms-translation-bundle ^3.0 ([#453](https://github.com/ibexa/taxonomy/pull/453))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#457](https://github.com/ibexa/taxonomy/pull/457))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#459](https://github.com/ibexa/taxonomy/pull/459))
- [IBX-12297](https://issues.support.ibexa.co/issue/IBX-12297): Fixed the Add action in the taxonomy tree ([#445](https://github.com/ibexa/taxonomy/pull/445))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Described OpenAPI responses with ApiPlatform\OpenApi\Model\Response objects ([#460](https://github.com/ibexa/taxonomy/pull/460))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 and DoctrineBundle 3 ([#463](https://github.com/ibexa/taxonomy/pull/463))
- [IBX-11926](https://issues.support.ibexa.co/issue/IBX-11926): Fixed data provider for PHPUnit 11 ([#464](https://github.com/ibexa/taxonomy/pull/464))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#471](https://github.com/ibexa/taxonomy/pull/471))
- [IBX-12811](https://issues.support.ibexa.co/issue/IBX-12811): Added `#[AsTaggedItem]` index to action handlers ([#475](https://github.com/ibexa/taxonomy/pull/475))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Added SchemaBuilderEvent support for taxonomy tables ([#433](https://github.com/ibexa/taxonomy/pull/433))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Removed the Doctrine type comments and turned the SERIAL columns into identity columns ([#472](https://github.com/ibexa/taxonomy/pull/472))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Skipped removing the type comments when there are none ([#477](https://github.com/ibexa/taxonomy/pull/477))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Moved the Doctrine Migrations service definitions to PHP ([#479](https://github.com/ibexa/taxonomy/pull/479))
- [IBX-12803](https://issues.support.ibexa.co/issue/IBX-12803): Migrated the MCP tool test annotations to PHPUnit attributes
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Injected RepositoryConfigurationProviderInterface instead of the deprecated RepositoryConfigurationProvider service ([#482](https://github.com/ibexa/taxonomy/pull/482))
- [IBX-12267](https://issues.support.ibexa.co/issue/IBX-12267): Switched the Elasticsearch integration tests to Elasticsearch 9 ([#461](https://github.com/ibexa/taxonomy/pull/461))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12803](https://issues.support.ibexa.co/issue/IBX-12803): Switched the MCP tool tests merged from 5.0 to PHPUnit attributes
- [IBX-12271](https://issues.support.ibexa.co/issue/IBX-12271): Switched Solr integration tests to the Solr 10 image ([#496](https://github.com/ibexa/taxonomy/pull/496))
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#497](https://github.com/ibexa/taxonomy/pull/497))
- [IBX-12803](https://issues.support.ibexa.co/issue/IBX-12803): Switched the tests merged from 5.0 to PHPUnit attributes
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#490](https://github.com/ibexa/taxonomy/pull/490))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Required the taxonomy identifier in TaxonomyEntryId criterion ([#499](https://github.com/ibexa/taxonomy/pull/499))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#424](https://github.com/ibexa/taxonomy/pull/424))
- [IBX-12545](https://issues.support.ibexa.co/issue/IBX-12545): Fixed the taxonomy validators not attaching to the DS input ([#489](https://github.com/ibexa/taxonomy/pull/489))
- [IBX-12839](https://issues.support.ibexa.co/issue/IBX-12839): Fixed header icons contrast in dark theme ([#491](https://github.com/ibexa/taxonomy/pull/491))
- [IBX-11843](https://issues.support.ibexa.co/issue/IBX-11843): Kept the invalid taxonomy field title neutral ([#509](https://github.com/ibexa/taxonomy/pull/509))
- [IBX-13015](https://issues.support.ibexa.co/issue/IBX-13015): Tagged provisioners for the Cohesivo edition ([#512](https://github.com/ibexa/taxonomy/pull/512))
- [IBX-12669](https://issues.support.ibexa.co/issue/IBX-12669): Replaced the tree header language switcher with the chip dropdown ([#507](https://github.com/ibexa/taxonomy/pull/507))
- [IBX-12736](https://issues.support.ibexa.co/issue/IBX-12736): Aligned tree search match highlight colour with global search ([#514](https://github.com/ibexa/taxonomy/pull/514))
- [IBX-13016](https://issues.support.ibexa.co/issue/IBX-13016): Tagged the provisioners for the Commerce SDK install type ([#517](https://github.com/ibexa/taxonomy/pull/517))
- [IBX-13353](https://issues.support.ibexa.co/issue/IBX-13353): Replaced local error extractor with admin-ui helper ([#520](https://github.com/ibexa/taxonomy/pull/520))
- [IBX-13509](https://issues.support.ibexa.co/issue/IBX-13509): Replaced Ibexa with Cohesivo in the configuration reference ([#526](https://github.com/ibexa/taxonomy/pull/526))

## [ibexa/tree-builder](https://github.com/ibexa/tree-builder) changes between [v5.0.11](https://github.com/ibexa/tree-builder/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/tree-builder/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#199](https://github.com/ibexa/tree-builder/pull/199))
- [IBX-11981](https://issues.support.ibexa.co/issue/IBX-11981): Added selected event for PB handling ([#203](https://github.com/ibexa/tree-builder/pull/203))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#205](https://github.com/ibexa/tree-builder/pull/205))
- [IBX-12171](https://issues.support.ibexa.co/issue/IBX-12171): Restyle tree builder header with DS button and collapse icons ([#207](https://github.com/ibexa/tree-builder/pull/207))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#209](https://github.com/ibexa/tree-builder/pull/209))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#210](https://github.com/ibexa/tree-builder/pull/210))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#213](https://github.com/ibexa/tree-builder/pull/213))
- [IBX-12771](https://issues.support.ibexa.co/issue/IBX-12771): Added renderItemPlugins slot to ListItemSingle ([#214](https://github.com/ibexa/tree-builder/pull/214))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#215](https://github.com/ibexa/tree-builder/pull/215))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#219](https://github.com/ibexa/tree-builder/pull/219))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#206](https://github.com/ibexa/tree-builder/pull/206))
- [IBX-12669](https://issues.support.ibexa.co/issue/IBX-12669): Aligned the tree header with the 6.0 design ([#220](https://github.com/ibexa/tree-builder/pull/220))
- [IBX-12859](https://issues.support.ibexa.co/issue/IBX-12859): Tracked the opened item context menu at tree level and exposed it to item plugins ([#221](https://github.com/ibexa/tree-builder/pull/221))
- [IBX-13182](https://issues.support.ibexa.co/issue/IBX-13182): Switched the browser tests to the Cohesivo workflow ([#224](https://github.com/ibexa/tree-builder/pull/224))

## [ibexa/twig-components](https://github.com/ibexa/twig-components) changes between [v5.0.11](https://github.com/ibexa/twig-components/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/twig-components/releases/tag/v6.0.0)


### Improvements

- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted the Behat suites to PHP configuration ([#32](https://github.com/ibexa/twig-components/pull/32))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): [Tests] Bumped PHPUnit to 11.5 to match ibexa/test-core
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Fixed dynamic calls to static methods ([#34](https://github.com/ibexa/twig-components/pull/34))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#36](https://github.com/ibexa/twig-components/pull/36))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#37](https://github.com/ibexa/twig-components/pull/37))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#30](https://github.com/ibexa/twig-components/pull/30))

## [ibexa/user](https://github.com/ibexa/user) changes between [v5.0.11](https://github.com/ibexa/user/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/user/releases/tag/v6.0.0)


### Improvements

- [IBX-11734](https://issues.support.ibexa.co/issue/IBX-11734): Revamped login page ([#123](https://github.com/ibexa/user/pull/123))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Remove deprecated sequence-name argument from lastInsertId() ([#131](https://github.com/ibexa/user/pull/131))
- [IBX-11774](https://issues.support.ibexa.co/issue/IBX-11774): Changed location into locale in user settings group configuration ([#135](https://github.com/ibexa/user/pull/135))
- [IBX-12207](https://issues.support.ibexa.co/issue/IBX-12207): Aligned default profile image with the harmonized user avatar design ([#137](https://github.com/ibexa/user/pull/137))
- [IBX-11959](https://issues.support.ibexa.co/issue/IBX-11959): Exposed configured password requirements to the frontend ([#132](https://github.com/ibexa/user/pull/132))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#138](https://github.com/ibexa/user/pull/138))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#141](https://github.com/ibexa/user/pull/141))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#144](https://github.com/ibexa/user/pull/144))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Removed Symfony 8 deprecated code usage ([#145](https://github.com/ibexa/user/pull/145))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#149](https://github.com/ibexa/user/pull/149))
- [IBX-12594](https://issues.support.ibexa.co/issue/IBX-12594): Required ibexa/jms-translation-bundle ^3.0 ([#148](https://github.com/ibexa/user/pull/148))
- [IBX-11973](https://issues.support.ibexa.co/issue/IBX-11973): Kept blank login fields distinguishable on authentication failure ([#143](https://github.com/ibexa/user/pull/143))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#151](https://github.com/ibexa/user/pull/151))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Allowed Symfony 8.1 in dependency constraints ([#152](https://github.com/ibexa/user/pull/152))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#162](https://github.com/ibexa/user/pull/162))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Turned the PostgreSQL SERIAL columns into identity columns on 6.0 ([#130](https://github.com/ibexa/user/pull/130))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Replaced the SERIAL conversion loop with plain SQL statements ([#166](https://github.com/ibexa/user/pull/166))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#167](https://github.com/ibexa/user/pull/167))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#169](https://github.com/ibexa/user/pull/169))
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped deprecations due before 6.0 ([#170](https://github.com/ibexa/user/pull/170))
- [IBX-10894](https://issues.support.ibexa.co/issue/IBX-10894): Moved throw error when invitation not found in database to gateway ([#136](https://github.com/ibexa/user/pull/136))
- [IBX-13221](https://issues.support.ibexa.co/issue/IBX-13221): Added dama/doctrine-test-bundle to isolate integration tests ([#176](https://github.com/ibexa/user/pull/176))
- [IBX-13098](https://issues.support.ibexa.co/issue/IBX-13098): Fixed 500 on submit of standalone user invitation form ([#179](https://github.com/ibexa/user/pull/179))
- [IBX-13514](https://issues.support.ibexa.co/issue/IBX-13514): Fixed default profile image initials for names starting with a non-ASCII letter ([#182](https://github.com/ibexa/user/pull/182))
- [IBX-13377](https://issues.support.ibexa.co/issue/IBX-13377): Fixed empty date and time formats in user preferences ([#180](https://github.com/ibexa/user/pull/180))

## [ibexa/version-comparison](https://github.com/ibexa/version-comparison) changes between [v5.0.11](https://github.com/ibexa/version-comparison/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/version-comparison/releases/tag/v6.0.0)


### Improvements

- [IBX-11695](https://issues.support.ibexa.co/issue/IBX-11695): Changed color palette ([#122](https://github.com/ibexa/version-comparison/pull/122))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#126](https://github.com/ibexa/version-comparison/pull/126))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#128](https://github.com/ibexa/version-comparison/pull/128))
- [IBX-12251](https://issues.support.ibexa.co/issue/IBX-12251): Aligned low-emphasis table actions on `tertiary-alt` button type ([#135](https://github.com/ibexa/version-comparison/pull/135))
- [IBX-12417](https://issues.support.ibexa.co/issue/IBX-12417): Centered the back button in the version comparison header ([#140](https://github.com/ibexa/version-comparison/pull/140))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Converted Behat annotations to attributes and added PHP suite configuration ([#139](https://github.com/ibexa/version-comparison/pull/139))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#142](https://github.com/ibexa/version-comparison/pull/142))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#143](https://github.com/ibexa/version-comparison/pull/143))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Replaced the Symfony deprecation thresholds with PHPUnit's native deprecation gate ([#144](https://github.com/ibexa/version-comparison/pull/144))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#146](https://github.com/ibexa/version-comparison/pull/146))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#147](https://github.com/ibexa/version-comparison/pull/147))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#149](https://github.com/ibexa/version-comparison/pull/149))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Removed admin-ui TwigComponent from integration test fixtures ([#151](https://github.com/ibexa/version-comparison/pull/151))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12098](https://issues.support.ibexa.co/issue/IBX-12098): Dropped loading of removed core utils.yml in test setup ([#152](https://github.com/ibexa/version-comparison/pull/152))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#154](https://github.com/ibexa/version-comparison/pull/154))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#127](https://github.com/ibexa/version-comparison/pull/127))

## [ibexa/workflow](https://github.com/ibexa/workflow) changes between [v5.0.11](https://github.com/ibexa/workflow/releases/tag/v5.0.11) and [v6.0.0](https://github.com/ibexa/workflow/releases/tag/v6.0.0)


### Improvements

- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Replace deprecated PARAM_STR_ARRAY/PARAM_INT_ARRAY with ArrayParameterType ([#195](https://github.com/ibexa/workflow/pull/195))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): DS components ([#187](https://github.com/ibexa/workflow/pull/187))
- [IBX-12038](https://issues.support.ibexa.co/issue/IBX-12038): Added ibexa/design-system-twig to require-dev ([#197](https://github.com/ibexa/workflow/pull/197))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Passed JoinedTablesTracker to CriterionHandler constructor ([#198](https://github.com/ibexa/workflow/pull/198))
- [IBX-11909](https://issues.support.ibexa.co/issue/IBX-11909): Adjusted Behat steps to renamed Administration menu item ([#201](https://github.com/ibexa/workflow/pull/201))
- [IBX-12043](https://issues.support.ibexa.co/issue/IBX-12043): Upgraded to Doctrine DBAL 4 ([#202](https://github.com/ibexa/workflow/pull/202))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Convert Behat annotations to attributes and add PHP suite configuration ([#205](https://github.com/ibexa/workflow/pull/205))
- [IBX-12374](https://issues.support.ibexa.co/issue/IBX-12374): Removed the YAML Behat suites twin ([#209](https://github.com/ibexa/workflow/pull/209))
- [IBX-12091](https://issues.support.ibexa.co/issue/IBX-12091): Used translations package extractors in integration tests ([#199](https://github.com/ibexa/workflow/pull/199))
- [IBX-12188](https://issues.support.ibexa.co/issue/IBX-12188): Replaced hand-rolled alert markup with the design-system Alert ([#203](https://github.com/ibexa/workflow/pull/203))
- [IBX-12606](https://issues.support.ibexa.co/issue/IBX-12606): Migrated the test suites to PHPUnit 11 ([#211](https://github.com/ibexa/workflow/pull/211))
- [IBX-12654](https://issues.support.ibexa.co/issue/IBX-12654): Added ibexa/phpstan and fixed dynamic calls to static methods ([#213](https://github.com/ibexa/workflow/pull/213))
- [IBX-12046](https://issues.support.ibexa.co/issue/IBX-12046): Constructed PostMountEvent with component metadata in the versions table workflow subscriber test ([#214](https://github.com/ibexa/workflow/pull/214))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Allowed Symfony 8.1 ([#215](https://github.com/ibexa/workflow/pull/215))
- [IBX-12041](https://issues.support.ibexa.co/issue/IBX-12041): Required Symfony 8.1 and PHP 8.5 ([#222](https://github.com/ibexa/workflow/pull/222))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Turned the PostgreSQL SERIAL columns into identity columns on 6.0 ([#193](https://github.com/ibexa/workflow/pull/193))
- [IBX-12831](https://issues.support.ibexa.co/issue/IBX-12831): Adapted the MCP tool tests to PHPUnit 11
- [IBX-12831](https://issues.support.ibexa.co/issue/IBX-12831): Converted the MCP tools service configuration to PHP
- [IBX-12572](https://issues.support.ibexa.co/issue/IBX-12572): Added notification after applying a workflow transition ([#217](https://github.com/ibexa/workflow/pull/217))
- [IBX-12219](https://issues.support.ibexa.co/issue/IBX-12219): Targeted workflow tabs by the Ibexa tab class in Behat ([#223](https://github.com/ibexa/workflow/pull/223))
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Dropped PHP_CS_FIXER_IGNORE_ENV from code style check
- [IBX-12840](https://issues.support.ibexa.co/issue/IBX-12840): Applied php-cs-fixer changes after merge-up
- [IBX-12992](https://issues.support.ibexa.co/issue/IBX-12992): Dropped HautelookTemplatedUriBundle from the test kernel ([#238](https://github.com/ibexa/workflow/pull/238))
- [IBX-11939](https://issues.support.ibexa.co/issue/IBX-11939): Fixed the 6.0 migrations failing in a dry run before the tables exist ([#236](https://github.com/ibexa/workflow/pull/236))
- [IBX-12032](https://issues.support.ibexa.co/issue/IBX-12032): Relied on the default PHP image in browser tests ([#239](https://github.com/ibexa/workflow/pull/239))
- [IBX-13047](https://issues.support.ibexa.co/issue/IBX-13047): Bumped behat/behat to stable ^4.0 ([#247](https://github.com/ibexa/workflow/pull/247))
- [IBX-13072](https://issues.support.ibexa.co/issue/IBX-13072): Renamed Code block in Behat tests ([#250](https://github.com/ibexa/workflow/pull/250))
- [IBX-13041](https://issues.support.ibexa.co/issue/IBX-13041): Dropped cron/cron dev-master pin ([#249](https://github.com/ibexa/workflow/pull/249))
- [IBX-13147](https://issues.support.ibexa.co/issue/IBX-13147): Upgraded Pagerfanta to v4 ([#253](https://github.com/ibexa/workflow/pull/253))
- [IBX-12388](https://issues.support.ibexa.co/issue/IBX-12388): Dropped the ibexa:migrate:flex-workflow command ([#254](https://github.com/ibexa/workflow/pull/254))
- [IBX-12993](https://issues.support.ibexa.co/issue/IBX-12993): Kept the frame on the review queue dashboard widget ([#248](https://github.com/ibexa/workflow/pull/248))
- [IBX-13104](https://issues.support.ibexa.co/issue/IBX-13104): Dropped the removed validateOutputSchema argument from the MCP workflow tools tests ([#251](https://github.com/ibexa/workflow/pull/251))
- [IBX-13001](https://issues.support.ibexa.co/issue/IBX-13001): Declared the dependency on ibexa/api-platform ([#257](https://github.com/ibexa/workflow/pull/257))
- [IBX-12116](https://issues.support.ibexa.co/issue/IBX-12116): Implement TS types configuration ([#194](https://github.com/ibexa/workflow/pull/194))
- [IBX-12810](https://issues.support.ibexa.co/issue/IBX-12810): Fixed workflow diagram being distorted after paginating in the Content under review tab ([#244](https://github.com/ibexa/workflow/pull/244))

## Added packages

- ibexa/admin-ui-extras v6.0.0
- ibexa/api-platform v6.0.0
- ibexa/cohesivo v6.0.0
- ibexa/data-intelligence-layer v6.0.0
- ibexa/design-system-twig v6.0.0
- ibexa/featured v6.0.0
- ibexa/integrated-help v6.0.0
- ibexa/mcp v6.0.0
- ibexa/translations v6.0.0
- ibexa/translations-management v6.0.0
- ibexa/webhooks v6.0.0

## Removed packages

- ibexa/app-switcher v5.0.11
- ibexa/connector-qualifio v5.0.11
- ibexa/engage v5.0.11
- ibexa/experience v5.0.11
- ibexa/headless v5.0.11
- ibexa/oss v5.0.11
- ibexa/personalization v5.0.11
- ibexa/templated-uri-bundle 4.0.0
- ibexa/templated-uri-router 5.0.0

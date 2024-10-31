**HarnessNation+** is intended to enhance the user experience of players of [HarnessNation](https://www.harnessnation.com/). In doing so, we've implemented the following features, bug fixes, and other enhancements.

<table>
  <thead>
    <tr>
      <th>Date</th>
      <th>Version</th>
      <th>Changes</th>
    </tr>
  </thead>
  <tbody>
    <tr valign="top">
      <td><date>October 27, 2024</date></td>
      <td><code>3.8.0.1</code><br/><sub><i>(Firefox)</i></sub></td>
      <td>
        - <code>[Bug]</code> Fixed a bug in the way breeding reports are created
      </td>
    </tr>
    <tr valign="top">
      <td><date>October 27, 2024</date></td>
      <td><code>3.8.0</code></td>
      <td>
        - <code>[Feature]</code> Added new "copy training" feature for the training centre<br/>
        - <code>[Enhancement]</code> Switched from an options page to a settings popup<br/>
        - <code>[Enhancement]</code> Updated the grouping thresholds for stallion scores<br/>
        - <code>[Enhancement]</code> Updated extension branding<br/>
        - <code>[Bug]</code> Fixed an issue preventing breeding reports from downloading in Firefox
      </td>
    </tr>
    <tr valign="top">
      <td><date>October 24, 2024</date></td>
      <td><code>3.7.6.1</code><br/><sub><i>(Chrome, Edge)</i></sub></td>
      <td>
        - <code>[Bug]</code> Fixed an issue with manifest.json and browsers updated Content-Security-Policy that broke functionality
      </td>
    </tr>
    <tr valign="top">
      <td><date>October 4, 2024</date></td>
      <td><code>3.7.6</td>
      <td>
        - <code>[Bug]</code> Fixed a bug where the stallion score would sometimes show up twice on a horse info page
      </td>
    </tr>
    <tr valign="top">
      <td><date>July 2, 2024</date></td>
      <td><code>3.7.5</td>
      <td>
        - <code>[Bug]</code> Fixed inconsistencies with downloading breeding report files<br/>
        - <code>[Bug]</code> Fixed bug causing the bloodline search to fail in Firefox
      </td>
    </tr>
    <tr valign="top">
      <td><date>February 25, 2024</date></td>
      <td><code>3.7.4</td>
      <td>
        - <code>[Bug]</code> Fixed a bug causing the stallion score update process to exit before completion<br/>
        - <code>[Bug]</code> Fixed an issue rendering tooltips
      </td>
    </tr>
    <tr valign="top">
      <td><date>March 26, 2023</date></td>
      <td><code>3.7.3</td>
      <td>
        - <code>[Enhancement]</code> Added stallion scores to the horse pedigree view<br/>
        - <code>[Bug]</code> Fixed an issue rendering tooltip icons
      </td>
    </tr>
    <tr valign="top">
      <td><date>February 16, 2023</date></td>
      <td><code>3.7.2.1</code><br/><sub><i>(Firefox)</i></sub></td>
      <td>
        - <code>[Enhancement]</code> Replaced use of local copies of firebase and firestore libraries with imports directly from Google CDN
      </td>
    </tr>
    <tr valign="top">
      <td><date>February 8, 2023</date></td>
      <td><code>3.7.2</code></td>
      <td>
        - <code>[Bug]</code> Ensured stallion data is loaded into cache when fetching by id<br/>
        - <code>[Bug]</code> Fixed compatibility issues with Firefox<br/>
        - <code>[Bug]</code> Fixed horse pedigree shading feature broken since `v3.7.0`
      </td>
    </tr>
    <tr valign="top">
      <td><date>February 7, 2023</date></td>
      <td><code>3.7.1</code></td>
      <td>
        - <code>[Bug]</code> Fixed bug where stallion score badge may appear twice on a horse's info page<br/>
        - <code>[Bug]</code> Updated sanity checks to prevent stallion score computations from being done when not needed
      </td>
    </tr>
    <tr valign="top">
      <td><date>February 7, 2023</date></td>
      <td><code>3.7.0</code></td>
      <td>
        - <code>[Feature]</code> Added new stallion score feature
      </td>
    </tr>
    <tr valign="top">
      <td><date>October 5, 2022</date></td>
      <td><code>3.6.2</code></td>
      <td>
        - <code>[Enhancement]</code> Updated the way common ancestors are highlighted in horse pedigrees<br/>
        - <code>[Bug]</code> Fixed timing issue that caused DataTables extension to work unreliably
      </td>
    </tr>
    <tr valign="top">
      <td><date>July 1, 2022</date></td>
      <td><code>3.6.1</code></td>
      <td>
        - <code>[Bug]</code> Fixed timing bug that sometimes caused DataTables settings to not be used
      </td>
    </tr>
    <tr valign="top">
      <td><date>June 15, 2022</date></td>
      <td><code>3.6.0</code></td>
      <td>
        - <code>[Enhancement]</code> Added common ancestor shading when viewing horse pedigree<br/>
        - <code>[Bug]</code> Updated module loading method to address timing inconsistencies
      </td>
    </tr>
    <tr valign="top">
      <td><date>May 24, 2022</date></td>
      <td><code>3.5.0</code></td>
      <td>
        - <code>[Enhancement]</code> Upgraded from manifest v2 to manifest v3
      </td>
    </tr>
    <tr valign="top">
      <td><date>May 13, 2022</date></td>
      <td><code>3.4.2</code></td>
      <td>
        - <code>[Bug]</code> Fixed bug where breeding reports sometimes wouldn't run and provided no feedback<br />
        - <code>[Bug]</code> Fixed bug where bloodline search may not refresh DataTables
      </td>
    </tr>
    <tr valign="top">
      <td><date>March 17, 2022</date></td>
      <td><code>3.4.1</code></td>
      <td>
        - <code>[Bug]</code> Fixed Firefox review and compatibility issues<br />
        - <code>[Bug]</code> Added "Stake Earnings" to breeding report
      </td>
    </tr>
    <tr valign="top">
      <td><date>February 28, 2022</date></td>
      <td><code>3.4.0</code></td>
      <td>
        - <code>[Feature]</code> Added breeding stable broodmare report export (csv)
      </td>
    </tr>
    <tr valign="top">
      <td><date>January 19, 2022</date></td>
      <td><code>3.3.1</code></td>
      <td>
        - <code>[Bug]</code> Switched from options_page to options_ui<br />
        - <code>[Bug]</code> Fixed stallion registry search term not being included in the pattern
      </td>
    </tr>
    <tr valign="top">
      <td><date>January 17, 2022</date></td>
      <td><code>3.3.0</code></td>
      <td>
        - <code>[Feature]</code> Added stallion registry report export (csv)
      </td>
    </tr>
    <tr valign="top">
      <td><date>January 7, 2022</date></td>
      <td><code>3.2.1</code></td>
      <td>
        - <code>[Bug]</code> Fixed bloodline search cache clearing functionality
      </td>
    </tr>
    <tr valign="top">
      <td><date>January 7, 2022</date></td>
      <td><code>3.2.0</code></td>
      <td>
        - <code>[Feature]</code> Added stallion registry bloodline search feature<br />
        - <code>[Enhancement]</code> Added firebase/firestore integration for centralized data store<br />
        - <code>[Enhancement]</code> Revamped options page and colour scheme
      </td>
    </tr>
    <tr valign="top">
      <td><date>January 3, 2022</date></td>
      <td><code>3.1.0</code></td>
      <td>
        - <code>[Feature]</code> Added stud fee calculator with two formula options: APEX_FORMULA and RIDGE_FORMULA<br />
        - <code>[Feature]</code> Added option page to be able to manage supported options
      </td>
    </tr>
    <tr valign="top">
      <td><date>April 7, 2020</date></td>
      <td><code>3.0.1</code></td>
      <td>
        - <code>[Enhancement]</code> Fixed the main and breeding stable table state not persisting for long enough
      </td>
    </tr>
    <tr valign="top">
      <td><date>April 5, 2020</date></td>
      <td><code>3.0.0</code></td>
      <td>
        - <code>[Enhancement]</code> Fixed the progeny list not being paginated, sortable, or filterable on the horse info page
      </td>
    </tr>
  </tbody>
</table>
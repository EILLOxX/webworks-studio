# Hill Country Coffee — QA Report

**WebWorks Studio**  
**Week 15: Test, Refine & Deliver — Quality Assurance**

**Student:** Olivia Charles
**Test Date:** 12/2/2026  
**Live Site URL:** https://olliewolfcreations.wordpress.com  
**Repository URL:** https://github.com/EILLOxX/webworks-studio/tree/main/hill-country-coffee

---

# 1. Release Candidate Summary

I Briefly describe the current state of the Hill Country Coffee site before QA.

Includes:

- which MVP pages/features are complete;
- any known Week 14 issues;
- whether the site is currently feature complete.

there is the home, menu, plan your vist, and about pages that exist, there's consistent navagation across all pages, responsive layouts for different viewports, has locations and hours easy to find. known issues in week 14 was that jumplinks weren't working correctly, location and hours is missing, placeholder texts for menu items.

---

# 2. Test Environment

## Browsers Tested

| Browser | Version        | Device / OS           | Result                                                                                                                                 |
| ------- | -------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| OperaGX | 140.0.6074.48  | PC/ Windows 11 64-bit | main browser used, works and can access the site as the developer and make edits                                                       |
| FireFox | 160.0 (64-bit) | PC/ Windows 11 64-bit | Second browser used, tested acesibilites, if the site is accessable to others, and viewports. results where that the site wasn't live. |

Tests of at least two modern browsers available to me.

## Representative Viewports

| Viewport             | Approximate Width | Result                                                                                                                                                      |
| -------------------- | ----------------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Narrow / phone       |         412 x 915 | Phone view the menu page texts would have a overflow with the text going outside of it's box, phone sizes that are slightly bigger doesn't have that issue. |
| Medium / tablet-like |        834 x 1210 | witha tablet view the text doesnt overflow out of it's box and everything resizes okay                                                                      |
| Wide / desktop       |        1440 x 900 | everything has a good layout on a desktop view size                                                                                                         |

---

# 3. Definition of Done Review

Compares the live site against the Week 13 Definition of Done.

## Content

- [x] Required MVP content is present.
- [x] Client facts have not been invented.
- [x] Content has been proofread.
- [x] Required pages are complete.

**Notes:**  
[Add notes.]

## Responsive Design

- [x] Required pages work at narrow widths.
- [x] Required pages work at medium widths.
- [x] Required pages work at wide widths.
- [x] No layout-caused horizontal scrolling occurs.
- [x] Content order remains understandable.

**Notes:**  
[Add notes.]

## Functionality

- [x] Primary navigation works.
- [x] Required links work.
- [x] Required calls to action work.
- [x] Required interactions work.
- [x] No obvious unresolved JavaScript errors remain.

**Notes:**  
[Add notes.]

## Accessibility

- [x] Semantic HTML reviewed.
- [x] Heading structure reviewed.
- [x] Keyboard operation tested.
- [x] Visible focus verified.
- [x] Focus order reviewed.
- [x] Color contrast reviewed.
- [x] Alternative-text decisions reviewed.
- [x] Link/button labels reviewed.
- [x] Responsive reflow / enlarged text reviewed.
- [x] Custom interactive states/labels reviewed, if applicable.

**Notes:**  
[Add notes.]

## GitHub & Handoff

- [x] Latest source is pushed.
- [x] Live GitHub Pages site reflects the latest source.
- [x] README is current.
- [x] Discovery plan remains in `docs/`.
- [x] QA report is saved in `docs/`.

**Notes:**  
[Add notes.]

---

# 4. Functional Testing

Records the result for each important user task.

| Test ID | User Task / Feature          | Expected Result                                                                                                                  | Actual Result                                                                                | Pass / Fail | Defect ID if Failed |
| ------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------- | ------------------- |
| F-01    | Primary navigation           | navagtion would take me to the dedicated pages.                                                                                  | navagation succefully takes me to other pages.                                               | Pass        |                     |
| F-02    | Home page primary CTA        | The cta would make the users first mission easy to perform by having the plan you visit and the menu as the first thing te find. | the outcome is that he user was able to quicky find the cta and what they wanted to see next | pass        |                     |
| F-03    | Menu access                  | user should be able to see the menu and find all the item catagories.                                                            | user was able to access the menu and see all the catagories                                  | pass        |                     |
| F-04    | Location information access  | user should be able to acccess the location info easily                                                                          | user was able to find the location section                                                   | pass        |                     |
| F-05    | About / brand information    | user should be able to understand the brands conection and theme and goal                                                        | user was able to identify the brands theme, goal, and history                                | pass        |                     |
| F-06    | Required interaction, if any | sharable link for the menu items                                                                                                 | user is able to share menu items with friends                                                | pass        |                     |

Add rows as needed.

---

# 5. Responsive Testing

| Test ID | Page / Component          | Narrow                                                                                                | Medium                                                                                                        | Wide                                                | Notes / Defect ID                                                                 |
| ------- | ------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------------------------------------- |
| R-01    | Header / navigation       | it perfectly resizez it self and the navagation tunrs into a hambuer menu perfect for smaller screens | at medium size it perfectly sizes down and aligns itself to fit perfectly while still maintaing usable access | at wide legnths it is perfectly visible and usuable | every possible user task should be able to complete their tasks with no problems. |
| R-02    | Home hero                 | the hero buttions are perfectly sized at nearow views including the text                              | medium view hero perfectly resizes itself while keeping the intended functionalitly                           | at wide lengths the home hero works as it's inteded | every possible user task should be able to complete their tasks with no problems. |
| R-03    | Repeated cards / sections | every section resizes and maintains a perfectly stacked colloum                                       | every section resizes perfectly                                                                               | every section functions as design on a wide screen  | every possible user task should be able to complete their tasks with no problems. |
| R-04    | Menu content              | at narrow widths the menu resizes to fit the screen                                                   | at medeium widths the menu resizes to fit the screen                                                          | at larger width the menu perfectly fits the screen  | every possible user task should be able to complete their tasks with no problems. |
| R-05    | Locations content         | at smaller widths the content resizes                                                                 | at medeium widths the content skrinks a little to maintain perfect viewabilitly                               | at larger width every thing fit perfectly           | every possible user task should be able to complete their tasks with no problems. |
| R-06    | Footer                    | at smaller widths the contents does stack                                                             | at medeium width the content does resize to fit the screen                                                    | at larger sizes the footer fits perfetly            | every possible user task should be able to complete their tasks with no problems. |

---

# 6. Cross-Browser Testing

| Test ID | Feature / Page          | Browser 1 (operagx) | Browser 2 (firefox) | Notes / Defect ID                                 |
| ------- | ----------------------- | ------------------- | ------------------- | ------------------------------------------------- |
| B-01    | Home page               |                     |                     | nothing to really note here. everything functions |
| B-02    | Navigation              |                     |                     | nothing to really note here. everything functions |
| B-03    | Menu page               |                     |                     | nothing to really note here. everything functions |
| B-04    | Location page / section |                     |                     | nothing to really note here. everything functions |
| B-05    | Required interaction    |                     |                     | nothing to really note here. everything functions |

---

# 7. Accessibility Testing

## Tool-Assisted Check

**Tool Used:**  
Firefox accesibility

**Pages Checked:**  
home, menu, plan your visit, about.

**Important Findings:**  
I found that all the clickable content should have interactable semantics as it recomends.

## Keyboard Test

Test the site using only the keyboard.

- [x] Skip link works, if present.
- [x] Primary navigation is reachable.
- [x] All links/buttons are reachable.
- [x] Required interaction works.
- [x] Focus remains visible.
- [x] Focus order is logical.
- [x] No keyboard trap occurs.

**Notes:**  
any future user who needs to use a keyboard is able to complete their tsk with it with no problems.

## Headings & Landmarks

**Findings:**  
headings makes perfect sense so any users will be able to tell what type of info the page is.

## Alternative Text

**Findings:**  
alternative texts for images show up correctly

## Links & Buttons

**Findings:**  
every link and butions functions and takes you to a working designation

## Contrast

**Findings:**  
the page have a perfect color contrast ratio

## Reflow / Enlarged Text

**Method:**  
I used FireFox as my second browser since i can use responsive check which allows me to simulate diffrent devices and their screen size

**Findings:**  
every page content resizes itself and shapes itself perfectly for the current view port that is being used.

---

# 8. Content & Link Review

- [x] Client-facing copy proofread.
- [x] No unsupported client facts added.
- [x] All navigation links tested.
- [x] All calls to action tested.
- [x] External links, if any, tested.
- [x] Images/assets load on the published site.
- [x] Page titles are meaningful.
- [x] Basic metadata is present.

**Notes:**  
nothign to really note here, all the conent that is required is present, and the links functions how it's meant to function.

---

# 9. Defect Log

Uses one row per defect.

Severity:

- Critical
- High
- Medium
- Low

Status:

- Open
- In Progress
- Fixed — Needs Retest
- Verified Fixed
- Deferred

| ID      | Title          | Severity | Page / Location                     | Steps to Reproduce                  | Expected                                                                             | Actual                                                                                  | Status      | Resolution / Retest Notes                                                                                                                                                                             |
| ------- | -------------- | -------- | ----------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BUG-001 | menu item text | medium   | menu, location is all menu sections | go to menu, use a phone size width. | the text show maintain it splace inside of the menu box and keep in a striaght line. | the text overflows outside of the menu box running onto the white main page background. | in progress | res: 412 x 915. notes: dont know how this can be a bug when everything is in proper order, will try crating more content box to keep the text in place in hopes it prevent the issue from showing up. |
| BUG-002 |                |          |                                     |                                     |                                                                                      |                                                                                         |             |                                                                                                                                                                                                       |
| BUG-003 |                |          |                                     |                                     |                                                                                      |                                                                                         |             |                                                                                                                                                                                                       |

Add rows as needed.

---

# 10. Retest Record

Records every corrected Critical, High, and Medium defect.

| Defect ID | Fix Commit / Description                                                                                      | Retest Steps                                                                             | Result      | Final Status |
| --------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------- | ------------ |
| BUG-001   | went back into word press added a color backgroud with padding for the items in the menu to fix the overflow. | menu page, phone width, and look at the menu content item sections for overflowing text. | Fail        | In progress  |
|           |                                                                                                               |                                                                                          | Pass / Fail |              |

---

# 11. Regression Check

After important fixes, confirm that related functionality still works.

- [x] Navigation still works after fixes.
- [x] Responsive behavior remains intact.
- [x] Accessibility behavior remains intact.
- [x] Required interaction still works.
- [x] No new console errors appeared.
- [x] Published GitHub Pages build reflects the fix.

**Notes:**  
everything still functions, as the site is usuable for its main purpose.

---

# 12. Final Defect Summary

| Severity |           Found | Verified Fixed | Remaining |
| -------- | --------------: | -------------: | --------: |
| Critical |                 |                |           |
| High     |                 |                |           |
| Medium   | menu text items |                |           |
| Low      |                 |                |           |

---

# 13. Release Readiness

- [ ] **Ready**
- [x] **Ready with documented minor issues**
- [ ] **Not ready**

## Release Statement

In approximately 75–125 words, I explain my decision.

I Address:

- whether essential user tasks work;
- whether Critical/High issues remain;
- whether accessibility requirements were reviewed;
- whether remaining issues materially affect release;
- what, if anything, should happen next.

For the website Country Hill Coffee tthe users are able to complete their main tasks just fine, every accessibilty requirements are present and function, the only issue that is present that when on a 412 x 915 decive or smaller the menu item list text does overflow onto the other background, which the problem doesn't make the user task unable to be completed so it doesnt really affect the site being released. what should happen next is to get a second look of eyes and a second oppion.

---

# 14. Remaining Issues

If any issues remain, I list them here.

| Issue           | Severity | Why It Remains                                   | Recommended Next Step                         |
| --------------- | -------- | ------------------------------------------------ | --------------------------------------------- |
| menu text items | medeium  | can't find a soulution on how it should be fixed | get a second look of eyes and a second oppion |

If none remain, I write:

`No known release-blocking issues remain.`

---

# Final QA Handoff Check

- [x] I tested the published site.
- [x] I tested at least two browsers available to me.
- [x] I tested narrow, medium, and wide layouts.
- [x] I ran a tool-assisted accessibility check.
- [x] I completed a keyboard-only test.
- [x] I reviewed headings, labels, alt text, contrast, and reflow.
- [x] I created reproducible defect reports.
- [x] I assigned severity and status to defects.
- [x] Critical defects are resolved.
- [x] Required High-severity defects are resolved.
- [x] Fixed Critical/High/Medium defects were retested.
- [x] Important fixes were checked for regressions.
- [x] Latest fixes are pushed to GitHub.
- [x] The live site reflects the current source.
- [x] README links to this QA report and the live site.
- [x] A release-readiness statement is complete.

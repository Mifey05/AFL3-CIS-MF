# **<u>Requirements</u>** 

|**Product overview**|**Ciputra Information System (CIS)**|
|---|---|
|**Target date**|Dec 11, 2026|
|**Document status**|DRAFT|
|**Team members**|Michael -<br>Fernandes -|
|**Quick links**|Jira|
|**Designs**|Figma|
|**Loom demo**|-|
|**Work tracker**|-|



## **Objective** 

Ciputra Information System is the one-stop shop for many of the functionalities that a student may need, such as Credit Point. However, there exists 2 different credit point pages, each from the My Information and My Activity menu. This may introduce confusion to the students, especially the newer students. At the same time, a portion of the issue is caused by the amount of items within the My Activity menu. We seek to reduce the redundancy and to optimize the item amount under the My Activity menu. 

## **Success metrics** 

<u>List project goals and the metrics you'll use to judge its success.</u> 

|**Goal**|**Metric**|
|---|---|
|Easier navigation to KP request form|Students can access the KP request form without<br>getting confused with the many items in the menu|
|Removing redundancy of the Credit Point menu|Accessing Credit Point Page is only at My Information<br>dropdown menu|
|Grouping all options in My Activity menu based on<br>their own category|Students are no longer overwhelmed by the amount of<br>options inside My Activity menu|



## **Assumptions** 

List any assumptions you have about your users, technical constraints, or business goals 

|ID<br>Assumption|Evidence|
|---|---|





<!-- Start of picture text -->
1  Redundancy on Credit Point menu My  employee.ciputra.ac.id Dashboard<br>Information and My Activity  My Information<br>Dashboard<br>My Learning<br>My Information<br>My Activity<br>Personal<br>Academic Student Organization<br>Credit Point Survey<br>Library Oweek<br>Finance UC Ventures<br>Examination Card Credit Point<br>Mentoring Event<br>Career Assessment My Final Project<br>Registration Document Graduate Profile<br>2  Too many items appears in My Activity<br>for finding KP request form<br><!-- End of picture text -->

|3|The My Activity menu is bloated with 29|
|---|---|
||ungrouped options, many of which are|
||inaccessible to regular students, creating|
||unnecessary visual clutter and navigation|
||fatigue.|



|My Activity|
|---|
|Survey<br>Oweek|
|Student Organization|
|Credit Point|
|UC Ventures|
|Event|
|My Final Project|
|My Internship|
|Graduate Profile|
|Library|
|Judicium Registration|
|Mentor|
|Competition<br>UKM & CLUB|
|Counseling Appointment|
|Beasiswa Ekonomi Berprestasi|
|Student Assistant|
|Executive Internship &<br>Professional Internship<br>Career Center|
|International Office|
|Student International|
|Certification Program|
|Upload English Proficiency Test<br>Result|
|Request Document|
|Request Status Change|
|Improvement Box|
|Marketing Partner Student|
|Booking|
|Research and Community<br>Development|



## **Milestones** 

Add roadmap link here 

## **<u>Requirements</u>** 

|**Requirement**|**User Story**|**Importance**|**Jira Issue**|**Notes**|
|---|---|---|---|---|
|Grouped Credit<br>Point submenu|As a student, I want My Credit Point<br>and Request Credit Point (the KP<br>request form) grouped under one<br>Credit Point item, so everything<br>about my credit points is in one<br>place.|HIGH||Both items<br>currently sit<br>under My<br>Activity > Credit<br>Point and must<br>move, or the<br>form<br>disappears.|
|Single Credit Point<br>entry point|As a student, I want Credit Point to<br>appear in only one place in the menu,<br>so I don't have to guess which of the<br>two to open.|HIGH||Remove Credit<br>Point from My<br>Activity, keep it<br>in My<br>Information.|
|Fast access to the<br>KP request form|As a student who needs to submit a<br>KP request, I want to reach the form in<br>3 clicks or fewer without scanning a<br>long menu, so I can submit it without<br>getting lost.|HIGH||-|
|Grouped My<br>Activity menu|As a student, I want the 29 My Activity<br>options grouped into clear categories,<br>so I can find what I need without<br>scanning a long flat list.|MEDIUM||-|
|Hide or disable<br>inaccessible items|As a regular student, I don't want menu<br>items I can't use to clutter my menu, so<br>I don't click them and hit an "Invalid<br>Access" error.|MEDIUM||My Final Project<br>shows "Invalid<br>Access".<br>Decision on<br>hide vs. disable<br>is in open<br>questions.|
|Menu follows the<br>user's role|As a student, I want the menu to show<br>only what my role can use, so I see a<br>menu that fits me.|MEDIUM||The system<br>serves different<br>roles (the URL<br>is<br>student.ciputra.<br>ac.id). Needs|



||||the access rules<br>from the CIS<br>team.|
|---|---|---|---|
|Helpful message<br>when access is<br>denied|As a student who lands on a page I'm<br>not eligible for, I want a message that<br>explains why and tells me what to do<br>or where to go, so I'm not stuck.|LOW|Current error is<br>long and only<br>states the<br>requirement|
|Updated user<br>guide|As a new student, I want the user<br>guide to describe the new Credit Point<br>location and the grouped My Activity<br>menu, so I can learn where things are.|LOW|The current<br>guide covers an<br>outdated My<br>Information.<br>Only the Credit<br>Point and My<br>Activity parts<br>are in scope.|



## **Out of Scope** 

List the features discussed which are out of scope or might be revisited in a later release 

- The guide only covers an outdated My Information. Rewriting it for every menu is a large content job. 

- The item type dropdown shows "No results found", possibly a routing problem. It is a functional bug in a different module, not a navigation problem, and needs engineering investigation rather than menu design. 

- A page can only be marked as favorite while on it, and how to use the feature is not obvious. This needs a separate onboarding or tooltip design. 

- Design are only for desktop user 

## **Design** 

<u>Figma</u> 

## **<u>Open questions</u>** 

|**Question**|**Answer**|**Date Answered**|
|---|---|---|
|What are the actual access<br>permissions for different roles?|-|-|
|Will the redesigned navigation<br>eventually support mobile users?|Yes|Dec 13, 2026|




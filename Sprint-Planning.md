# 13 April

Sprint Planning Documentation
Date: April 13, 2026
Project Board: [GitHub Projects - FDND Agency](https://github.com/orgs/fdnd-agency/projects/8/views/3)

1. Client Contact & Delivery Planning
Review rescheduled: A review at the end of this sprint (before the May holidays) has been canceled because it was too short notice for the client.

New planning: We will try to schedule an appointment for the first week after the holidays or at the end of May, possibly on location at the GVB.

Goal: Since the FD&D Agency trajectory is almost coming to an end, the goal is to deliver the project completely bug-free for the final review by the time of that last appointment.

2. Issue Management (GitHub)
Cleaning up the backlog: A critical look was taken at the project board. Many old and redundant issues have now been closed.

The redundant issues specifically assigned to Maxime can also be closed to keep things organized.

3. Discussed Design and Usability Points
Color Usage (Pink Overkill): The current pink color is too dominant (such as areas or borders that are completely pink). We are going to solve this by making more use of the other colors from the style guide, integrating more neutral colors, or using a lighter variant of the pink.

Sub-header space: The sub-header currently takes up way too much space on the screen. This will be made smaller, and elements may be arranged differently.

Dropdown Principles: During the meeting, it was noted that the bug regarding the principles display has actually already been fixed!

4. Sprint Backlog (Soft Launch)
For the upcoming sprint, it was agreed to work on the following list of issues and features:

Bug Fixes:

BUG: Favicons are too big and need to be scaled down.

BUG: Implement color consistency and remove "pink overkill".

BUG: Dropdown principle fix (During the meeting, this appeared to be partly solved already, but will be definitively checked off).

BUG: Login page (Remove header).

New Features / Optimizations:

Hamburger menu: Develop/optimize.

Account page: Develop or improve.

Info page: Set up/finalize.

Sub-header optimization: Space saving and better layout.

Checklist: Work on the display and functionality of this on the page.


# 11 May

## Action Items

- [] Tom: Work on minor style changes (8 points, deadline: next Wednesday).
- [] Tom: Create pull request for header and hamburger menu work.
- [] Miel: Fix pagination bug.
- [] Team: Remove fake content (Google, Rik, FD&D) for the test demo.
- [] Team: Start subheader refinement including breadcrumbs.
- [] Team: Create progress bar component.
- [] Team: Implement audit live progress tracking (backend).
- [] Team: Develop checkbox component for the checklist.
- [] Team: Add authentication checks to the audit tool.
- [] Team: Implement Info page (scheduled for next week).

## Design Review

Presentations: Tom presented new Figma designs for the Home, Info, Partners, and Account pages.

Updates: Components were added to the designs featuring animations and an improved layout structure.

## Feedback

Drop Shadows: May be too heavy; consider replacing them with strokes.

Typography: Too many bold headings; preference for thin/medium weights.

Colors: Consider replacing pure black text with dark purple. Note: The Vervoerregio Amsterdam color palette remains challenging to work with.

General: Joost noted the new design looks calmer and more balanced than the current Vervoerregio Zuid website.

Functionality: Progress bars should distinguish between manual and automated checks. Icons and clearer labeling are needed for percentage displays.

Layout: Cards on the URL page must maintain consistent width; consider adding a sidebar for statistics.

Technical Implementation & Bugs

Header: Hamburger menu is complete and ready for PR.

## Bugs

Pagination: Identified as a likely property/variable issue.

Delete Function: Currently failing due to query issues.

Breadcrumbs: Bug identified that requires a fix.

Priorities: Minor style changes are High Priority; the interface needs to be made pixel-perfect according to the design.

Demo Prep: Disable or hide non-functional features. Remove "A-level" checks from the database and progress bars.

## Sprint Planning

Duration: The team has 5 days for this sprint.

Organization: Issues have been written, and the project board has been cleaned.

Methodology: MoSCoW priorities assigned; Story Points estimated via Planning Poker.

## Key Tasks

Minor style changes (8 points, Must Have).

Subheader refinement and breadcrumbs scheduled.

Audit live progress tracking: Backend is complex, but the structure exists.

Authentication for audit tool (Should Have): Relatively simple as session logic already exists in the frontend.

## Test Preparation

Meeting: Scheduled with Vervoerregio and GVB for next Wednesday in Amsterdam.

Strategy: Focus on "tightening" the interface with high attention to detail. Core functionality must be finalized quickly.

Content: Remove all placeholder/fake content. Consider an "Empty State" design for the dashboard.

Demo Focus: Show only working features—better to disable a feature than show broken functionality.

## Component Development

Progress Bar: Must be isolated into its own reusable component.

Checkboxes: Dedicated component needed for checklist functionality.

UX Improvements: Make entire cards clickable instead of having a separate "Open" button.

Consistency: Maintain uniform card formats across all different pages.
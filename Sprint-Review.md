# 18 February 2026

For the briefing/sprint review we talk to the client about the refactoring of code for the application Toolgankelijk in this issue.

The Sprint review is planned online at 11:30 on Wednesday February 18th.

Roles in the team
- Front End Developer (Miel) also the Team Lead
- Front End Developer (Rick)
- Software Developer (Maskim)

**What information we already have**
- Old repository which we updated
- Team roles
- Epics
- Document of the styleguide

### Questions we have for the client

**General Questions**
- What kind of feedback did you gave to the new design from the previous sprint review?
- What do you expect from us?

**Front End Questions**
- What do the accent colors means in the new design? Where should we place this?
- What Icons do you prefer? There is no pattern in the icons? We put it in a new style guide
- What do you think about the footer in the design?
- Where would you like to have the sort function?
- What should stay in the Hamburger menu?
- Should we add the account page (where you can change profile settings)

This is the updated [style guide](https://www.figma.com/design/AcoAfiRyevwqXLmdBrbxtG/Toolgankelijk?node-id=0-1&t=65ed2eAEs0sukfGO-1).

### Sprint Review Toolgankelijk

**Participants & Introduction**

- **Lisette:** Assistant involved in Toolgankelijk and various other accessibility initiatives.
- **Willeke:** External Project Manager.
- **Context:** Focus on public transport (specifically GVB) and ensuring websites are fully accessible, emphasizing the involvement of people with disabilities.

**Core Motivation: Toolgankelijk**

- The project is driven by the **European Accessibility Act (EAA)** and WCAG legislation implemented in 2025.
- **Goal:** Ensuring digital services are usable for everyone, especially those with disabilities.
- **Inspiration:** The project was inspired by the needs of blind users, following examples set by EBS and Connexxion, which GVB aims to match.

**Project Evolution**

- Under the leadership of Joost and a team of students, the project has developed a tool to audit website accessibility.
- Recent updates include the addition of a back-end system.
- Objective**:** To raise overall awareness regarding accessibility.

**Design & UI Updates**

- The current focus is on aligning the tool with a new corporate identity, as the previous design was not a perfect match.
- A new color palette has been introduced. Note: some initial colors did not meet accessibility standards and have been adjusted.
- A preliminary new design is in place; team members are encouraged to help refine the color implementation.

**Technical & Strategic Direction**

- Progress has been made on the login system.
- The primary focus is currently on the **Transport Region Amsterdam (Vervoerregio Amsterdam)** rather than general public use.
- By **June 2025**, all relevant companies must comply with EAA requirements.
- **Development:** The team is moving towards using **HyGraph** as the database for data retrieval.
- **UX Research:** Ongoing research into icons to ensure they simplify information and make it understandable for everyone.

**Planning**

- Sprint Reviews take place every two weeks.
- **Next Sprint Review:** March 12th at 11:00 AM

## Debriefing

Aangezien wij afgelopen woensdag een Sprint Review hebben gedaan, zijn dit de punten die belangrijk zijn. De Debriefing is vrij laat in de sprint gepland waardoor het verweven wordt met de sprint review. Deze hebben wij op woensdag 18 februari om 11:00 uur online gehad.

### Communicatie
De teamlead zal het contact onderhouden met de opdrachtgever. Dit wordt met de mail gedaan. Tussen de teamleden wordt het contact onderhouden via Teams en door daily-standups te plannen.

### Opdrachtomschrijving & Aanleiding
Een nieuw ontwerp wordt geïmplementeerd voor de Toolgankelijk-website. Daarnaast moeten categorie A richtlijnen niet meer worden getoond aan gebruikers. Parallel hieraan worden technische verbeteringen doorgevoerd: de huidige database moet worden gemigreerd naar een minder limiterend alternatief en het project moet worden geüpgraded naar een nieuwere versie van SvelteKit.

Toolgankelijk is een project wat mondt uit de verplichting van toegankelijkheid op websites wegens de nieuwe wet die trad in 2025 (EAA). Het is speciaal bedoeld voor partners die hun website willen testen binnen de vervoer regio Amsterdam.

### Doelstelling & Oplevering
De doelstelling is om partners te ondersteunen bij het realiseren van een toegankelijke en inclusieve website volgens de WCAG-richtlijnen. Dit door middel van een toegankelijkheidstool waarmee zij verbeterpunten inzichtelijk maken. Het resultaat is een geteste website die de resultaten van de audit tool toont aan gebruikers, met het nieuwe ontwerp en verbeterde technische infrastructuur.

### Vragen & Opmerkingen
Tijdens de review zijn de volgende punten besproken:

Ontwerp: Afgelopen juni is er voor het laatst een sprint review geweest waarbij het nieuwe ontwerp is gepresenteerd. In de maanden dat het project heeft stilgelegen is er niks veranderd qua plannen. Verder zijn wij vrij als studenten om in te vullen hoe we de resultaten van de audit kunnen weergeven.

Iconen: In de styleguide staan geen iconen. Dit is nagevraagd en het blijkt dat hier geen regels voor waren. Wij zullen dus zelf zorgen voor consistentie in het gebruik van iconen.

Het was leuk om kennis te maken, wij kijken er naar uit om met het project te beginnen 😊

# 12 March 2026


The Sprint review is planned online at 11:00 on Thursday March 12th. In this issue we will present our website to the client.

**Agenda**

Maksim: Database is overgezet naar Directus en Datamodel

Rick: Header en Hamburger menu

Miel: Card en Dialog component en Component Library

## Bullet points

- Datamodel + Database
- Header
- Design system
- Dialog component
- User tests on real partners
- New Icons
- Card component

## Questions

- Would a search bar be useful for a user on the partner overview page?
- Would be nice to have user tests on actual partners?
- Why is the dark mode specified with a button?
- Why is there a home button?
- What should be in the hamburger menu?

###  Sprint Review: March 12th

Sprint Review Presentation
Our online sprint review is scheduled for today, Thursday, March 12th at 11:00 AM. During this meeting, we will present the latest progress on the website to you.

Team Update (FDND Agency)
As a quick operational update, we are slightly restructuring our teams. Our Front-end developers will be distributed more evenly across other teams within the FDND agency. This will help us share knowledge and optimize our workflow.

## Development & Features

**Header & Breadcrumbs**
The header is now fully responsive. We've ensured that breadcrumbs are always visible so users can easily keep track of where they are. We have also implemented role-based visibility: users will only be able to see information relevant to their own partner role, ensuring data privacy and a focused experience. The header also includes the toggle for the hamburger menu.

**Hamburger Menu**
This menu houses the main page navigation. Because we noticed users weren't always aware of the Light/Dark mode feature, we've added a clear toggle button for it here. We also made sure to include a dedicated 'Home' button to provide a foolproof way to navigate back to the start.

**Card Component**
We are very pleased with the new design for the Card components, and it has been officially approved! The next step is to fine-tune the colors to ensure they pass strict accessibility contrast checks, and we will be optimizing how these cards are laid out on the actual pages.

**Dialog Component**
The visual design of the dialog (pop-up) component has been fully approved with no requested changes. Our developers are now focusing on connecting the back-end logic to ensure the tool inside the dialog functions perfectly.

**Search & Sort Functionality**
The search function will be highly focused on helping users look up what specific principles or complex rules mean (which is especially helpful for partners after they have run a test). We are also enabling sorting and searching via the URL. Since users are securely locked to their own environment, searching for other partners is intentionally disabled.

## Technical Progress & Next Steps

**Directus Database Migration**
We are currently in the process of migrating our database to Directus. The data is being carefully restructured into a clean, organized data model to ensure future scalability.

**Real-World Testing**
We are looking for practical ways to test the tool with actual users. Our goal is to schedule a testing session with GVB so they can try it out in practice. To make this happen, our immediate focus is on delivering a stable, bug-free version of the tool.

**Towards the "Toolgankelijk" Soft Launch**
Before we proceed with the soft launch, our primary focus will be fully integrating the design system. This means we will be "refactoring" (cleaning up and restructuring) the code to ensure we have a robust, genuinely working tool. Over the next two sprints, you can expect the website's code to be much cleaner and fully aligned with the new design system.

# 10 April 2026

**This sprint review we will discuss about the developments focusing on the Soft Launch of the toolgankelijk application. The meeting will be helt online with the client on Thursday April 9 2026 at 11:00 AM.**

In this meeting we will discuss about testing the tool with the actual client (GVB). So we will testing the tool in real life. Before we want to do this we need to fix the bugs, implent the new design. Make the whole application work.

**The Schedule**

Miel started the meeting by explaining the design system. The application needed a code refactor, and building components was the best approach. He showcased the new features (consistent header, icons, and navigation buttons) and explained how this was built into a working UI library. He also ensured that accessible alt-attributes were added so screen readers can properly read the elements.

Joost presented the updated principles page. He worked on the form and the principles container. The progress bar has been clarified, and a new subheader allows users to easily filter through the principles based on accessibility levels (AA/AAA) and their completion status.

Maksim explained the migration of the database from HyGraph to Directus. The tool is now fully running on Directus, which has drastically improved performance: the processing time dropped from a few minutes to just about one minute per check. Additionally, the previous bug where only 10 URLs were shown has been resolved.

**Feedback from the Client**

Color Usage & Contrast: The clients felt that the heavy use of the transportation region's magenta color is currently too overwhelming (a "pink overkill"). They advised toning it down by using fewer solid color blocks and gradients, and instead leaning towards lighter, "watermark"-style shades to create a calmer visual experience.

Accessibility: The contrast of black text on the magenta background is insufficient. This needs to be changed to white text on magenta to meet proper accessibility standards. Furthermore, the team needs to make sure the exact same hex codes for colors are used consistently across everyone's components.

Functionality & User Feedback: During the database checks, the clients noted that the screen looks static. They requested the return of the loading/progress bar and the text indicator showing exactly which URL is currently being checked. This gives the user necessary reassurance that the tool is actually running.

Spelling: A quick note to double-check spelling across the app (for example, "Partner-overzicht" should be one word without an 's').

Next Steps: Lisette will contact Mark Werkman (Product Owner at GVB) to schedule an on-site visit for the team around the end of May. The goal is to present the tool, conduct a "soft launch," and use the opportunity to ask GVB's in-house UX/accessibility experts targeted questions for further improvements.

# 7 May 2026

This is the last check up before testing the product to the product owner. In this sprint review we have a new member a CMD-student who helps with the design system. We determined that we will do the sprint review agenda in this order

**Agenda**
1. Introduction
2. Tom: Presenting design system
3. Joost: Login/Account page
4. Miel: Dropdown and Subheader
5. Maksim: Checklist and the running Audit
6. Questions

** Questions for the client**
 - Is the register page necessary?
 - What do you think of when running the audit you will receive the results in a dialog which will redirect you to the checklist? (putting the checklist on another location)
 - What is the priority of the bugs in the web application?
 - What do you want on the info page?



The appointment for testing the tool at GVB is scheduled for May 20. This is the final sprint review before we execute the soft launch.

Tom explained the design system, mentioning that atomic design is part of the structure of the component library. The first draft of the homepage was also shown to the client. The client thought this design looked good and felt much calmer. We will continue with this design for the delivery on May 20.

Joost showed the account page, demonstrating how to log out and view your name and email. The client found the login and account pages to be an improvement over the previous version.

Next, Miel showed the subheader, explaining that some elements have been merged. As a result, the breadcrumbs are now in the subheader instead of the header. The client thought it was a good idea to create a sidebar for the principle page.

Maksim demonstrated that the checklist is now functional and that when running an audit, you can see how many URLs are being retrieved. This means the tool is now fully operational.

The progress bar on the overview page needs to look simple: a progress bar showing the total result. When you click on a partner, you can access the detailed data from the client. Here, there are two progress bars for manual and automatic testing.

The client gave feedback that the product does not necessarily have to be finished since the web application is still in a testing phase. The priority lies in refactoring the principle and checklist pages, as they have not yet been refactored. It is a mission to write a good handover including any potential future challenges.

However, it is important to prepare the visit to GVB thoroughly so that the product looks good. To achieve this, we will further develop the new design that Tom explained and avoid creating too many new features due to time constraints.

During our sprint planning next week, we will determine which features are best to implement before May 20. Features that cannot be completed will be placed in the backlog.

There were no questions from Toolgankelijk for FDND Agency.


## Sprint Review: 21 May 2026

This sprint review was held in person at the GVB office in Amsterdam. In this meeting, we presented the latest design system and did a live demo of the tool to the client to get their feedback.

### Agenda

* **Tom:** Presenting the new design system and homepage.
* **Joost & Miel:** Front-end components, Info page, and Homepage code.
* **Maksim:** Back-end, database, and running the live demo.
* **Feedback & Questions.**

---

### Development & Features

**Design System**
Tom explained the new design system. When he joined the project, the old design was inconsistent and had too much heavy magenta (pink). Tom created a blueprint with better colors, clear grids, and more space (padding and margins). This extra space gives the application a much calmer and more professional look. He also redesigned the homepage so users can see the audit progress of all partners (like GVB and EBS) right away, without clicking through too many screens.

**Front-End Components**
Miel and Joost showed how they translated the new design into actual code. They built reusable components, like dialog pop-ups and buttons. Because everything is built as a component, the code is much cleaner. If we need to change a button or add a new partner, we only have to do it in one place. 

**Live Demo & Back-End**
The team tried to do a live demo by adding GVB as a partner and starting an automated audit. Unfortunately, we ran into a few bugs. We were working on an older branch, and there was an issue with the database permissions (admin rights) that blocked us from saving the new audit. 

---

### Feedback from the Client

* **AA vs. AAA Scores:** The client (Marc) noticed a mistake in our dummy data. The screen showed a 50% score for AA and an 80% score for AAA. He explained that this is impossible because the rules build on top of each other. You need to complete AA before you can reach AAA. We need to fix how we show these scores.
* **Loading Indicator:** When we started the audit during the demo, the screen looked frozen. The client requested that we add a clear progress bar or loading spinner (like WeTransfer uses). Users need to know that the tool is actually running the check in the background.
* **Usability vs. Accessibility:** The client reminded us that a 100% accessible website is not always user-friendly. For example, some people turn off animations for accessibility, but a loading animation is actually very helpful. We need to make sure we keep essential animations so the user understands what the system is doing.

---

### Next Steps

Our main focus for the next sprint is to fix the database write-permission bugs so the audit tool works smoothly in the live environment. We will also add a loading bar for the audits and fix the logic for the AA/AAA scores.
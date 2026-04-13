## Sprint Review 1 – 12 Mar 2026

[Back to Scrum Notes](../Index.md) · [Back to Home](../../Home.md)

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
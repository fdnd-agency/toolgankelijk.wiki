## Feedback from Expert – 9 Mar 2026

[Back to Scrum Notes](../Index.md) · [Back to Home](../../Home.md)

On Monday, March 9, Rijk van Zanten, the founder of Directus, visited to talk about how this came to be. During this, he gave us some feedback on our project.

The Epic of this project is the database migration to Directus and applying a new design.

The core functionality of the app is performing an audit so that you can immediately see the result of the automated tests. Why would you want an accessibility tool specifically for the regional public transport authority? What is the specification for this? Pick this up for the sprint review next Thursday.

Also, think more broadly about the usefulness of certain features. When looking at the new design, how important is it to have such a large button for adding a partner if it is rarely used? Delve deeper into the User Experience.

Look at examples such as design systems and a composition library. Here it is important that you start with the smaller elements like icons and buttons and later expand this into actual templates.

This also links to techniques like Atomic Design, where you assemble molecules into atoms (let op: in de originele theorie combineer je atomen tot moleculen, maar dit is de letterlijke vertaling van je tekst). This is a hierarchy of how a template is constructed. When a new design is being drafted, make sure that you start with small elements and not the other way around. Reference is made to Nuxt.JS, which has detailed a design system on Figma.

Potentially looking into other frameworks is also an option. Although SvelteKit is a good framework for a small application like this, other frameworks can be an option as well.

💡 Sources

Atomic Design Methodology - Chapter 2 (Atoms, molecules, organisms, templates, and pages)

Nuxt.ui - https://ui.nuxt.com/
# DCIT323 Lab 7: CSS and Tailwind CSS

The full instructions are in [instructions.md](instructions.md). Start with Setup. Fill in every section below before the deadline, and keep these headings and the `Name:` and `Student ID:` labels as they are.

## Student

Name: Issaka Sa-ad Timbilla

Student ID: 22410530

## What works

The four Study Planner pages have responsive CSS layouts. The landing page includes the required sections, responsive layouts, light/dark color schemes, accessible FAQ disclosures, and the custom timeline. `npm run build`, `npm run lint`, and `npm run check` pass. Lighthouse accessibility audits scored 100 on each page in the tested modes.

## Where I stopped

The current implementation, screenshot captures, and accessibility audits are complete locally. The landing page is an approximation rather than a measured reproduction: no Figma-exported images were supplied. The progress images below are final-state section captures, not screenshots saved after each step/commit. Copilot generated code during this work, so review and rewrite it as needed to meet the lab's individual-work rule. The handwritten reflection and personal pledge signature still need to be completed by the student.

## Responsive pages

Screenshots of `index.html`:

- 375px: ![Home page at 375px](progress/css-responsive-375.png)
- 1280px: ![Home page at 1280px](progress/css-responsive-1280.png)

## Progress

Desktop section captures from the completed landing page. These were not captured or committed incrementally with each step.

- Step 1: ![Navbar final-state capture](progress/step1.png)
- Step 2: ![Hero final-state capture](progress/step2.png)
- Step 3: ![Logos and Bento grid final-state capture](progress/step3.png)
- Step 4: ![Items and feature final-state capture](progress/step4.png)
- Step 5: ![Tabs and testimonials final-state capture](progress/step5.png)
- Step 6: ![Pricing and FAQ final-state capture](progress/step6.png)
- Step 7: ![CTA and footer final-state capture](progress/step7.png)

## Landing page

Full-page screenshots of `landing.html` in light and dark modes:

| Width | Light | Dark |
| --- | --- | --- |
| 375px | ![Landing page light at 375px](progress/landing-375-light.jpg) | ![Landing page dark at 375px](progress/landing-375-dark.jpg) |
| 768px | ![Landing page light at 768px](progress/landing-768-light.jpg) | ![Landing page dark at 768px](progress/landing-768-dark.jpg) |
| 1440px | ![Landing page light at 1440px](progress/landing-1440-light.jpg) | ![Landing page dark at 1440px](progress/landing-1440-dark.jpg) |

## Lighthouse

Accessibility scores from Lighthouse audits. `landing.html` is light / dark.

| Page | Score |
| --- | --- |
| `index.html` | 100 |
| `tasks.html` | 100 |
| `add-task.html` | 100 |
| `about.html` | 100 |
| `landing.html` | 100 / 100 |

## Reflection

Page 1: 

Page 2: 

## Help and tools used

Tools used: Node.js/npm, Tailwind CSS v4, Stylelint, html-validate, Chrome/Playwright for responsive screenshots, Lighthouse for accessibility audits, and Copilot AI assistance in VS Code (including code-generation assistance).

Landing page design reference: [Launch UI – Landing Page Templates & Components](https://www.figma.com/design/e5HEzI74fwTt5HxWlfCSo8/Launch-UI-%E2%80%93-Landing-Page-Templates---Components--Community-?node-id=59-1928) (Figma Community). Figma-exported illustrations and logos were not available for this implementation.

## Plagiarism pledge

I affirm that all work submitted for this course, including assignments, designs and code, is entirely my own. Any external materials, such as images, videos, templates, libraries, or code snippets, will be properly cited. I understand that plagiarism or unauthorised collaboration constitutes academic misconduct and may lead to the failure of the course and further disciplinary action.

Name and date: Issaka Sa-ad Timbilla . 27,December,2026.

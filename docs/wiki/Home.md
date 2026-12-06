# Lantern

**Last updated:** December 5, 2026

Lantern is the design system behind my own products: one shared base of tokens and accessible components, with a theme for each product. It's also where I push on an idea I care about, a system made of glass that responds to a light source.

[Open Lantern in Storybook](https://lanterndesignsystem.netlify.app/)

## The goal

The goal was to create a single design system product that can share a single base, and allow for more shallow customizable themes to create fully customizable looks while keeping a solid foundation, and learnings from one look can flow easily into another. That makes every product faster to build, more consistent and accessible by default.

## How I know it's working

- All three products build on the base.
- A fix made once in the base reaches every product.
- Every theme passes the contrast checks automatically.

## How Lantern is built

- **Tokens first.** Color, type, space, radius and motion are tokens in a shared base. Each theme changes the look, never the structure.
- **Accessible by default.** Interactive components are built on React Aria and checked against WCAG 2.2. Every component page shows its keyboard, screen reader and contrast checks.
- **Mobile and responsive from the start.** Every component can be previewed at phone, tablet and desktop widths, and layouts adapt to the space they're given.
- **Glass that reacts to light.** Glass surfaces pick up a light source you can move, and turn solid when Reduce transparency or Increase contrast is on.
- **Every decision is written down.** 82 decisions so far, each with why it was made and what it replaced.

## What are you looking for?

| You want to see | Go here |
| --- | --- |
| How the glass and light work | [Glass demo](https://lanterndesignsystem.netlify.app/?path=/story/foundations-glass--demo) and the [light and glass rules](Light-and-glass) |
| A theme's color palette | [Colors](https://lanterndesignsystem.netlify.app/?path=/story/foundations-colors--palette). Pick a theme in the toolbar. |
| How a component responds, on any screen | [Button, Try it out](https://lanterndesignsystem.netlify.app/?path=/story/components-button--try-it-out) |
| How a component meets accessibility | [Button, Accessibility](https://lanterndesignsystem.netlify.app/?path=/story/components-button--accessibility) |
| What makes each theme different | [Themes](Themes) |
| How the pieces fit together | [How it fits together](Architecture) |
| Why something was built the way it was | [Decisions](Decisions) |
| Where it's going | [Roadmap](Roadmap) |

## Where Lantern stands

The base, the core components and the plan are built, and every component has its own page in Storybook. Three themes run on the same base today.

## What's next

More components and more themes, added over time, so every new project starts from a working system instead of a blank page.

## Links

| What | Where |
| --- | --- |
| Storybook | [lanterndesignsystem.netlify.app](https://lanterndesignsystem.netlify.app/) |
| Every task | [Issues](https://github.com/sharonlafleur1984/lantern-design-system/issues) |
| Code (private) | [sharonlafleur1984/lantern-code](https://github.com/sharonlafleur1984/lantern-code) |

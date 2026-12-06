# Lantern design system

**Last updated:** October 20, 2026

Lantern is one design system for all of Sharon's products. They share one base of colors, spacing, type and accessible components, and each product gets its own theme on top. [See every component in Storybook](https://lanterndesignsystem.netlify.app/).

## Why Lantern exists

Each of Sharon's products used to define its own colors, spacing and type, so a fix in one never reached the others. The After Graduation prototype alone has 98 hex colors in its CSS.

The bet is that each product can keep its own look while sharing one base. That makes every product faster to build, more consistent and accessible by default.

Lantern works when all three products use the base, a fix to the base reaches every product, and every theme passes the contrast checks automatically.

## The three themes

Each theme is named for a kind of light.

| Theme | Product |
| --- | --- |
| Spotlight | After Graduation |
| Sunrise | Life Hub |
| Fireside | The designer toolkit. It stays dark in the toolkit and has a full light look for other projects ([D62](Decisions)). |

What makes each theme different: [Themes](Themes).

## Where Lantern stands

- **Storybook is live** with 19 component pages and a Settings pattern, all built on React Aria. Four components already use React Aria's names.
- **Button's page is the template** for every component page. It puts the controls above Try it out and adds a side panel with Details and Format ([D65](Decisions)).
- **After Graduation uses Lantern,** [pinned to v0.2.0](https://github.com/sharonlafleur1984/after-graduation/blob/main/package.json). Life Hub doesn't use it yet.
- **Installing gets lighter from v0.4.0.** Apps install a small release file instead of the whole repo.

## What's next for Lantern

The [component page template](https://github.com/sharonlafleur1984/lantern-design-system/milestone/7) is done.

- **Every other component page** comes up to Button's, with that component's bugs fixed in the same pass ([#86](https://github.com/sharonlafleur1984/lantern-design-system/issues/86)).
- **The [light and glass rules](https://github.com/sharonlafleur1984/lantern-design-system/milestone/8)** happen alongside it.
- **The [first new components](https://github.com/sharonlafleur1984/lantern-design-system/milestone/9)** start with the icon set, aiming for Oct 30.

The full order is on the [Roadmap](Roadmap).

## Decisions waiting on Sharon

- **A header for every theme.** A proposal is coming, built from Spotlight's page shell, the Sunrise sky header and the Fireside toolbar.
- **Tag v0.3.0.** The tag was never created. It goes on the commit that bumped the version, so apps can pin to it.

## Where to find everything

| What | Where |
| --- | --- |
| Every component, live | [Storybook](https://lanterndesignsystem.netlify.app/) |
| Why things were decided | [Decisions](Decisions) |
| Where Lantern is going | [Roadmap](Roadmap) |
| Every task | [Issues](https://github.com/sharonlafleur1984/lantern-design-system/issues) |
| Public docs and wiki | [sharonlafleur1984/lantern-design-system](https://github.com/sharonlafleur1984/lantern-design-system) |
| Code (private) | [sharonlafleur1984/lantern-code](https://github.com/sharonlafleur1984/lantern-code) |
| Life Hub's original design (private) | [Figma, Life Hub Library](https://www.figma.com/design/gVTJl0ARMijPyuMpeprg5c/Life-Hub-Library) |

# Overall Goal and Expectations

**Goal:** Our team goal is to build a Stay-In-Touch Reminder and help each other to learn. 

**Expectation:** Our expectation is that we have two short meetings per week. Meetings will be used to discuss our individual progress, answer any questions, and talk about upcoming deadlines.

## Specific Goal

We create a functionally & responsive Web Application that reminds us to stay in touch with other people.

## MVP & Features

### Version 1: (Basic Features)
**Layout:**
- [ ] Sidebar with two Icons: Home, Contacts (always visible)
- [ ] Main View: Home or Contacts depends on User's Icon Click
  - [ ] Home View: shows current queue
  - [ ] Contacts View: shows saved contacts

**User Stories:**
- [ ] can add an element to the queue (Home View)
- [ ] can delete an element from the queue (Home View)
- [ ] can change the order of the queue (Home View)
- [ ] can add a contact (Contact View)
- [ ] can delete a contact (Contact View)
- [ ] can edit a contact (Contact View)
- [ ] can add an element to the queue from a clicked contact (Contact View)
- [ ] can see his/her queue/contacts after reloading the site

### Version 2: (Add Ons)
**Layout:**

**User Stories:**
- [ ] can tag contacts by category (business, personal, etc.)




## Vision

Work together, support one another, and learn from one another to finish our project.

## Team Members


|   Team Member | Responsibilities |
| ------------- | ---------------- |
| niamurrell    | Front End        |
| Bogori        | tba              |
| miku86        | Project Manager  |



## Process

[Build-to-Learn (B2L) Process](https://medium.com/chingu/voyage-build-2-learn-roadmap-ba4e25dda59e)

### Meetings

2 times per week meetings answering these three questions:
* What have I done since the last meeting?
* What am I gonna work on till the next meeting?
* Is there anything blocking my path? (ex. I need to learn x, I don’t understand y)

### GitHub Issues and Project Board

We log issues in GitHub to assign tasks and discuss issues. 
We use Waffle to keep track of the overall project.

## Our Stack

* HTML5
* CSS3: Flexbox / Grid / Bootstrap (if needed)
* JavaScript: React
* Data Storage: localStorage

## Git and GitHub Process

* The PM (@miku86) sets up the intial setup with its folder structure
* We will host the site from the `master` branch
* All contributors' pull requests will be merged into the `dev` branch
* When all of us agree that `dev` is stable and bug-free, the PM (@miku86) will merge the `dev` branch into the `master` branch for publication
* All changes will be done in the contributor's private fork of the project in a feature branch, e.g. `feature/add-sidebar`
* The contributor will then create a pull request from the private fork into the `dev` branch of the main repo *and assign another team member as reviewer*
* The contributor will fix any merge conflicts that may come up while the pull request is waiting to be approved
* One other team member must review and accept the code in order for the pull request to be accepted
* Reviewer checks the code on his/her machine and accepts or declines (with reason)
* If there is a problem or uncertainty, e.g. unsolvable merge conflict, please contact the PM (@miku86)

Summary: `master` -> `dev` -> `own feature/bug`

[In-depth explanation](https://github.com/Chingu-cohorts/voyage-wiki/wiki/ProjSetup-Git-Workflow)

## Coding Standards

### General
* Make your code as human-readable as possible
* Don't write complex code for the sake of "cleverness", we know that you are clever
* After writing your code, go over it line by line and ask yourself, if a beginner could read it

### HTML / CSS
* Large sections are separated with a comment formatted like this: `<!--SECTION NAME, BUILT BY NAME-->`
* Class names are simple and short. Long class names are formatted like this: `<div class="long-class-name"></div>`
* No `<style>` tag in the HTML file
* No scripts in the HTML file
* Id selectors: never for CSS styles, only for the `root` element where the React app lives
* Class selectors: are used for CSS styles and JS ([CSS Selector Specifity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity))
* Styling in React: tbd (CSS files? Inline Styles? CSS-in-JS?)

### JavaScript / React
* Make your code as human-readable as possible
* Only use comments to explain things that are not common practice
* If you use a comment, explain why the code is there, not what it internally does
* If you need a big comment to explain your code, it is probably not that human-readable

* Don't Repeat Yourself (DRY) code as often as possible: in React, create many Components
* Names should be as semantic as possible:
  * DON'T: `const a = 30; // no semantic meaning`
  * DO: `const userAge = 30;`
  * DON'T: `function calc(){...}; // much guesswork`
  * DO: `function calcCelsiusFromFahrenheit(){...};`
* One Function only has one task:
  * DON'T: `function calcSumAndSendSumToServerAndPrintIt(){...}; // one function with three tasks`
  * DO: `function calcSum(){...}; function sendSum(){...}; function printSum(){...};`
  * HINT: if the name of the function could have an `And` in it, review it


[Source](https://github.com/chingu-voyage3/toucans-06/wiki/Code-Standards,-Process,-Visions,-and-Goals)
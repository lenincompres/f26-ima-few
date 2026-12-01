# Week 13 — Memory and Continuity

## Central Question

**What can a webpage remember, carry, or pass along?**

Until now, most of our interactive experiences have started anew whenever we reload the page.

But what if a character remembered a previous encounter?

What if a visitor could return to an unfinished story?

What if an experience remembered someone's preferences, discoveries, or decisions?

Today, we briefly explore how websites can maintain continuity between encounters.

We will also revisit accessibility and present our final-project designs.

---

## What We'll Explore

- Custom HTML elements — recap
- State and persistence
- Local storage
- Saving and retrieving objects
- Passing information through URLs
- Accessibility and inclusive interaction
- Final-project design presentations

---

# 1. Revisiting Custom Elements

Last week, we explored how JavaScript allows us to extend the vocabulary of HTML itself.

By extending `HTMLElement`, we can create our own reusable HTML elements.

Let's revisit a simple example.

In `CharacterElement.js`:

```js
class CharacterElement extends HTMLElement {

  constructor(name) {
    super();

    this.name = name;
    this.visits = 0;
  }

  connectedCallback() {

    this.name ??= this.getAttribute("name");

    const heading = document.createElement("h2");
    heading.textContent = this.name;

    const button = document.createElement("button");
    button.textContent = `Visit ${this.name}`;

    const response = document.createElement("p");
    response.setAttribute("aria-live", "polite");

    button.addEventListener("click", () => {

      this.visits++;

      response.textContent =
        `You have visited ${this.name} ${this.visits} times.`;

    });

    this.replaceChildren(heading, button, response);

  }

}

customElements.define("story-character", CharacterElement);
```

In `index.html`:

```html
<script type="module" src="CharacterElement.js"></script>

<story-character name="Luna"></story-character>

<story-character name="Sol"></story-character>

<story-character name="Terra"></story-character>
```

In `style.css`:

```css
story-character {
  display: block;
  padding: 1rem;
  margin-bottom: 1rem;
  border: 1px solid currentColor;
  border-radius: 0.5rem;
}
```

Each instance maintains its own information and behavior.

Remember:

- `extends HTMLElement` makes our object an HTML element.
- `connectedCallback()` runs when the element becomes connected to the document.
- `this` refers to the particular instance of our custom element.
- `customElements.define()` registers a new HTML tag.
- Custom element names must contain a hyphen.

## Experiment — An Element of Your Own

Return to last week's custom element experiment or create a simple new one.

Your element might represent a character, a collectible object, a room, a creature, or an interactive card.

Give it:

- An attribute that distinguishes one instance from another.
- A property that changes through interaction.
- A native HTML button that triggers that change.

Create at least two instances.

Interact with them independently.

Then reload the page.

**What has been forgotten?**

---

# 2. State and Persistence

The current information maintained by an interactive experience is often called its **state**.

State might include:

- The number of times a character has been visited.
- The objects a visitor has collected.
- The current chapter of a story.
- The answers to a questionnaire.
- A selected language or color theme.
- Whether a particular event has occurred.

Until now, we have mostly stored state in JavaScript variables and objects.

```js
let visits = 0;
```

When the page reloads, the JavaScript runs again and the variable returns to its initial value.

**Persistence** is the ability to preserve information beyond the current execution of a program.

Web browsers provide several mechanisms for storing information.

Today, we will focus on `localStorage`.

---

# 3. Local Storage

The browser provides a built-in object called `localStorage`.

It allows a website to store small amounts of information on the visitor's device.

## Saving Information

```js
localStorage.setItem("visitorName", "Luna");
```

The first argument is a key.

The second argument is the value associated with that key.

## Retrieving Information

```js
const name = localStorage.getItem("visitorName");

console.log(name);
```

Try saving a value, reloading the page, and retrieving it again.

You can also close the page and return to it later.

## Removing Information

```js
localStorage.removeItem("visitorName");
```

To remove all local storage entries belonging to the current origin:

```js
localStorage.clear();
```

Be careful with `clear()`. It removes all entries for that origin, including those created by other parts of your website.

## Useful Methods

| Method | Purpose |
|---|---|
| `setItem(key, value)` | Saves a value |
| `getItem(key)` | Retrieves a value |
| `removeItem(key)` | Removes a saved value |
| `clear()` | Removes all entries for the current origin |

If a key does not exist, `getItem()` returns `null`.

We can provide a default value using the nullish coalescing operator:

```js
const name = localStorage.getItem("visitorName") ?? "Traveler";
```

## Where Is the Information?

Open Chrome Developer Tools.

Navigate to:

**Application → Storage → Local Storage**

Select your website's origin.

You can inspect, modify, and delete the information stored there.

Try changing a value manually and reloading your page.

What happens?

---

# 4. Saving Numbers, Objects, and Arrays

Local storage stores values as strings.

Even if we save a number:

```js
localStorage.setItem("visits", 5);
```

We retrieve a string:

```js
const visits = localStorage.getItem("visits");

console.log(typeof visits);
```

We can convert it back into a number:

```js
const visits = Number(
  localStorage.getItem("visits") ?? 0
);
```

But what if we want to save something more complex?

```js
const visitor = {
  name: "Luna",
  visits: 5,
  inventory: ["key", "letter", "stone"]
};
```

We can use JSON to represent the object as a string.

## Saving an Object

```js
localStorage.setItem(
  "visitor",
  JSON.stringify(visitor)
);
```

## Retrieving an Object

```js
const savedVisitor = JSON.parse(
  localStorage.getItem("visitor")
);

console.log(savedVisitor);
```

We can now access its properties again.

```js
console.log(savedVisitor.name);
console.log(savedVisitor.inventory);
```

Remember:

- `JSON.stringify()` converts JavaScript data into JSON text.
- `JSON.parse()` converts JSON text into JavaScript data.

We encountered JSON previously when retrieving information from APIs.

Here, we are using the same format to preserve information locally.

Note that JSON preserves data, not methods or class inheritance. If we save the properties of a class instance, we may need to create a new instance when restoring them.

---

# 5. An Element That Remembers

Let's return to our custom character element.

Instead of starting the number of visits at zero every time, we can retrieve it from local storage.

Replace:

```js
this.visits = 0;
```

With:

```js
this.storageKey = `story-character-${name}`;

this.visits = Number(
  localStorage.getItem(this.storageKey) ?? 0
);
```

Each character now has its own storage key, provided that its name is unique.

Whenever the visitor interacts with the character, we can save the updated value.

```js
button.addEventListener("click", () => {

  this.visits++;

  localStorage.setItem(
    this.storageKey,
    this.visits
  );

  response.textContent =
    `You have visited ${name} ${this.visits} times.`;

});
```

We should also display the saved information when the element first appears.

```js
response.textContent =
  `You have visited ${name} ${this.visits} times.`;
```

Reload the page.

Visit different characters.

Close the page and return.

What does the experience remember?

## Experiment — A Persistent Encounter

Give your custom element the ability to remember something.

It could remember:

- How many times it has been visited.
- Whether it has been discovered.
- Whether it has been collected.
- A decision made by the visitor.
- A previous answer.
- A level of trust or familiarity.
- A visual preference.

Save that information whenever it changes.

Retrieve it when the element appears again.

Test your experience by reloading the page.

## Forgetting

Should the visitor also be able to reset the experience?

Create a button that allows them to forget their previous encounters.

```js
const reset = document.createElement("button");

reset.textContent = "Forget previous visits";

reset.addEventListener("click", () => {

  localStorage.removeItem(this.storageKey);

  this.visits = 0;

  response.textContent =
    `You have visited ${name} 0 times.`;

});

this.append(reset);
```

**How does remembering change the experience? How does forgetting change it?**

---

# 6. What Should a Website Remember?

Local storage can be useful for creating continuity, but it has limitations.

- Information is stored in the visitor's browser.
- It is not automatically shared between devices.
- It belongs to a particular origin (protocol, hostname, and port).
- Visitors can modify or delete it.
- It may disappear when browser data is cleared.
- It is not a secure place to store passwords or sensitive personal information.

Websites can also use `sessionStorage`, which provides a similar interface but generally lasts only for the current tab's page session.

| Storage | Duration |
|---|---|
| JavaScript variables | Until the page is reloaded or closed |
| `sessionStorage` | Until the tab's page session ends |
| `localStorage` | Across visits, until removed or cleared |

Not everything needs to be remembered.

Consider:

- Does remembering improve the visitor's experience?
- Does the visitor know what is being remembered?
- Can the visitor change or remove that information?
- Should every encounter begin with a clean slate?

Memory is not only a technical capability.

It is also a design decision.

---

# 7. Passing Information Through URLs

*Supplementary exploration.*

Sometimes we want information to travel from one page to another rather than remain stored in the browser.

A URL can contain additional information through a **query string**.

```text
character.html?name=Luna&curiosity=8
```

Everything after the `?` is the query string.

Individual parameters are separated by `&`.

JavaScript provides `URLSearchParams` to read this information.

```js
const params = new URLSearchParams(
  window.location.search
);

const name = params.get("name");
const curiosity = Number(params.get("curiosity") ?? 5);

console.log(name);
console.log(curiosity);
```

We can create links that lead to different versions of the same page.

```html
<a href="character.html?name=Luna">Meet Luna</a>

<a href="character.html?name=Sol">Meet Sol</a>
```

Both links lead to the same HTML file, but the page can respond differently depending on the information in the URL.

We can also construct query strings programmatically.

```js
const params = new URLSearchParams({
  name: "Luna",
  curiosity: 8
});

const url = `character.html?${params.toString()}`;
```

## Storage or URL?

| Approach | Useful For |
|---|---|
| JavaScript variables | Temporary interactions |
| Local storage | Remembering a visitor's previous encounters |
| URL parameters | Passing information between pages or sharing a particular version of an experience |

URL parameters can be particularly useful for branching narratives, search results, character profiles, and personalized pages.

Remember that information in a URL is visible and can be shared. Do not use query strings to transmit sensitive personal information.

---

# 8. Accessibility — Who Can Experience Your Website?

Throughout the semester, we have explored ways to communicate through structure, visual language, interaction, and storytelling.

But an experience may communicate differently depending on how someone encounters it.

A visitor might:

- Navigate using a keyboard rather than a mouse.
- Use a screen reader.
- Have difficulty distinguishing certain colors.
- Increase the browser's text size.
- Be sensitive to animation or flashing content.
- Encounter the website on a small screen.

Accessibility is part of designing an experience, not simply a technical requirement added at the end.

## Four Principles of Accessibility

The Web Content Accessibility Guidelines (WCAG) organize accessibility around four principles.

| Principle | Question |
|---|---|
| Perceivable | Can visitors perceive the information? |
| Operable | Can visitors navigate and interact with it? |
| Understandable | Can visitors understand the information and controls? |
| Robust | Can the experience work with different browsers and assistive technologies? |

These principles are sometimes referred to as POUR.

## Semantic HTML

Use elements that communicate their purpose.

```html
<button type="button">Continue</button>
```

Rather than:

```html
<div onclick="continueStory()">Continue</div>
```

Use headings to communicate structure, links for navigation, buttons for actions, and labels for form inputs.

## Images

Provide meaningful alternative text for informative images.

```html
<img
  src="garden.jpg"
  alt="An abandoned garden surrounded by stone walls."
>
```

For purely decorative images, use an empty alternative text attribute.

```html
<img src="decoration.png" alt="">
```

## Keyboard Navigation and Focus

Every essential interaction should be accessible without a mouse.

Make sure that visitors can see which element currently has focus.

```css
button:focus-visible,
a:focus-visible {
  outline: 3px solid currentColor;
  outline-offset: 4px;
}
```

Avoid removing focus indicators without providing an accessible replacement.

## Color and Contrast

Do not communicate important information through color alone.

For example, a red border might indicate an error, but it should be accompanied by a message or another meaningful indicator.

Check that text has sufficient contrast against its background.

WCAG recommends a minimum contrast ratio of 4.5:1 for most normal-sized text at Level AA.

## Dynamic Content

As we explored last week, JavaScript can change information without navigating to another page.

Use ARIA live regions when meaningful changes need to be announced to assistive technologies.

```html
<p aria-live="polite"></p>
```

For example, our character's response can announce how many times the visitor has encountered it.

## Motion

Consider visitors who prefer reduced motion.

CSS allows us to respond to this preference.

```css
@media (prefers-reduced-motion: reduce) {

  .animated-decoration {
    animation: none;
    transition: none;
  }

}
```

Avoid unnecessary motion, particularly when it interferes with reading or interacting.

---

# Accessibility Experiment — Encounter Your Website Differently

Open your custom element experiment, a previous project, or your final project if you have already started developing it.

## 1. Put Away the Mouse

Navigate using only:

- `Tab`
- `Shift + Tab`
- `Enter`
- `Space`

Can you reach and operate every essential interactive element?

Can you see where the focus is?

## 2. Change Your Perspective

Increase the browser zoom to 200%.

Does the information remain readable?

Can you still navigate and interact with the experience?

Is anything important hidden or cut off?

## 3. Evaluate the Page

Use one of the following tools:

- [WAVE Accessibility Evaluation Tool](https://wave.webaim.org/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- Lighthouse in Chrome Developer Tools

For unpublished or locally hosted websites, use the WAVE browser extension or Lighthouse.

Identify at least one potential accessibility problem.

Can you improve it?

Remember that automated tools can identify certain issues, but they cannot guarantee that an experience is accessible.

**What assumptions did you make about how someone would encounter your website?**

---

# 9. Final Project — Design Presentations

Today, we will present and discuss our final-project designs.

The purpose of this presentation is to communicate your intention, receive feedback, and refine your direction before completing the project.

You are not expected to present a finished website or working prototype.

Your presentation should communicate:

- Concept and intention.
- References and inspirations.
- Intended audience experience.
- Mood board and visual language.
- Sitemap, user flow, wireframes, or storyboard.
- Planned interactions and technical approach.
- Accessibility considerations.
- A realistic project scope.

Choose the materials that best communicate your particular experience.

## During the Presentations

As an audience, consider:

- What is the experience inviting us to discover?
- How do the visual and interactive decisions support its intention?
- Where might a visitor become curious, surprised, or confused?
- Are there opportunities to simplify the experience without losing its intention?
- What assumptions does the design make about its visitors?
- What should the experience remember, if anything?

Offer feedback that helps the designer develop their own intention rather than replacing it with yours.

## After Your Presentation

Identify the most important feedback you received.

Decide what to incorporate, what to reconsider, and what to preserve.

Prioritize the essential experience before adding secondary features.

---

# Field Notes

**What changes when an experience remembers its visitor? What changes when we consider different ways of encountering it?**

Reflect on:

- What information did you choose to preserve?
- How did persistence affect the experience?
- What should remain temporary?
- What accessibility assumptions did you discover?
- What feedback did you receive about your final-project design?
- How will that feedback inform your next steps?

Document your experiments, observations, and design decisions.

---

# Homework — Complete Your Final Project

Next week is our final presentation and critique.

Use the remaining time to develop, test, and refine your experience.

## Development

- [ ] Complete the essential structure and interactions.
- [ ] Refine the visual language and responsive layout.
- [ ] Incorporate relevant feedback from your design presentation.
- [ ] Use the techniques that support your intention.
- [ ] Publish your website.

You do not need to use every technology we explored this semester.

## Testing and Accessibility

- [ ] Test your published website.
- [ ] Test it on different screen sizes.
- [ ] Navigate it using only the keyboard.
- [ ] Check text readability and color contrast.
- [ ] Review image descriptions and semantic HTML.
- [ ] Check that meaningful interactions provide clear feedback.
- [ ] Invite someone to experience your website without explaining how it works.
- [ ] Refine the experience based on your observations.

## Final Presentation

Be prepared to share:

- Your original intention.
- Your completed website.
- How the project evolved from its initial design.
- Important discoveries and challenges.
- What you might explore further.

## Field Notes

Complete your Field Notes for the semester.

Include links to your final-project design presentation and published website.

Reflect on your development as a designer, storyteller, and creative technologist.

---

# Resources

## Custom Elements

- [MDN — Using Custom Elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements)
- [MDN — HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)

## Memory and Persistence

- [MDN — Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
- [MDN — localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [MDN — sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage)
- [MDN — JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)
- [MDN — JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)
- [MDN — URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)

## Accessibility

- [W3C — Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/)
- [W3C — Accessibility Principles](https://www.w3.org/WAI/fundamentals/accessibility-principles/)
- [The A11Y Project — Checklist](https://www.a11yproject.com/checklist/)
- [WAVE Accessibility Evaluation Tool](https://wave.webaim.org/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [WebAIM — Keyboard Accessibility](https://webaim.org/techniques/keyboard/)
- [MDN — ARIA Live Regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions)

---

## Next Week — Final Presentations and Critique

We will encounter, explore, and discuss the experiences we have created.

Our final class will be an opportunity to share not only what we made, but what we discovered through making it.

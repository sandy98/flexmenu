# flexmenu

Menu web component library with built-in flexibility to adapt automatically between desktop (landscape) and mobile (portrait) screens.

**Live Demo & Docs:** [https://sandy98.github.io/flexmenu](https://sandy98.github.io/flexmenu)

---

## Getting Started

Let's begin with a classic example of the flexible menu, demonstrating its capabilities by outlining the navigation structure of the documentation itself. The documentation is organized into sections, each dedicated to a specific component provided by `flexmenu.js`.

### I. Installation

The fastest way to get started with FlexMenu is to include `flexmenu.js` in your HTML file from a CDN:

```html
<script src="https://unpkg.com/@esavoretti/flexmenu" type="module"></script>
```

or via jsDelivr:

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/sandy98/flexmenu/flexmenu.js"></script>
```

You can also install the package locally with npm:

```bash
npm install @esavoretti/flexmenu
```

and include `flexmenu.js` using a relative path:

```html
<script src="path/to/flexmenu.js" type="module"></script>
```

> **Note:** Always include `flexmenu.js` with `type="module"`, as it uses ES module syntax. Loading the script automatically registers all custom elements and also exports their classes (`ColorLabel`, `MenuItem`, `MenuList`, `MenuSeparator`, `MainMenu`, `HamburgerButton`, and `FlexMenu`).

### II. Usage

Here is a typical structure showing `<flex-menu>` as the top-level component, with `<color-label>`, `<menu-item>`, `<menu-list>`, `<menu-separator>`, `<main-menu>`, and `<hamburger-button>` as its building blocks:

```html
<flex-menu bg-color="steelblue" fg-color="aliceblue" sel-color="aqua">
    <menu-item href="#home" use-default-handler>Home</menu-item>
    <menu-list menu-title="Documentation">
        <menu-item href="#getting-started">Getting Started</menu-item>
        <menu-separator></menu-separator>
        <menu-item href="#color-label">Color Label</menu-item>
        <menu-item href="#menu-item">Menu Item</menu-item>
        <menu-item href="#menu-list">Menu List</menu-item>
        <menu-item href="#main-menu">Main Menu</menu-item>
        <menu-item href="#hamburger-button">Hamburger Button</menu-item>
        <menu-item href="#flex-menu">Flexible Menu</menu-item>
    </menu-list>
    <menu-item href="#configuration">Configuration</menu-item>
    <menu-item href="#about">About</menu-item>
</flex-menu>
```

### III. Provided Components

* **`<color-label>`** (`ColorLabel`): Base presentational element using the shared `ColorMixin` styling pipeline.
* **`<menu-item>`** (`MenuItem`): Clickable, navigation-ready menu entry with hover/selected states and custom click events.
* **`<menu-list>`** (`MenuList`) & **`<menu-separator>`** (`MenuSeparator`): Dropdown/submenu container accepting `<menu-item>`, nested `<menu-list>`, and `<menu-separator>` dividers.
* **`<main-menu>`** (`MainMenu`): Orientation-aware `<nav>` container that switches between a horizontal row (landscape) and a vertical column (portrait).
* **`<hamburger-button>`** (`HamburgerButton`): Animated three-bar toggle button shown on portrait viewports.
* **`<flex-menu>`** (`FlexMenu`): Top-level responsive navigation bar combining `<main-menu>` and `<hamburger-button>`.

---

## Global Styling System (`ColorMixin`)

`<color-label>`, `<menu-item>`, `<menu-list>`, `<main-menu>`, `<hamburger-button>`, and `<flex-menu>` all inherit from the internal `ColorMixin`. Setting any of the color attributes or DOM properties below updates the matching CSS custom property on the host element, which automatically cascades across Shadow DOM boundaries to child components (unless overridden on a specific child).

### Color Attributes, Properties & CSS Variables

| HTML Attribute | DOM Property | CSS Variable  | Default Value        | Description                                                    |
| -------------- | ------------ | ------------- | -------------------- | -------------------------------------------------------------- |
| `fg-color`     | `fgColor`    | `--fg-color`  | `aliceblue`          | Foreground / text color (also used for icons and separators).  |
| `bg-color`     | `bgColor`    | `--bg-color`  | `steelblue`          | Default background color.                                      |
| `sel-color`    | `selColor`   | `--sel-color` | `rgb(190, 252, 190)` | Background color applied when the element is selected.         |

### Shared Selection Properties & Methods

Available on `<color-label>` and every other `ColorMixin`-based component:

* **`selected`** *(Boolean)*: Gets or sets the active selection state (reflects the `.selected` class on the host element).
* **`select()`**: Adds the `.selected` class to put the component in the selected state.
* **`unselect()`**: Removes the `.selected` class.
* **`toggleSelected()`**: Toggles the `.selected` class on or off.

---

## Component Reference

### 1. `<color-label>` (`ColorLabel`)

The foundational presentational component of FlexMenu. It renders a centered inline-flex label (`10rem` wide, `max-width: 15rem`, `1.5rem` tall) with smooth color transitions (`0.3s ease`) and non-selectable text. If no content is provided in its slot, it displays its tag name (`COLOR-LABEL`) as fallback text.

It is commonly used for non-navigating branding or logo slots inside `<flex-menu>`, and is also used internally by `<menu-list>` to render its dropdown header.

```html
<color-label fg-color="white" bg-color="#333" sel-color="coral">
    Label Content
</color-label>

<!-- Using <color-label> as a clickable logo inside <flex-menu> -->
<color-label onclick="location.href='#home';">
    <img src="img/fm128.png" height="24" alt="Logo" />
</color-label>
```

Inherits all attributes (`fg-color`, `bg-color`, `sel-color`), properties (`fgColor`, `bgColor`, `selColor`, `selected`), and methods (`select()`, `unselect()`, `toggleSelected()`) from `ColorMixin`.

---

### 2. `<menu-item>` (`MenuItem`)

A clickable navigation entry built on `ColorMixin`. It adds interactive hover/selected visual feedback, optional built-in navigation handling, sibling deselection, and a custom click event that bubbles cleanly across Shadow DOM boundaries.

```html
<!-- Automatic navigation & sibling selection -->
<menu-item href="#gallery" use-default-handler fg-color="yellow">
    Gallery
</menu-item>

<!-- Custom click handling via event listener -->
<menu-item id="custom-item" href="#reports">Reports</menu-item>
<script>
    document.querySelector('#custom-item').addEventListener('menu-item-click', (ev) => {
        const item = ev.detail.target;
        item.unselectSiblings();
        item.select();
        console.log('Clicked:', item.href);
    });
</script>
```

#### Attributes & Properties

In addition to all `ColorMixin` attributes and properties:

| HTML Attribute        | DOM Property        | Type      | Default | Description |
| --------------------- | ------------------- | --------- | ------- | ----------- |
| `href`                | `href`              | `String`  | `'#'`   | Destination URL or hash fragment used for navigation. |
| `use-default-handler` | `useDefaultHandler` | `Boolean` | `false` | When present, clicking automatically unselects sibling `<menu-item>` elements, selects this item, and navigates to `href`. Also auto-selects on connect if `location.href.endsWith(this.href)`. Calling `removeAttribute('use-default-handler')` resets it to `false`. |

#### Methods

* **`defaultHandler(force = false)`**: Runs the built-in selection and navigation logic (unselects siblings, selects itself, and sets `location.href = this.href`). Executes only when `useDefaultHandler` is `true` or `force` is `true`.
* **`unselectSiblings()`**: Finds all `<menu-item>` elements inside `this.parentElement` and calls `unselect()` on every sibling except itself.
* Also inherits `select()`, `unselect()`, and `toggleSelected()` from `ColorMixin`.

#### Custom Events

* **`menu-item-click`** *(`bubbles: true`, `composed: true`)*: Dispatched on every click before `defaultHandler()` runs.

```js
// event.detail structure
{
    target: MenuItem,     // The clicked <menu-item> instance
    type: 'click',
    srcEvent: MouseEvent  // The original native click event
}
```

#### Visual States

* **Hover:** Swaps foreground and background colors (`--bg-color` text on `--fg-color` background) with a `1px dotted` border.
* **Selected:** Displays `--bg-color` text on `--sel-color` background with a `1px dotted` border.
* **Selected + Hover:** Displays `--sel-color` text on `--bg-color` background with a `1px dotted` border.

---

### 3. `<menu-list>` (`MenuList`) & `<menu-separator>` (`MenuSeparator`)

`<menu-list>` is a hover-activated dropdown container built on `ColorMixin`. It renders an internal `<color-label>` trigger with a downward triangle indicator (`▼`) that rotates 180° on hover while revealing its slotted items.

```html
<menu-list menu-title="Docs">
    <menu-item href="#getting-started">Getting Started</menu-item>
    <menu-separator></menu-separator>
    <menu-item href="#color-label">Color Label</menu-item>
    <menu-item href="#menu-item">Menu Item</menu-item>
    <menu-list menu-title="More">
        <menu-item href="#main-menu">Main Menu</menu-item>
        <menu-item href="#hamburger-button">Hamburger Button</menu-item>
    </menu-list>
</menu-list>
```

#### Attributes & Properties

In addition to all `ColorMixin` attributes and properties:

| HTML Attribute | DOM Property | Type     | Default       | Description |
| -------------- | ------------ | -------- | ------------- | ----------- |
| `menu-title`   | `menuTitle`  | `String` | `'MENU-LIST'` | Title shown in the dropdown's trigger label. Updating the attribute or property updates the rendered label immediately. |

#### Methods

* **`showTitle()`**: Synchronizes the internal `<color-label>` text with the current `menuTitle` value.
* Also inherits `select()`, `unselect()`, and `toggleSelected()` from `ColorMixin`.

#### Slotted Children & Responsive Positioning

* **Allowed children:** Only `<menu-item>`, nested `<menu-list>`, and `<menu-separator>` elements are displayed inside the dropdown; any other slotted element is hidden via `::slotted(*)`.
* **Landscape screens:** The dropdown opens directly below the trigger label (`top: 1.5rem; left: 0`).
* **Portrait screens:** The submenu flies out to the right of the trigger label (`top: 0; left: 99%`) so it works cleanly inside a vertical mobile menu.
* A `<menu-separator>` is automatically placed at the top of the dropdown list.

#### `<menu-separator>` (`MenuSeparator`)

`<menu-separator>` is a lightweight custom element extending `HTMLElement` with no custom attributes, methods, or events. When placed inside a `<menu-list>`, it renders as a full-width `1px` horizontal divider colored with `var(--fg-color)` to visually group related menu items.

---

### 4. `<main-menu>` (`MainMenu`)

Extends `MenuList` and provides an orientation-aware `<nav>` container for top-level navigation items. Unlike `<menu-list>`, it renders its slotted children directly without a title header or hover-to-open wrapper.

`<flex-menu>` uses `<main-menu>` internally to host your menu entries, and you can also use `<main-menu>` standalone when you want an orientation-responsive navigation bar without fixed viewport positioning or a hamburger button.

```html
<main-menu bg-color="darkslategray" fg-color="white">
    <menu-item href="#home" use-default-handler>Home</menu-item>
    <menu-list menu-title="Products">
        <menu-item href="#web">Web</menu-item>
        <menu-item href="#mobile">Mobile</menu-item>
    </menu-list>
    <menu-item href="#contact" use-default-handler>Contact</menu-item>
</main-menu>
```

#### Behavior & Responsive Layout

* **Landscape (`@media screen and (orientation: landscape)`):** Arranges children horizontally in a row (`flex-direction: row; align-items: center`).
* **Portrait (default):** Stacks children vertically in a column (`flex-direction: column; width: fit-content`).
* **No title:** `menuTitle` always returns `""`, and setting `menuTitle` or calling `showTitle()` has no effect.
* **Slotted content:** Accepts any top-level elements such as `<color-label>`, `<menu-item>`, and `<menu-list>`.
* Inherits all `ColorMixin` attributes (`fg-color`, `bg-color`, `sel-color`), properties (`fgColor`, `bgColor`, `selColor`, `selected`), and methods (`select()`, `unselect()`, `toggleSelected()`).

---

### 5. `<hamburger-button>` (`HamburgerButton`)

A responsive toggle button built on `ColorMixin`. It renders a fixed top-right `1.5rem × 1.5rem` button (`z-index: 100`) containing three horizontal bars that smoothly animate (`0.3s ease`) into an `×` close icon when opened.

```html
<hamburger-button id="nav-toggle" fg-color="aliceblue" bg-color="steelblue"></hamburger-button>

<script>
    const btn = document.querySelector('#nav-toggle');
    btn.addEventListener('hamburger-toggle', (ev) => {
        console.log('Menu is now:', ev.detail.isOpen ? 'open' : 'closed');
    });
</script>
```

#### Responsive Visibility & Styling

* **Portrait (default):** Visible and pinned to the top-right corner of the viewport (`position: fixed; top: 0; right: 0`).
* **Landscape (`@media screen and (orientation: landscape)`):** Automatically hidden (`display: none`).
* **Colors:** Uses `fg-color` / `--fg-color` for the three animated bars and `bg-color` / `--bg-color` for the button background.
* **Open state:** Managed by the `.open` CSS class on the host element.

#### Properties & Methods

In addition to `ColorMixin` attributes and properties:

* **`isopen`** *(Boolean, read-only)*: Returns `true` when the button is open (has the `.open` class), or `false` otherwise.
* **`toggle()`**: Toggles the open/closed state and dispatches `hamburger-toggle`.
* **`open()`**: Forces the button into the open state and dispatches `hamburger-toggle`.
* **`close()`**: Forces the button into the closed state and dispatches `hamburger-toggle`.
* **`dispatchToggleEvent()`**: Dispatches the `hamburger-toggle` event reflecting the current `isopen` state.

#### Custom Events

* **`hamburger-toggle`** *(`bubbles: true`, `composed: true`)*: Fired whenever the button is clicked or toggled via `toggle()`, `open()`, or `close()`.

```js
// event.detail structure
{
    isOpen: true // Boolean reflecting the new state (button.isopen)
}
```

---

### 6. `<flex-menu>` (`FlexMenu`)

The top-level responsive navigation bar that brings all of FlexMenu's components together. Internally, its Shadow DOM wraps your slotted content inside a `<main-menu>` alongside a `<hamburger-button>`, switching seamlessly between a full-width horizontal bar on landscape screens and a collapsible drawer menu on portrait screens using pure CSS.

```html
<flex-menu id="site-menu" bg-color="seagreen" fg-color="aliceblue" sel-color="aqua">
    <color-label onclick="location.href='#home';">
        <img src="img/fm128.png" height="24" alt="Logo" />
    </color-label>
    <menu-item href="#home" use-default-handler>Home</menu-item>
    <menu-list menu-title="Docs">
        <menu-item href="#getting-started" use-default-handler>Getting Started</menu-item>
        <menu-separator></menu-separator>
        <menu-item href="#flex-menu" use-default-handler>Flexible Menu</menu-item>
    </menu-list>
    <menu-item href="#about" use-default-handler>About</menu-item>
</flex-menu>
```

#### Responsive Behavior

* **Fixed top bar:** Positioned with `position: fixed; top: 0; left: 0; z-index: 50`. Add top spacing (for example `margin-top: 2.5rem`) to your page's main content container so it does not sit under the bar.
* **Landscape (`@media screen and (orientation: landscape)`):** Expands to `width: 100%` and `height: 1.5rem` with `var(--bg-color)` background; `<main-menu>` displays horizontally and `<hamburger-button>` is hidden.
* **Portrait (default):** Displays `<hamburger-button>` in the top-right corner and keeps `<main-menu>` hidden until the button is opened (via `.wrapper:has(hamburger-button.open) main-menu`), revealing the vertical navigation stack at the top-left.

#### Color Cascading

`<flex-menu>` inherits all `ColorMixin` attributes and properties (`fg-color`, `bg-color`, `sel-color`). Setting them on `<flex-menu>` automatically cascades the corresponding CSS custom properties to the internal `<main-menu>`, `<hamburger-button>`, and every slotted child component. Any individual child can still override these colors with its own attributes.

#### Listening to Events & Programmatic Control

Because both `menu-item-click` and `hamburger-toggle` are dispatched with `bubbles: true` and `composed: true`, you can listen for them directly on `<flex-menu>`. You can also access the internal `<hamburger-button>` through `shadowRoot` to close the mobile menu after a navigation click:

```js
const menu = document.querySelector('#site-menu');
const hamburger = menu.shadowRoot.querySelector('hamburger-button');

menu.addEventListener('menu-item-click', (ev) => {
    console.log('Selected:', ev.detail.target.href);
    hamburger?.close(); // Collapse portrait menu after selection
});

menu.addEventListener('hamburger-toggle', (ev) => {
    console.log('Hamburger open:', ev.detail.isOpen);
});
```

---

## Demo

[Live Demo & Documentation Site](https://sandy98.github.io/flexmenu)

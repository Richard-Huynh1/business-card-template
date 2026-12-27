# Name Card Template

A simple, two-sided flippable name card built with HTML, CSS, and vanilla
JavaScript. No build step or dependencies required.

## Project Structure

```text
card-template/
├── index.html      # Card markup (front image, back details, flip button)
├── style.css       # Layout, colors, sizing, and flip transition
├── script.js       # Click handler that flips the card
├── john-doe.webp   # Default front-side image
└── LICENSE
```

## How to Use

1. Open `index.html` in any web browser.
2. Click the **Flip the Card** button to toggle between the front (`#page1`)
   and back (`#page2`) of the card.

## How to Adjust the Template

### 1. Replace the Content (`index.html`)

- **Page title & metadata**: Update `<title>` and the `<meta>` tags
  (`description`, `keywords`, `author`) in the `<head>`.
- **Front image**: Replace `john-doe.webp` with your own image file in the
  project folder, then update the `src` and `alt` attributes inside `#page1`:
  
  ```html
  <div class="page" id="page1">
    <img src="your-photo.webp" alt="Photo of Your Name" />
  </div>
  ```

- **Back details**: Edit the name, designation, and bio inside `#page2`:

  ```html
  <div class="page" id="page2">
    <h2>Name: Your Name</h2>
    <h3>Designation: Your Role</h3>
    <p>A short bio or message.</p>
  </div>
  ```

- **Button text**: Change the text inside `<button id="flip-card">Flip the Card</button>`.

> Keep the IDs `page1`, `page2`, and `flip-card` unchanged unless you also
> update them in `style.css` and `script.js`.

### 2. Customize the Appearance (`style.css`)

| What to change                  | Selector                          | Properties                                                            |
| ------------------------------- | --------------------------------- | --------------------------------------------------------------------- |
| Font family                     | `*`                               | `font-family`                                                         |
| Page background color           | `body`                            | `background-color`                                                    |
| Space between card and button   | `.container`                      | `gap`                                                                 |
| Card dimensions                 | `.card`                           | `width`, `height`                                                     |
| Card corner radius & background | `.page`                           | `border-radius`, `background-color`                                   |
| Flip animation speed            | `.page`                           | `transition: transform 0.5s ease-in-out;`                             |
| Image cropping                  | `#page1 img`                      | `object-fit` (e.g. `cover`, `contain`)                                |
| Back-side text colors & spacing | `#page2`, `#page2 h3`, `#page2 p` | `background`, `color`, `font-size`, `padding`, `line-height`          |
| Button style & hover color      | `#flip-card`, `#flip-card:hover`  | `background`, `background-color`, `color`, `padding`, `border-radius` |

### 3. Adjust the Flip Behavior (`script.js`)

The flip is triggered by clicking `#flip-card` and toggles inline `transform`
styles on `#page1` (`rotateY(-180deg)`) and `#page2` (`rotateY(0deg)`).

- To flip **vertically** instead of horizontally, change `rotateY` to `rotateX`
  in both `script.js` and `#page2` in `style.css`.
- To trigger the flip from a different event (for example, clicking the card
  itself), change the element `addEventListener` is attached to in `script.js`.

## License

See [LICENSE](LICENSE) for details.

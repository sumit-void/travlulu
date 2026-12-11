# Contributing to Travlulu

Thanks for your interest in contributing! Here's how you can help.

## Getting Started

1. Fork the repository
2. Clone your fork locally
3. Open `index.html` in a browser — no build step needed

## Project Philosophy

Travlulu is a **zero-dependency, single-file web app**. All HTML, CSS, and JavaScript lives in one `index.html`. This is intentional — it keeps deployment trivial and the project accessible to beginners.

**Please do not:**
- Split code into separate CSS/JS files
- Add build tools, bundlers, or package managers
- Introduce npm dependencies

## How to Contribute

### Adding a Place

Add a new entry to the `P` array in `index.html`:

```js
{
  id: 62,
  n: "Place Name",
  c: "category",    // park | food | cafe | gallery | museum | bar | shop | experience
  a: "Area Name",
  nb: "Neighborhood",
  p: 1,             // 0=free, 1=budget, 2=moderate, 3=premium
  r: 4.5,
  e: "🎯",
  g: ["#hex1", "#hex2"],
  d: "Short description.",
  t: "Opening hours",
  bt: "Best time to visit",
  tp: ["Tip 1", "Tip 2"],
  co: "Cost details",
  tg: ["tag1", "tag2"],
  rv: [{ t: "Review text", a: "Author", r: 5 }],
  ad: "Full address"
}
```

### Fixing Bugs or Improving UI

1. Create a branch: `git checkout -b fix/description`
2. Make your changes in `index.html`
3. Test on both desktop and mobile viewports
4. Submit a pull request with a clear description

### Reporting Issues

Open an issue with:
- What you expected to happen
- What actually happened
- Browser and device info
- Screenshots if applicable

## Code Style

- Use 2-space indentation
- Keep variable names short in the data array (single letters are fine)
- CSS uses Tailwind utility classes via CDN
- Custom CSS goes in the `<style>` block
- JavaScript goes in the `<script>` block

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

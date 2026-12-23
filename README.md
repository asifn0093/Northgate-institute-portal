# Northgate Institute of Technology Portal

A single-page demo portal for **Northgate Institute of Technology**, used to test the **E-Access** project.
It is one self-contained HTML file with no build step and no dependencies.

**Live demo:** https://asifn0093.github.io/northgate-institute-portal/
**Download:** https://github.com/asifn0093/northgate-institute-portal/archive/refs/heads/main.zip

## Features

- Sticky header with section navigation
- Admissions dates panel (Fall 2027 intake)
- Program listing with filters: Undergraduate, Masters, PhD
- News and notices section
- Sample application form with name and email validation (client-side only, nothing is sent)
- Contact section
- Responsive layout, light and dark mode that follows the OS setting

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Use in E-Access

**Option A: static file (quickest)**

```bash
mkdir -p public/portal
cp index.html public/portal/index.html
```

Open `http://localhost:5173/portal/index.html`.

**Option B: git submodule**

```bash
git submodule add https://github.com/asifn0093/northgate-institute-portal.git public/portal
```

**Option C: embed in a React page**

```jsx
export default function PublicHomepage() {
  return (
    <iframe
      src="/portal/index.html"
      title="Northgate Institute of Technology"
      style={{ width: "100%", height: "100vh", border: 0 }}
    />
  );
}
```

## Connecting real data

The portal uses hard-coded sample content. To connect it to the "Register a university" form:

- Replace the `programs` array in the script with a `fetch` call to your API.
- Use the registered university's name, logo URL, contact email, phone and description in the header, hero and contact sections.
- Replace the form submit handler with a `fetch` POST to your backend.

## Test checklist

- [ ] Page loads without console errors
- [ ] Program filter tabs change the cards
- [ ] Empty or invalid email shows an error
- [ ] Valid submission shows "Application submitted" and adds a row to the list
- [ ] Layout works at mobile width
- [ ] Light and dark mode both render correctly

## License

MIT. See `LICENSE`.

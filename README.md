# The Coffee Corner

A static, multi-page café website built with HTML5 and embedded CSS3 for **The Coffee Corner** — a coffee shop brand founded in 2009 in Faisalabad with locations across Pakistan.

## Pages & Project Structure

```text
The Coffee Corner/
├── index.html      # Home page with welcome banner and section previews
├── menu.html       # Café menu (Hot Coffee, Cold Drinks, Snacks & Desserts)
├── about.html      # Brand story, beliefs, values, and quick-facts table
├── contact.html    # Contact details, locations table, enquiry form, and map
└── README.md       # Project documentation
```

### Page Overview

- **Home (`index.html`)**: Introduces The Coffee Corner with a welcome banner and preview sections linking to the menu, about page, and locations/contact page.
- **Menu (`menu.html`)**: Displays categorized menu tables with item photos, descriptions, and prices in PKR (`Rs.`):
  - **Hot Coffee**: Espresso, Americano, Cappuccino, Latte, Mocha
  - **Cold Drinks**: Iced Latte, Cold Brew, Frappe
  - **Snacks & Desserts**: Chocolate Brownie, Chicken Sandwich, Blueberry Muffin
- **About (`about.html`)**: Shares the café's story since 2009, coffee philosophy, core values (*Quality*, *Community*, *Comfort*), and a quick-facts table (headquarters, 12 locations, opening hours 7:00 AM – 11:00 PM daily).
- **Contact (`contact.html`)**: Provides contact info (`hello@thecoffeecorner.pk`, `+92 300 1234567`), branch details for Faisalabad, Lahore, Karachi, and Islamabad, an interactive HTML5 contact form, and an embedded Google Map for Green Avenue, Faisalabad.

## Features & Styling

- **Zero dependencies**: Built purely with semantic HTML5 and internal CSS (`<style>` in each file) — no frameworks or build steps required.
- **Consistent design system**: Shared header navigation with active-link highlighting, warm espresso/cream color palette (`#3b2214`, `#c98a5b`, `#fcf8f3`, `#f4eae0`), `Georgia` serif headings, and `Arial` body text.
- **Responsive viewport**: Configured with `<meta name="viewport" content="width=device-width, initial-scale=1.0">` on every page.

## Getting Started

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd "The Coffee Corner"
   ```
2. Open `index.html` directly in any modern web browser, or serve the folder locally:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

> **Note:** Menu/banner images and the embedded Google Map in `contact.html` are loaded from external URLs and require an internet connection. The contact form uses standard HTML5 validation (`required`, `type="email"`) and does not currently submit to a backend server.

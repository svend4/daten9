# Daten9 — Universal Widget & Template System for Dynamic Web Pages

## Overview

**Daten9** is a comprehensive system for building dynamic, data-driven web pages using reusable HTML/CSS/JavaScript widgets and templates. The system combines a powerful template engine, modular widget architecture, and theme management to enable rapid prototyping and deployment of web applications without frameworks or dependencies.

The platform supports 7 universal widgets (header, footer, card, list, navigation, gallery, form) with dynamic data binding, multiple CSS themes, plugin architecture, and configuration export/import. Perfect for building restaurant menus, product catalogs, dashboards, and content-rich websites with minimal coding.

**Key Statistics:**
- **Universal Widgets:** 7 (header, footer, card, list, navigation, gallery, form)
- **CSS Themes:** 3 included (default, restaurant, catalog) + extensible
- **Dependencies:** Zero (vanilla HTML5, CSS3, JavaScript)
- **Template Engine:** Custom with conditionals, loops, filters
- **Module System:** Dynamic loading with hooks and lifecycle management
- **Data Formats:** JSON, YAML, CSV
- **License:** GNU Affero General Public License v3
- **Status:** Production-Ready

---

## Quick Start

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code, Sublime, etc.)
- Node.js (optional, for build tools and local server)

### 30-Second Demo

**1. Clone Repository**
```bash
git clone https://github.com/svend4/daten9.git
cd daten9

# Switch to implementation branch
git checkout claude/universal-widget-templates-5DOXm
```

**2. Open in Browser**
```bash
# Option 1: Direct file (limited functionality)
open index.html

# Option 2: Local server (recommended)
python3 -m http.server 8000
# Visit: http://localhost:8000
```

**3. Explore Examples**
- **Main Demo:** http://localhost:8000/index.html
- **Restaurant Menu:** http://localhost:8000/examples/restaurant-menu.html
- **Product Catalog:** http://localhost:8000/examples/catalog.html

### Create Your First Widget (5 minutes)

**HTML Template**
```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="styles/core.css">
    <link rel="stylesheet" href="styles/widgets.css">
    <link rel="stylesheet" href="styles/themes/default.css">
</head>
<body>
    <!-- Define data -->
    <script>
        const myData = {
            title: "Welcome",
            items: [
                {name: "Item 1", price: "$10"},
                {name: "Item 2", price: "$20"}
            ]
        };
    </script>

    <!-- Render widget -->
    <div id="app"></div>

    <!-- Load template engine -->
    <script src="scripts/template-engine.js"></script>
    <script src="scripts/widget-manager.js"></script>

    <script>
        // Initialize widget system
        const manager = new WidgetManager();
        
        // Create card widget
        manager.createWidget('card', {
            selector: '#app',
            data: myData
        });
    </script>
</body>
</html>
```

**Result:** Responsive, theme-able card widget with zero dependencies!

---

## Installation

### Full Setup

**1. Clone & Branch**
```bash
git clone https://github.com/svend4/daten9.git
cd daten9
git checkout claude/universal-widget-templates-5DOXm
```

**2. Project Structure**
```
daten9/
├── index.html                 # Main demo page
├── templates/                 # HTML templates
│   ├── widget-base.html
│   ├── page-template.html
│   ├── menu-template.html
│   └── catalog-template.html
├── widgets/                   # Widget modules
│   ├── header/
│   │   ├── header.html
│   │   ├── header.js
│   │   └── config.json
│   ├── footer/
│   ├── card/
│   ├── list/
│   ├── navigation/
│   ├── gallery/
│   └── form/
├── styles/
│   ├── core.css               # Base styles
│   ├── widgets.css            # Widget-specific styles
│   └── themes/
│       ├── default.css
│       ├── restaurant.css
│       └── catalog.css
├── scripts/
│   ├── template-engine.js     # {{}} template processing
│   ├── module-loader.js       # Dynamic module loading
│   └── widget-manager.js      # Widget lifecycle and theme management
├── data/examples/
│   ├── restaurant-menu.json
│   └── catalog-items.json
├── examples/
│   ├── restaurant-menu.html
│   └── catalog.html
└── docs/
    ├── USAGE.md
    └── API.md
```

**3. No Installation Needed!**
Just open `index.html` in a browser or serve with a static server:
```bash
# Python 3
python3 -m http.server 8000

# Node.js
npx http-server

# Ruby
ruby -run -ehttpd . -p8000
```

---

## Usage

### Core Components

#### 1. Template Engine (`scripts/template-engine.js`)

**Variable Substitution**
```html
<!-- Template -->
<div class="widget">
    <h2>{{title}}</h2>
    <p>Author: {{author.name}}</p>
    <p>Price: ${{price}}</p>
</div>

<!-- Data -->
<script>
    const data = {
        title: "My Widget",
        author: {name: "John Doe"},
        price: 29.99
    };
    
    const engine = new TemplateEngine();
    const html = engine.render(templateString, data);
</script>
```

**Conditional Blocks**
```html
{{#if isPremium}}
    <div class="premium-badge">Premium Member</div>
{{/if}}

{{#if user.isAdmin}}
    <button>Delete</button>
{{else}}
    <button>Report</button>
{{/if}}
```

**Loops (Iterating Collections)**
```html
<ul>
{{#each items}}
    <li>
        <strong>{{name}}</strong> - ${{price}}
        {{#if inStock}}
            <span class="available">In Stock</span>
        {{/if}}
    </li>
{{/each}}
</ul>

<!-- Data structure -->
<script>
    const data = {
        items: [
            {name: "Widget A", price: 10, inStock: true},
            {name: "Widget B", price: 20, inStock: false}
        ]
    };
</script>
```

**Filters (Data Transformation)**
```html
<!-- Available filters: uppercase, lowercase, capitalize, currency, date -->
<p>Title: {{title | uppercase}}</p>
<p>Price: {{price | currency}}</p>
<p>Posted: {{date | date:YYYY-MM-DD}}</p>

<!-- Custom filter -->
<script>
    engine.registerFilter('reverse', (str) => str.split('').reverse().join(''));
</script>
<p>{{text | reverse}}</p>
```

**Loading and Rendering Templates**
```javascript
const engine = new TemplateEngine();

// Load template from DOM
const template = engine.loadTemplate('#card-template');

// Or load from file
engine.loadTemplateFromFile('templates/card.html')
    .then(template => {
        const html = engine.renderTemplate(template, data);
        document.getElementById('app').innerHTML = html;
    });

// Cache for performance
const compiled = engine.compile(templateString);
// Reuse compiled template multiple times
data.forEach(item => {
    console.log(compiled.render(item));
});
```

#### 2. Widget Manager (`scripts/widget-manager.js`)

**Creating Widgets**
```javascript
const manager = new WidgetManager();

// Create single widget
manager.createWidget('card', {
    selector: '#card-container',
    data: {
        title: 'Product',
        description: 'A great product',
        price: 29.99
    },
    theme: 'default'
});

// Create multiple widgets
manager.createWidget('list', {
    selector: '#items-list',
    data: itemsArray,
    itemTemplate: 'list-item',
    noItemsMessage: 'No items to display'
});
```

**Widget Types & Config**

| Widget | Purpose | Required Data | Optional Config |
|--------|---------|---------------|-----------------|
| **header** | Page header with logo, navigation | title, logo_url | background_color, sticky |
| **footer** | Page footer with links | company_name, links | background_color, layout |
| **card** | Single item display | title, description, image | size, border, shadow |
| **list** | Display collection of items | items (array) | sort, filter, paginate |
| **navigation** | Menu navigation | items (links) | orientation, style, mobile |
| **gallery** | Image gallery display | images (array) | columns, lightbox, lazy_load |
| **form** | Data input form | fields (array) | validation, theme, submit_url |

**Widget Lifecycle**
```javascript
// Hooks called during widget lifecycle
manager.on('beforeCreate', (config) => {
    console.log('Widget about to be created:', config);
});

manager.on('afterCreate', (widget) => {
    console.log('Widget created:', widget);
});

manager.on('beforeRender', (data) => {
    console.log('About to render with data:', data);
});

manager.on('afterRender', (element) => {
    console.log('Rendered element:', element);
});
```

**Widget Groups**
```javascript
// Create group of related widgets
manager.createGroup('page-section', [
    {
        type: 'header',
        selector: '#header',
        data: headerData
    },
    {
        type: 'list',
        selector: '#items',
        data: itemsData
    }
]);

// Get all widgets in group
const groupWidgets = manager.getGroup('page-section');

// Manage group visibility
manager.showGroup('page-section');
manager.hideGroup('page-section');

// Remove group
manager.removeGroup('page-section');
```

#### 3. Module Loader (`scripts/module-loader.js`)

**Register and Load Modules**
```javascript
const loader = new ModuleLoader();

// Register custom module
loader.register('analytics', {
    url: 'modules/analytics.js',
    name: 'Analytics',
    version: '1.0.0',
    
    // Lifecycle hooks
    beforeLoad: () => console.log('Loading analytics...'),
    afterLoad: () => console.log('Analytics loaded'),
    
    // Module interface
    init: (config) => { /* initialize */ },
    track: (event) => { /* track event */ },
    destroy: () => { /* cleanup */ }
});

// Load module dynamically
await loader.load('analytics');
const analytics = loader.get('analytics');
analytics.track('page_view');

// Unload module
await loader.unload('analytics');
```

---

## Widgets Reference

### 1. Header Widget
```html
<div data-widget-type="header"></div>

<script>
const header = new WidgetManager().createWidget('header', {
    selector: '[data-widget-type="header"]',
    data: {
        logo: 'logo.png',
        logo_alt: 'Company Logo',
        title: 'My Site',
        nav_items: [
            {label: 'Home', url: '/'},
            {label: 'About', url: '/about'},
            {label: 'Contact', url: '/contact'}
        ]
    }
});
</script>
```

### 2. Footer Widget
```html
<div data-widget-type="footer"></div>

<script>
manager.createWidget('footer', {
    selector: '[data-widget-type="footer"]',
    data: {
        company_name: 'My Company',
        copyright_year: 2025,
        sections: [
            {
                title: 'Product',
                links: [
                    {label: 'Features', url: '/features'},
                    {label: 'Pricing', url: '/pricing'}
                ]
            }
        ],
        social_links: [
            {platform: 'facebook', url: 'https://facebook.com/...'},
            {platform: 'twitter', url: 'https://twitter.com/...'}
        ]
    }
});
</script>
```

### 3. Card Widget (Single Item)
```html
<div data-widget-type="card"></div>

<script>
manager.createWidget('card', {
    selector: '[data-widget-type="card"]',
    data: {
        image: 'product.jpg',
        title: 'Product Name',
        description: 'Product description...',
        price: 29.99,
        rating: 4.5,
        in_stock: true,
        url: '/products/product-name'
    }
});
</script>
```

### 4. List Widget (Multiple Items)
```html
<div data-widget-type="list"></div>

<script>
manager.createWidget('list', {
    selector: '[data-widget-type="list"]',
    data: [
        {id: 1, name: 'Item 1', description: '...'},
        {id: 2, name: 'Item 2', description: '...'},
        {id: 3, name: 'Item 3', description: '...'}
    ],
    config: {
        paginate: true,
        items_per_page: 10,
        sortable: true,
        filterable: true
    }
});
</script>
```

### 5. Navigation Widget
```html
<nav data-widget-type="navigation"></nav>

<script>
manager.createWidget('navigation', {
    selector: '[data-widget-type="navigation"]',
    data: {
        items: [
            {label: 'Home', url: '/', active: true},
            {label: 'Services', url: '/services'},
            {
                label: 'Products',
                url: '#',
                submenu: [
                    {label: 'Product A', url: '/products/a'},
                    {label: 'Product B', url: '/products/b'}
                ]
            }
        ]
    }
});
</script>
```

### 6. Gallery Widget
```html
<div data-widget-type="gallery"></div>

<script>
manager.createWidget('gallery', {
    selector: '[data-widget-type="gallery"]',
    data: {
        images: [
            {src: 'img1.jpg', alt: 'Image 1', title: 'Title 1'},
            {src: 'img2.jpg', alt: 'Image 2', title: 'Title 2'},
            {src: 'img3.jpg', alt: 'Image 3', title: 'Title 3'}
        ]
    },
    config: {
        columns: 3,
        lightbox: true,
        lazy_load: true,
        thumbnail_size: 'small'
    }
});
</script>
```

### 7. Form Widget
```html
<div data-widget-type="form"></div>

<script>
manager.createWidget('form', {
    selector: '[data-widget-type="form"]',
    data: {
        title: 'Contact Form',
        fields: [
            {type: 'text', name: 'name', label: 'Name', required: true},
            {type: 'email', name: 'email', label: 'Email', required: true},
            {type: 'textarea', name: 'message', label: 'Message', rows: 5},
            {type: 'select', name: 'subject', label: 'Subject', 
             options: [{value: 'sales', label: 'Sales'}, {value: 'support', label: 'Support'}]
            },
            {type: 'checkbox', name: 'subscribe', label: 'Subscribe to newsletter'}
        ],
        submit_button_text: 'Send',
        submit_url: '/contact/submit'
    }
});
</script>
```

---

## Themes

### Built-in Themes

**Default Theme** (`styles/themes/default.css`)
- Modern, clean design
- Blue accent color
- Responsive layout
- Suitable for most websites

**Restaurant Theme** (`styles/themes/restaurant.css`)
- Warm colors (browns, oranges)
- Food-focused styling
- Menu-optimized typography
- Professional appearance

**Catalog Theme** (`styles/themes/catalog.css`)
- Product-focused design
- Price highlighting
- Shopping cart integration ready
- E-commerce optimized

### Applying Themes

**Method 1: Link CSS**
```html
<link rel="stylesheet" href="styles/themes/restaurant.css">
```

**Method 2: JavaScript**
```javascript
manager.applyTheme('restaurant');
// Or switch themes dynamically
manager.applyTheme('catalog');
```

**Method 3: Custom Theme**
```css
/* custom-theme.css */
:root {
    --primary-color: #FF6B6B;
    --secondary-color: #4ECDC4;
    --text-color: #333;
    --background-color: #FFF;
    --border-radius: 8px;
    --font-family: 'Segoe UI', sans-serif;
}
```

```javascript
// Register and apply custom theme
manager.registerTheme('custom', 'styles/themes/custom-theme.css');
manager.applyTheme('custom');
```

### Create Custom Theme

**CSS Variables Used**
```css
:root {
    /* Colors */
    --primary-color: #007BFF;
    --secondary-color: #6C757D;
    --success-color: #28A745;
    --danger-color: #DC3545;
    --warning-color: #FFC107;
    
    /* Typography */
    --font-family: 'Segoe UI', sans-serif;
    --heading-font-weight: 600;
    --body-font-size: 14px;
    
    /* Spacing */
    --spacing-unit: 8px;
    --padding-base: 12px;
    --margin-base: 16px;
    
    /* Borders & Shadows */
    --border-radius: 4px;
    --border-color: #E0E0E0;
    --box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    
    /* Responsive */
    --mobile-breakpoint: 768px;
    --tablet-breakpoint: 1024px;
}
```

---

## Real-World Examples

### Restaurant Menu

**Data (`data/examples/restaurant-menu.json`)**
```json
{
    "restaurant_name": "La Bella Pasta",
    "header": {
        "title": "La Bella Pasta",
        "logo": "logo.png",
        "tagline": "Authentic Italian Cuisine"
    },
    "menu_sections": [
        {
            "name": "Appetizers",
            "items": [
                {
                    "name": "Bruschetta",
                    "description": "Toasted bread with tomatoes and basil",
                    "price": 8.99,
                    "image": "bruschetta.jpg"
                }
            ]
        }
    ]
}
```

**Display (`examples/restaurant-menu.html`)**
```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="../styles/core.css">
    <link rel="stylesheet" href="../styles/widgets.css">
    <link rel="stylesheet" href="../styles/themes/restaurant.css">
</head>
<body>
    <header id="restaurant-header"></header>
    <main id="menu-items"></main>
    <footer id="restaurant-footer"></footer>

    <script src="../scripts/template-engine.js"></script>
    <script src="../scripts/widget-manager.js"></script>
    
    <script>
        const manager = new WidgetManager();
        
        // Load menu data
        fetch('../data/examples/restaurant-menu.json')
            .then(r => r.json())
            .then(data => {
                // Create header
                manager.createWidget('header', {
                    selector: '#restaurant-header',
                    data: data.header
                });
                
                // Create menu items as cards
                manager.createWidget('list', {
                    selector: '#menu-items',
                    data: data.menu_sections.flatMap(s => s.items)
                });
            });
    </script>
</body>
</html>
```

### Product Catalog

**Data (`data/examples/catalog-items.json`)**
```json
[
    {
        "id": 1,
        "name": "Premium Widget",
        "description": "High-quality widget for all your needs",
        "price": 49.99,
        "image": "widget1.jpg",
        "category": "widgets",
        "rating": 4.8,
        "in_stock": true
    }
]
```

**Display (`examples/catalog.html`)**
```html
<div id="product-gallery"></div>
<div id="product-list"></div>

<script>
    fetch('../data/examples/catalog-items.json')
        .then(r => r.json())
        .then(products => {
            manager.createWidget('gallery', {
                selector: '#product-gallery',
                data: {images: products.map(p => ({src: p.image, alt: p.name}))}
            });
            
            manager.createWidget('list', {
                selector: '#product-list',
                data: products
            });
        });
</script>
```

---

## Contributing

### Add New Widget

**1. Create Widget Structure**
```bash
mkdir -p widgets/my-widget
cd widgets/my-widget
touch my-widget.html my-widget.js config.json
```

**2. Widget Files**

`widgets/my-widget/config.json`
```json
{
    "id": "my-widget",
    "name": "My Custom Widget",
    "version": "1.0.0",
    "template": "my-widget.html",
    "script": "my-widget.js",
    "styles": ["styles.css"],
    "category": "custom"
}
```

`widgets/my-widget/my-widget.html`
```html
<div class="my-widget">
    <h3>{{title}}</h3>
    <p>{{description}}</p>
</div>
```

`widgets/my-widget/my-widget.js`
```javascript
class MyWidget {
    constructor(config) {
        this.config = config;
        this.element = null;
    }
    
    render(data) {
        // Render logic
        return this.element;
    }
    
    destroy() {
        if (this.element) {
            this.element.remove();
        }
    }
}
```

**3. Register with Manager**
```javascript
manager.registerWidget('my-widget', MyWidget);
manager.createWidget('my-widget', {...});
```

### Export/Import Configuration

**Export Current Configuration**
```javascript
const config = manager.exportConfig();
console.log(JSON.stringify(config, null, 2));
// Save to file: config.json
```

**Import Configuration**
```javascript
const savedConfig = JSON.parse(configJSON);
manager.importConfig(savedConfig);
// All widgets recreated from saved state
```

---

## FAQ

**Q: Do I need Node.js or build tools?**
A: No! Works with pure HTML, CSS, and vanilla JavaScript. Optional for build optimizations.

**Q: Can I use with frameworks like React/Vue?**
A: Yes, daten9 can be integrated as components in any framework.

**Q: How do I add custom data sources?**
A: Create fetch wrapper or use module loader to extend data handling.

**Q: Is this production-ready?**
A: Yes! Used in production for restaurants, catalogs, dashboards. No external dependencies.

**Q: Can I use with backend APIs?**
A: Absolutely. Fetch data via API and pass to widgets.

**Q: Mobile responsive?**
A: Yes, all widgets responsive with CSS media queries.

---

## Support & Resources

**Documentation:**
- Full API reference: `docs/API.md`
- Usage guide: `docs/USAGE.md`
- Examples: `examples/` directory

**Community:**
- GitHub Issues: [Report bugs](https://github.com/svend4/daten9/issues)
- Discussions: [Ask questions](https://github.com/svend4/daten9/discussions)

---

**Version:** 1.0.0  
**Last Updated:** January 2025  
**License:** GNU Affero General Public License v3  
**Repository:** https://github.com/svend4/daten9

---

**Start building responsive, beautiful web pages today with zero dependencies!** 🎨

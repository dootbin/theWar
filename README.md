# The War - 1870 Franco-Prussian War Website

An interactive multimedia web experience dedicated to the Franco-Prussian War of 1870-71. This project features a rich, historically-themed interface with animated elements, an accordion-style navigation menu, and period-appropriate visual design.

## Features

- **Animated Title Effect**: Dynamic text animation with dust puff effects and scaling transitions
- **Accordion Menu Navigation**: Interactive sliding panel menu with preview images and color transitions
- **Client Login System**: Slide-down authentication panel for member and newsletter access
- **Historical Content Sections**: Comprehensive coverage including:
  - Road to War (Pre-war events and timeline)
  - The Armies (French, Prussian, Bavarian forces)
  - The Leaders (Political and military figures)
  - Timeline (Chronological war events)
  - Battle Narratives (Detailed battle accounts)
- **Responsive Visual Design**: Period-appropriate styling with Google Fonts integration

## Tech Stack

- **HTML5** - Semantic markup structure
- **CSS3** - Custom stylesheets for primary layout and level-specific styling
- **JavaScript/jQuery** - Interactive functionality and animations
- **jQuery Plugins**:
  - jQuery Easing 1.3 - Smooth animation easing functions
  - jQuery Transform2D - 2D CSS transform animations
  - Custom Accordion Menu Plugin - Panel sliding navigation
  - War Text Effect - Title animation with dust effects

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/theWar.git
   cd theWar
   ```

2. Open `theWar.html` in a web browser, or serve with a local development server:
   ```bash
   # Using Python
   python -m http.server 8000

   # Using Node.js
   npx serve
   ```

3. Navigate to `http://localhost:8000/theWar.html`

## Usage

- Click the **Client Login** tab to access the member authentication panel
- Use the main navigation tabs to explore different sections:
  - The War, The Depot, Gaming 1870, The Art, The Library
- Click on accordion menu items to expand detailed sub-navigation with historical content
- Hover over menu slices to see color image previews

## Project Structure

```
theWar/
├── theWar.html              # Main HTML page
├── README.md                # Project documentation
├── .gitignore               # Git ignore rules
├── css/
│   ├── 1870primary.css      # Primary stylesheet
│   └── 1870Level2.css       # Secondary level styles
├── images/
│   ├── logo.png             # 1870 logo
│   ├── PrussianGuns.jpg     # Header artillery image
│   ├── Diary01_with_tapedPic.png  # Decorative diary image
│   └── ...                  # Additional historical images
└── js/
    ├── clientLogin.js       # Login panel toggle functionality
    ├── jquery.accordianMenu_bmiles.js  # Accordion menu plugin
    ├── jquery.easing.1.3.js # Easing functions library
    ├── jquery.transform2d.js # 2D transform animations
    └── warTextEffect_bmiles.js # Title animation effects
```

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Internet Explorer 9+ (with HTML5 shim)

## License

Copyright 2015 Jon Cooley. All rights reserved.

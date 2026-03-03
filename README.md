# HCV Hub Demo Website

Executive presentation demo for the HCV (High Conservation Value) AI chatbot.

## Setup Instructions

1. **Add your demo video**: Place your video file in the same folder and name it `hcv-demo.mp4`
   - If your video has a different name or format, update line 113 in `index.html`:
     ```html
     <source src="your-video-name.mp4" type="video/mp4" />
     ```

2. **Open the demo**: Simply open `index.html` in any modern web browser

## Features

- 6-slide presentation format
- Click navigation buttons or use arrow keys
- Touch/swipe support on mobile devices
- Professional design matching your brand colors
- Embedded video player

## Slide Structure

1. **Title & Value Proposition** - Main benefits at a glance
2. **The Challenge** - Problem statement
3. **HCV Report Example** - Sample report structure
4. **AI Knowledge Base** - Review criteria database
5. **Demo Video** - Your chatbot in action
6. **Business Impact** - ROI and benefits

## Customization

- **Colors**: Edit the color scheme in `styles.css` (search for `#B85C5C` to change the primary red color)
- **Content**: Modify text directly in `index.html`
- **Slides**: Add or remove slides by duplicating/deleting `<div class="slide">` sections

## Navigation

- Click left/right arrow buttons
- Use keyboard arrow keys
- Click slide indicators at the bottom
- Swipe on touch devices

## Browser Compatibility

Works on all modern browsers: Chrome, Firefox, Safari, Edge

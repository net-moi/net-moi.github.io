# Moeiini "Moi" Reilly - Academic Portfolio
(Created with Gemini and Claude.ai)
A modern, culturally-responsive academic portfolio website built with Jekyll and hosted on GitHub Pages. This site beautifully blends Pasefika heritage with cutting-edge technology aesthetics.

## 🚀 Features

- **Culturally-Responsive Design**: Colors and aesthetics inspired by Samoan and Native Hawaiian heritage
- **Dark/Light Mode Toggle**: Sophisticated theme switching with localStorage persistence
- **Interactive Animations**: Floating elements, parallax effects, and smooth transitions
- **Mobile Responsive**: Optimized for all device sizes
- **SEO Optimized**: Built-in Jekyll SEO tag support
- **GitHub Pages Ready**: Zero-config deployment to GitHub Pages

## 🛠 Setup Instructions

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/yourusername.github.io.git
   cd yourusername.github.io
   ```

2. **Install Ruby and Bundler**
   - Install Ruby (version 2.7+ recommended)
   - Install Bundler: `gem install bundler`

3. **Install dependencies**
   ```bash
   bundle install
   ```

4. **Run locally**
   ```bash
   bundle exec jekyll serve
   ```
   
   Visit `http://localhost:4000` to see your site.

### GitHub Pages Deployment

1. **Create a new repository** named `yourusername.github.io` (replace with your GitHub username)

2. **Upload these files** to your repository:
   ```
   ├── _config.yml
   ├── _layouts/
   │   └── default.html
   ├── assets/
   │   ├── css/
   │   │   └── main.css
   │   └── js/
   │       └── main.js
   ├── index.html
   ├── Gemfile
   └── README.md
   ```

3. **Configure GitHub Pages**
   - Go to your repository settings
   - Scroll to "Pages" section
   - Set source to "Deploy from a branch"
   - Select "main" branch and "/ (root)" folder
   - Save settings

4. **Update _config.yml**
   - Change `url` to your GitHub Pages URL
   - Update all personal information

Your site will be available at `https://yourusername.github.io`

## 📁 File Structure

```
├── _config.yml           # Site configuration and data
├── _layouts/             
│   └── default.html      # Main layout template
├── assets/
│   ├── css/
│   │   └── main.css      # All styles with Jekyll front matter
│   ├── js/
│   │   └── main.js       # Interactive functionality
│   └── images/           # Store images here
├── index.html            # Homepage content
├── Gemfile               # Ruby dependencies
└── README.md             # This file
```

## 🎨 Customization

### Colors (Pasefika-Inspired Palette)
- **Deep Ocean Blue**: `#00476B` - Primary brand color
- **Volcanic Red**: `#993333` - Accent and energy
- **Lush Green**: `#387E4B` - Growth and sustainability  
- **Warm Sand**: `#F5F0E6` - Background (light mode)
- **Charcoal**: `#282828` - Text and contrast

### Content Updates

1. **Personal Information**: Update `_config.yml` with your details
2. **Research Areas**: Modify the `research_areas` section in `_config.yml`
3. **Education Timeline**: Update `education` array in `_config.yml`
4. **Publications**: Add your publications to the `publications` section
5. **Statistics**: Update the `stats` section with your achievements

### Adding New Sections

Create new sections by:
1. Adding content to `index.html`
2. Adding corresponding styles to `assets/css/main.css`
3. Adding any interactive functionality to `assets/js/main.js`

## 🌊 Design Philosophy

This site embodies the concept of **bridging worlds** - seamlessly blending:
- **Natural elements** (ocean waves, organic shapes) with **scientific precision**
- **Traditional Pasefika wisdom** with **modern computational research**
- **Cultural heritage** with **academic excellence**
- **Accessibility** with **visual sophistication**

## 📱 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Android Chrome)

## 🔧 Troubleshooting

### Common Issues

1. **Site not loading**: Check that GitHub Pages is enabled in repository settings
2. **Styles not loading**: Ensure `assets/css/main.css` has Jekyll front matter (`---` at top)
3. **JavaScript not working**: Check browser console for errors
4. **Local development issues**: Run `bundle update` to update dependencies

### Performance Tips

- Optimize images before uploading
- Use WebP format for better compression
- Keep animations smooth by using CSS transforms
- Test on various devices and browsers

## 📞 Support

For issues or questions:
- Check GitHub Pages documentation
- Review Jekyll documentation
- Open an issue in this repository

## 📄 License

This project is open source. Feel free to use and modify for your own academic portfolio.

---

**Built with 🌊 by Moeiini "Moi" Reilly**  
*Bridging worlds through technology and tradition*

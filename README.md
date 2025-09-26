# Interactive Leaflet Map with R Markdown

This repository contains an R Markdown document that creates an interactive webpage featuring a Leaflet map. The webpage is hosted on GitHub Pages.

## 🌟 Features

- **Interactive Leaflet Map**: Explore various famous locations across the United States
- **Multiple Map Layers**: Switch between OpenStreetMap, CartoDB, and Satellite imagery
- **Custom Markers**: Color-coded markers based on location type
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Mini Map**: Additional navigation aid
- **Real-time Date**: Shows the creation date of the document

## 🗺️ What's Included

The map showcases several iconic American locations:
- Statue of Liberty (New York)
- Golden Gate Bridge (California)
- Mount Rushmore (South Dakota)
- Grand Canyon (Arizona)
- Yellowstone National Park (Wyoming)
- Niagara Falls (New York/Ontario border)

## 🚀 Live Demo

Visit the live webpage: [Interactive Leaflet Map](https://nagbhushanpai.github.io/Minor_Developing_Data_Pzroducts/)

## 🛠️ Technologies Used

- **R Markdown**: Document authoring
- **Leaflet**: Interactive mapping library
- **HTML/CSS**: Web styling
- **GitHub Pages**: Web hosting

## 📋 Prerequisites

To run this locally, you'll need:
- R (version 3.6 or higher)
- RStudio (recommended)
- Required R packages:
  - `leaflet`
  - `htmltools`
  - `rmarkdown`
  - `knitr`

## 🔧 Local Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/NagbhushanPai/Minor_Developing_Data_Pzroducts.git
   ```

2. Open the project in RStudio

3. Install required packages:
   ```r
   install.packages(c("leaflet", "htmltools", "rmarkdown", "knitr"))
   ```

4. Knit the `index.Rmd` file to generate the HTML webpage

## 📁 File Structure

```
Minor_Developing_Data_Pzroducts/
├── index.Rmd          # Main R Markdown document
├── index.html         # Generated HTML file (after knitting)
├── README.md          # Project documentation
└── .gitignore         # Git ignore rules
```

## 🎨 Customization

You can customize the map by:
- Adding new locations to the `locations` data frame
- Changing marker colors and styles
- Adding different base map layers
- Modifying the popup content
- Adjusting the map's initial view and zoom level

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Nagbhushan Pai**
- GitHub: [@NagbhushanPai](https://github.com/NagbhushanPai)

---

*Created on September 26, 2025*

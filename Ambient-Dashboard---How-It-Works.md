The base YAML for the dashboard is `/ui/ui-smartdisplays.yaml`.

## Dashboard Resource Modules

Here is the list of modules that are used for this dashboard:

- `layout-card` handles the overall layout using CSS Grid.
- A modified `swiper-card` handles the slideshow and swipe-able elements. I modified it so that the base DOM element is an `ha-card`, which allows me to style it using `card-mod`.
- `button-card` handles the layouts of each slide within a slideshow or an app.
- `mini-graph-card` handles the graphs in a slide or a tile.
- Mushroom cards are used in the Badge area.

## UI Structure

The home view is the **Slideshow**. It is composed of:
- The **Top Bar** area, which has:
  - The **Start button**, which opens up the **Start Menu**.
  - The **Badges** area has media player controls and Mushroom cards.
  - A clock.
- The **Slides** area, which has the slide show of all the slides.

The **Start Menu** view contains a list of **Apps** that allows users to navigate to.

Each **App** is a view that is composed of:
- The **Top Bar** area, which has a Back button for navigating back to the Slideshow.
- The **Pivot** area, which contains multiple Sections, in which each individually has:
  - A **Header** bar.
  - A content area, which is usually a grid of **Live Tiles**. Live Tiles are shared with the Maximalist Dashboard.

## File Structure

```
│
├─ configuration.yaml - Configuration of Lovelace
├─ lovelace-dashboards.yaml - Configurations of all dashboards
└─ /ui
  ├─ ui-smartdisplays.yaml - Configuration of the Ambient Dashboard
  ├─ /smartdisplays
  │  ├─ /slides - The contents of each slide
  │  ├─ /snippets - A few pieces of repetitive code to help make the code look cleaner
  │  ├─ /views - The contents of each view
  │  │  ├─ home.yaml - The Slideshow view
  │  │  ├─ start.yaml - The Start Menu
  │  │  └─ Other yaml files contain the App views
  │  └─ slides.yaml - The list of all the slides in chronological order
  ├─ /templates
  │  ├─ /button-card
  │  │  ├─ slideshow.yaml
  │  │  └─ live-tiles.yaml
  │  └─ decluttering-card.yaml - Contains the Mini Graph Tile
  └─ /shared - Cards that are shared between all dashboards
     ├─ /cards
     └─ /columns - A collection of cards
```


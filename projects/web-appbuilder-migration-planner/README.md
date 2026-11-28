# Web AppBuilder to Experience Builder Migration Planner

Web AppBuilder is removed in ArcGIS Enterprise 12.0 and stops working in ArcGIS Online in Q2 2027, and no tool converts your apps for you. Count what you have, tick the widgets each app uses, and this planner tells you what each widget becomes, how many days the move takes, and what to do first.

## What it does

- Enter where your apps live (ArcGIS Enterprise version or ArcGIS Online) and how many apps you have by size: simple (1 to 3 widgets), standard (4 to 8), complex (9 or more), plus Configurable Apps, which move to Instant Apps.
- Tick the widget types your apps use, in four groups: same name in Experience Builder, renamed, a tool inside the Map widget, or no equivalent.
- Add what makes the move harder: custom widgets, 3D scenes, other widgets with no equivalent, apps using URL parameters, print templates, and a custom theme.
- Answer five ready checks (inventory run, owners named, on 11.5 or ArcGIS Online, test users lined up, custom widgets listed).
- Get a person-day estimate low to high with weeks for one person and a team of two, a readiness score out of 100 with a verdict (Ready to migrate, Migrate in phases, Scope first), a table showing what each widget becomes, the flags that set the schedule, the two fixes that cut the effort fastest, a five-phase plan sized to your numbers, and a printable checklist.

## The facts behind it

- Web AppBuilder is removed in ArcGIS Enterprise 12.0. 11.5 is the last version that includes it, and Esri recommends upgrading to 11.5 first, because its Experience Builder has Express Mode templates that speed up the rebuild.
- In ArcGIS Online, Web AppBuilder retires in Q2 2027. After that, existing apps stop working and no new apps can be created.
- Configurable Apps retire with Web AppBuilder. Instant Apps is Esri's replacement for them.
- Custom widgets cannot be converted. Each one has to be rewritten on the ArcGIS Maps SDK for JavaScript 4.x, in Developer Edition.
- Widget mappings follow Esri's Web AppBuilder and Experience Builder functionality matrix: Search, Filter, Legend, Print, Query, Draw, Bookmark, Chart, Edit, Basemap Gallery, Coordinates, and Measure keep their names; Attribute Table becomes Table, Layer List becomes Map Layers, Smart Editor becomes Edit, Time Slider becomes Timeline, Splash and About become a Window, Controller becomes the Widget Controller; Home, Zoom Slider, Scalebar, Full Screen, and Extent Navigate become tools in the Map widget; Public Notification has no equivalent and moves to an Instant App, a Map Viewer setting, or custom development.
- Day rates (simple 1.5, standard 3, complex 6, Configurable App 1, custom widget 5, no-equivalent widget 2, renamed widget type 0.5, 3D scene 1, custom theme 2, URL-parameter app 0.5, print template 0.5), readiness weights, and verdict bands are planning rules from practice, not Esri numbers. Widget costs are counted once per widget type, because the rebuild pattern is learned once and reused.

## Sources

- Esri, ArcGIS Enterprise 12: are your web apps ready? (esri.com)
- Esri, Dive into ArcGIS Enterprise 11.5 before you delve into 12 (esri.com)
- Esri, Migration FAQ, ArcGIS Web AppBuilder (doc.arcgis.com)
- Esri Learn, Migrate to ArcGIS Experience Builder (learn.arcgis.com)
- Esri Developer, Migrate a Web AppBuilder app to Experience Builder (developers.arcgis.com)
- Esri Developer, Migrate Web AppBuilder widget to Experience Builder (developers.arcgis.com)

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you type is sent or stored anywhere. Use the Print button for a clean copy of the plan.

## Next step

Email Janaki Gattu at gjanaki360@gmail.com with your app count, your Enterprise version, and how many custom widgets you have, and she will scope the migration with you. Or book a session and bring the inventory: https://www.linkedin.com/in/janaki-gis-enterprise.

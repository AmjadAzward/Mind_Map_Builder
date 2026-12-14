<div align="center">

![Mind Map Builder](assets/banner.svg)

[![Live on Vercel](https://img.shields.io/badge/Live_on-Vercel-101935?style=for-the-badge&logo=vercel&logoColor=white)](https://mind-map-builder-omega.vercel.app/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111)
![SVG](https://img.shields.io/badge/SVG-087F83?style=for-the-badge&logo=svg&logoColor=white)

**Build a mind map in your browser and export it as an image or an editable file.**

[Open the editor](https://mind-map-builder-omega.vercel.app/) · [Create a map](#create-a-map) · [Run locally](#run-locally)

</div>

## Create a map

1. Choose a shape to add it in the center, or drag one from the palette. On smaller screens, tap **+ Shapes**.
2. Select a shape and use the inspector to change its label and colors. On smaller screens, tap **Edit**.
3. Drag a side handle to another shape to connect them. Drag a corner to resize.
4. Drag the background to pan. Use **+** and **−** to zoom or **Fit** to see the whole map.

To group ideas, enable multi-select in **Tools**, select the shapes and choose **Group Selected** in the inspector.

![Product launch map in the desktop editor](assets/editor.png)

## Save and share

| Goal | How to do it |
| --- | --- |
| Continue later | **Save** replaces the previous save. The editor opens on a blank canvas. Use **File → Load saved map** to restore the map in the same browser at the same address. |
| Move between devices or between localhost and Vercel | Export **JSON** and import the file in the other editor. |
| Share an image | Export **PNG** for slides or **SVG** for a graphic that stays sharp when resized. |

## Run locally

Clone the repository and start a static server with Python 3.

```sh
git clone https://github.com/AmjadAzward/Mind_Map_Builder.git
cd Mind_Map_Builder
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [127.0.0.1:8000](http://127.0.0.1:8000/). The editor, styles and JavaScript are in `index.html`. Keep `favicon.svg` beside it. Vercel serves these files directly from the repository root without a build step.

# Blog Card UI Upgrade

A responsive HTML/CSS reconstruction of the **BLOG CARD UI UPGRADE** shown in the supplied 11.03-second video.

## Video UI recreated

### Basic Blog Card
- Laptop/web-design thumbnail
- Category label: Web Design
- Title: 10 Essential Web Design Trends for 2026
- Description about 2026 web design trends
- Date: Apr 16, 2026
- Reading time: 5 min read
- Read More text link

### Premium Blog Card
- Alternative laptop/website thumbnail
- Gradient Web Design category pill and icon
- Same article title with highlighted 2026
- Matching description and metadata
- Gradient Read More pill with circular arrow
- Soft gradient border, layered shadow and hover lift
- Image zoom/rotation and saturation effect on hover

## Code preview
- HTML panel shows the premium card structure.
- CSS panel includes `.premium-card`, hover image transform, image overlay and `.premium-category` gradient styling.

## Run locally
No dependencies or build step required.

```bash
python3 -m http.server 8000
```
Open http://localhost:8000.

## Project structure
```text
blog-card-ui-upgrade/
├── index.html
├── css/
│   └── styles.css
├── images/
│   ├── basic-web-design.jpg
│   └── premium-web-design.jpg
└── README.md
```

## Source fidelity
The video clearly shows the two blog-card layouts and readable fragments of the HTML/CSS panels, including `.blog-card premium-card`, `.blog-image premium-image`, `.blog-content premium-content`, `.premium-category`, `.premium-card:hover .premium-image img`, and gradient/shadow treatments. The project follows those visible structures and styling. The source panels do not expose every original line, so this is a complete runnable reconstruction, not a byte-for-byte extraction. The Read More links are demo anchors; no CMS or article backend is connected.

# Anniversary

*A timeless digital space for celebrating love, preserving memories, and telling your story.*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=plastic&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=plastic&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=plastic&logo=javascript&logoColor=black) ![JSON](https://img.shields.io/badge/JSON-000000?style=plastic&logo=json&logoColor=white)

![Package dependencies](https://img.shields.io/badge/Package%20Dependencies-None-brightgreen?style=plastic) ![Build](https://img.shields.io/badge/Build-Not%20Required-blue?style=plastic) ![Architecture](https://img.shields.io/badge/Architecture-Static-purple?style=plastic)

---

## Overview

Anniversary is a lightweight, customizable website designed to celebrate relationships, commemorate meaningful milestones, and preserve shared memories through an interactive digital experience.

Built with HTML, CSS, and vanilla JavaScript, the project follows a framework-free architecture. No npm, package installation, backend application server, or compilation is required.

## Features

- Dynamic anniversary and relationship duration counter.
- Personalized monthly anniversary letters.
- Interactive relationship timeline.
- Customizable appreciation messages.
- Photo gallery.
- YouTube music integration.
- Animated visual elements.
- Responsive desktop and mobile layouts.
- JSON-based content configuration.
- Static hosting compatibility.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Website structure and content |
| CSS3 | Styling, responsive layouts, and animations |
| Vanilla JavaScript | Dynamic content and interactions |
| JSON | Centralized content configuration |
| YouTube Embed | Music integration |
| Python (optional) | Local development server |

## Project Structure

The following describes the source edition, rather than guaranteeing that all files are available in this public repository.

```text
anniversary/
├── index.html       # Main website
├── style.css        # Styles and animations
├── script.js        # Interactive functionality
├── data.json        # Content configuration
├── README.md        # Project documentation
└── LICENSE          # Source code license
```

## Getting Started

If you have a copy of the source edition, navigate to its directory and start a local HTTP server:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a modern browser. Press `Ctrl + C` to stop the server.

Python is optional and is used only to serve static files during development. It is not an application runtime dependency or backend framework. External media may require internet connectivity.

## Customization

Website content is managed through `data.json`. The following partial configuration uses fictional example values:

```json
{
  "couple": {
    "yourName": "Alex",
    "herName": "Jamie",
    "anniversaryDate": "2025-01-01",
    "anniversaryDisplay": "1 January 2025"
  }
}
```

Additional customizable content includes monthly letters, relationship milestones, appreciation messages, gallery images, YouTube music selection, and closing messages.

## Deployment

The source edition can be deployed to static hosting services such as GitHub Pages, Cloudflare Pages, Vercel, Netlify, or traditional web hosting. No build command or package installation is required.

## Privacy and Security

This public repository is intended to document or distribute only non-personal project material. The original personal website and its private content are maintained separately.

- Use fictional names, example dates, and non-personal demonstration assets in any public source release.
- Never commit passwords, API secrets, or authentication credentials.
- Do not publish private photographs or personal information without consent.
- Remove sensitive metadata from public assets.
- Treat client-side configuration files as publicly accessible.
- Use appropriate server-side access controls for private content.

## License

The original source archive includes an MIT License. Any public source release should include its applicable license file. Personal photographs, letters, and third-party media are not automatically covered by the source code license.

## Author

**Sai Aik Kwan**

Designed, developed, and maintained by Sai Aik Kwan.

Website: [saiaikkwan.com](https://saiaikkwan.com)

---

*Every moment. Every memory. Every milestone.*

Copyright © 2026 Sai Aik Kwan

# Elision Technologies — Live Chat Demo

This is a manager-ready static sample site for testing the JivoChat widget.

## Run locally

Open `index.html` in a browser, or serve this folder with any static web server. The widget is loaded in the `<head>` using the supplied site ID:

```html
<script src="//code.jivosite.com/widget/TmiKWMYej7" async></script>
```

The snippet is placed before `</head>`, matching JivoChat's installation instructions. In a production site, keep the snippet in the shared layout so it appears on every page.

## Demo flow

1. Open the page and select the JivoChat bubble in the bottom-right corner.
2. Ask a common website question to test the first-response experience.
3. Use the simulator link in the page's final section for the reference JivoChat environment.

The sample page intentionally explains the AI-first / human-handoff workflow for stakeholder review. Actual AI routing, agent availability, and response behavior are configured in the JivoChat account rather than in this static page.

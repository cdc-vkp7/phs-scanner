# phs-scanner

The application code is fully self-contained in ***index.html*** and runs fine while accessed from its [Github Pages URL](https://cdc-vkp7.github.io/phs-scanner/) directly and it would also undoubtably run if it was being served by a regular web server, i.e. Internet Information Services (IIS), Apache, nginx or Caddy... I assume it would also run as a Wordpress page, but haven't tested it.

## Sharepoint
### 🔗 LINK
The simplest solution is to just create a link in Sharepoint that opens the Github Pages URL in a new window:

``` html
  <a href="https://cdc-vkp7.github.io/phs-scanner/" target="_blank"/>CDC SDS Chemical & PHS Screening</a>

```
### ⚠️ Direct Embedding Issue
Attempting to embed the ***index.html*** directly into Sharepoint, with (1.9MB) and without (22.4kB) the full JavaScript copied into the HTML did not function as intended.

### 🪟 IFRAME
You can load the application sandboxed inside an &lt;iframe&gt;.download [iframe.html](https://raw.githubusercontent.com/cdc-vkp7/phs-scanner/refs/heads/main/iframe.html) (right-click 'Save Link As…') and use it as a template or embed it directly by uploading it (will open at 100% x 100%).

If you need to embed the application ***within the layout of the page***, you can copy the iframe from the download or [here](https://github.com/cdc-vkp7/phs-scanner/blob/main/iframe.html) and paste it into the layout html at the correct location. That should be all that is necessary, but the height and width are adjustable if the defaults aren't working for some reason.

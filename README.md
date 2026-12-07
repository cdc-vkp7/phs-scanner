# phs-scanner

The application code is fully self-contained in ***index.html*** and runs fine while accessed from its [Github Pages URL](https://cdc-vkp7.github.io/phs-scanner/) directly and it would also undoubtably run if it was being served by a regular web server, i.e. Internet Information Services (IIS), Apache, nginx or Caddy... I assume it would also run as a Wordpress page, but haven't tested it.

## Sharepoint
### 🔗 LINK
The simplest solution is to just create a link in Sharepoint that opens the Github Pages URL in a new window:
Download [href.html](https://raw.githubusercontent.com/cdc-vkp7/phs-scanner/refs/heads/main/href.html) (right-click 'Save Link As…') 

### ⚠️ Direct Embedding Issue
Attempting to embed the ***index.html*** directly into Sharepoint, with (1.9MB) and without (22.4kB) the full JavaScript copied into the HTML did not function as intended.

### ⚠️ IFRAME Issue
Attempting to upload the ***iframe.html*** did not work as intended, the ifrane was blocked by Sharepoint.

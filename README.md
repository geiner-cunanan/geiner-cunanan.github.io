# Portfolio

Personal portfolio of Geiner Cunanan, published with GitHub Pages.

| Folder | Contents |
|---|---|
| `site/` | The published website (`index.html`) and the downloadable CV (`Geiner-Cunanan-CV.pdf`) |
| `cv/` | Source of the CV (`cv.html`); the PDF in `site/` is printed from it |
| `.github/workflows/pages.yml` | Publishes `site/` on every push to `main` |

## Update the CV

Edit `cv/cv.html`, then print it to PDF with Edge:

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --no-pdf-header-footer `
  --print-to-pdf="$PWD\site\Geiner-Cunanan-CV.pdf" "file:///$($PWD.Path -replace '\\','/' -replace ' ','%20')/cv/cv.html"
```

Commit and push; the site updates by itself after about a minute.

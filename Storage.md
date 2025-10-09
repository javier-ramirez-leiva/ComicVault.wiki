# 🗂️ Storage and Library Structure

ComicVault automatically creates and manages additional files from your comics to improve performance and provide fast access to covers and thumbnails.

---

## 🖼️ Generated Files

The following files and folders are generated under your main **Library** directory:

- **Small Covers**  
  Located in: `LIBRARY/covers/small`  
  > Stores small-sized versions of comic covers.  
  > The cover is generated from the **first page by default**, but this behavior is configurable in the app settings.

- **Medium Covers**  
  Located in: `LIBRARY/covers/medium`  
  > Stores medium-sized versions of comic covers, mainly used for **comic detail pages**.

- **Mini Pages**  
  Located in: `LIBRARY/covers/mini`  
  > Contains miniature versions of **all comic pages**.  
  > These are used for thumbnail-based page navigation and can be **disabled** in the settings.  
  > See [Library Settings](https://github.com/javier-ramirez-leiva/ComicVault/wiki/Settings#-library) for more details.

---

## 📚 Library Organization Rules

ComicVault classifies and catalogs comics using a defined **directory hierarchy** and **naming conventions**.

### 📁 Folder Structure

The standard folder structure is `PUBLISHER/SERIES/COMIC.cbr`:
- **Publisher:** Usually `marvel`, `dc`, or `other-comics`  
- **Series:** The comic series folder (e.g. *Absolute Batman*)  
- **Comic:** The actual comic file (`.cbr`, `.cbz`, `.pdf`, etc.)

> 🧩 If you manually add comics to your library, please follow this structure.  
> It ensures that ComicVault correctly classifies and indexes your files during scans.  
> Comics downloaded through ComicVault automatically respect this structure.

---

### 🔢 Issue Order and Metadata

Inside a comic series, each comic should include a **metadata attribute** named `issue`, which determines its reading order.

#### Recommended Naming Convention
```
Comic #1.cbr
Comic #2.cbr
```

- ComicVault automatically detects issue numbers from filenames that follow this convention.  
- If the convention is not detected, issues are ordered **alphabetically** or by the **latest issue number available**.

> ⚙️ You can manually change the reading order from the **Series Details Page** within the app.

---

💡 **Tip:** Following these conventions helps ComicVault keep your library well-organized and ensures a smooth experience when browsing or reading your comics.

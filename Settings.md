# ⚙️ Initial Configuration

Before using **ComicVault** for the first time, there are a few **mandatory settings** that must be configured.  
These ensure that your library, downloads, and integrations work properly.

---

## 📚 Library

Choose a valid **path to store your comics**.

> ⚠️ **Disclaimer:** ComicVault will automatically create additional files for covers, thumbnail pages, and metadata.  
> For more information, see the [Storage](https://github.com/javier-ramirez-leiva/ComicVault/wiki/Storage) page.

You can also configure:
- **Archive file management:** handle `.zip`, `.cbz`, or `.rar` files that contain comic pages.
- **Thumbnail generation:** automatically create thumbnails for easier browsing.

---

## 🖥️ User Interface (UI)

ComicVault features a **modern, responsive web interface** optimized for **mobile, tablet, and desktop** devices.

- The interface uses **infinite scrolling** instead of pagination — more comics load automatically as you reach the bottom of the page.
- Ensure that the **page ratio** between your comic provider and ComicVault is set appropriately for your device type (mobile, tablet, or desktop) so that images display correctly.

---

## 💬 Slack Integration

ComicVault can send **Slack notifications** for key events, such as:
- A comic being added
- An error during download
- Library scan completion

To enable this feature:
- Provide your **Slack Webhook URL** in the configuration.
- Notifications will include direct links to the related comic or event within ComicVault.

---

## 🌐 Comic Providers

ComicVault uses a **relative URL system** for comic providers.  
If a provider’s URL changes over time, simply update it in the configuration — ComicVault will automatically re-associate existing comics and searches to the new address.

This ensures that your library remains functional even if source domains change.

---

## 📥 JDownloader Integration

Some comic providers offer **alternative download methods** (e.g., Mega, Terabox).  
ComicVault integrates with **JDownloader** to manage these downloads efficiently.

### Configuration Steps

1. **FolderWatch Setup**  
   Configure ComicVault to drop `.crawljob` files into JDownloader’s `folderwatch` directory.  
   Make sure the path accounts for container volume mappings if you are using Docker.  
   > 🔗 For more information, see [JDownloader FolderWatch Documentation](https://support.jdownloader.org/fr/knowledgebase/article/folder-watch-basic-usage)

2. **Output Folder Setup**  
   Define the output directory where JDownloader saves completed downloads.  
   This path must match your **ComicVault library root** (from JDownloader’s perspective) so that ComicVault can automatically import the comics once downloaded.


### 🐳 Docker Integration Example

When using ComicVault together with **JDownloader** (for alternative download management), you need to configure proper **volume mappings** between both containers.

This setup allows ComicVault to:
- Drop `.crawljob` files into JDownloader’s *folderwatch* directory  
- Detect completed downloads in the library’s root folder for automatic import

```yaml
services:
  getcomics_backend:
    container_name: comicVault-backend
    image: javierramirezleiva/comicvault
    volumes:
      - /path/to/comics:/comics
      - /path/to/jdownloader/config/folderwatch:/crawljobs

  jdownloader:
    image: jlesage/jdownloader-2
    volumes:
      - /path/to/jdownloader/config:/config
      - /path/to/comics:/output
```

This setup allows ComicVault to:
- Drop `.crawljob` files into JDownloader’s *folderwatch* directory  
- Detect completed downloads in the library’s root folder for automatic import

> With this configuration, inside ComicVault the **JDownloader output path** to use is `/output`

### Disclaimer

> ⚠️ **Note:** ComicVault only **adds jobs** to the JDownloader queue and **tracks download progress** when possible.  
> In some cases, tracking may be lost.  
> If that happens but the download completed successfully, simply run a **library scan** — ComicVault will detect and import the comic with its metadata.

---

## 🧠 Advanced Settings

The **Advanced** section allows you to:
- Track the **currently deployed version** of ComicVault
- Monitor **background jobs** and **system logs**

Use this area for debugging or verifying that your system and connectors are running correctly.

---
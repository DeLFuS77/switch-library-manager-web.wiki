- **Unraid, installed from the Apps tab:** Docker tab > Check for Updates > update.
- **Created with `docker run`** (on Unraid also when the template could not be saved, which shows "Configuration not
  found" when updating): download the new image and create the container again with the same folders. Your settings,
  keys, covers and caches stay, because they are in the data folder. The app shows these commands with your folders
  already filled in under **How to update** (from the update notice or Settings).

```bash
docker pull delfus77/switch-library-manager-web:latest && docker stop switch-library-manager-web && docker rm switch-library-manager-web
```

  Then run your `docker run` command again.
- **Windows, macOS, Linux:** stop the app, replace the file with the new version and start it.

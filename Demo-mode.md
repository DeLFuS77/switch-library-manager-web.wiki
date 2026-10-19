To look around without any games, start the app with the environment variable `SLM_DEMO=true`. It shows a made-up
library (invented titles and generated covers), does not read your folders or download anything, and refuses every
change:

```bash
docker run --rm -p 3000:3000 -e SLM_DEMO=true delfus77/switch-library-manager-web
```

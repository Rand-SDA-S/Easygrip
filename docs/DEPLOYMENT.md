# Website deployment

[Back to README](../README.md)

1. Extract the repository ZIP.
2. Create a repository on GitHub and upload all files and folders to its root, including `.nojekyll`.
3. Open **Settings → Pages** and select **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Open the URL shown by GitHub Pages after deployment completes.

Local preview: open `index.html` or run `python3 -m http.server 8000` from the repository root and visit `http://localhost:8000`.

No build step is required. Keep image and STL paths relative. Verify navigation, mobile layout, images and downloads after deployment. GitHub repository README rendering is separate from the published website.

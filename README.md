# Treatment Matcher (Static Website)

This project includes a fully static website that recommends one treatment from multiple condition/risk inputs using weighted scoring.

Main file:
- `test_website.html`

## Run Locally (No Backend)

Open directly in your browser:

```bash
cd "/Users/amandarosen/Desktop/Automate Matching"
open test_website.html
```

## Publish Free on GitHub Pages

GitHub Pages expects a homepage file named `index.html`, so copy the site file first.

```bash
cd "/Users/amandarosen/Desktop/Automate Matching"
cp test_website.html index.html
```

Then publish:

1. Create a new GitHub repository.
2. Upload at least these files:
- `index.html`
- `README.md`
3. In GitHub, go to `Settings` -> `Pages`.
4. Under **Build and deployment**:
- `Source`: **Deploy from a branch**
- `Branch`: **main** (or `master`), folder **/(root)**
5. Click **Save**.
6. Wait about 1-3 minutes.
7. Open your site at:
- `https://<your-username>.github.io/<repo-name>/`

## Share With Others

Send that GitHub Pages URL. Anyone can open it on phone or desktop without running code.

## Update Later

If you change `test_website.html`, copy it again to `index.html`, commit, and push:

```bash
cp test_website.html index.html
git add index.html
git commit -m "Update site"
git push
```

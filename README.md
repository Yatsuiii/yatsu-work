# yatsu-work

Source for https://yatsu.work, the personal portfolio of Yatsu (Raghav Sharma). A static site, no build step.

```
site/       the deployed site: index.html (the page, its styles and scripts), the brain meshes (*.txt, vessels.json),
            index.md and llms.txt (plain versions for readers and tools), _headers, robots.txt, sitemap.xml
original/   the Artifact's index.html as published, for diffing (see ORIGIN.md)
ORIGIN.md   where this came from and exactly what changed
```

## Update it

All the text lives in `site/index.html` (the projects are in the `STOPS` array near the top of the script, and again as plain
HTML under `#textBody`). Keep `site/index.md` and `site/llms.txt` in step with it. Preview locally:

```sh
python3 -m http.server --directory site 8000   # then open http://localhost:8000
```

Push to `main` and Cloudflare Pages redeploys.

## Deploy (Cloudflare Pages)

Connect this repo, framework preset "None", build command empty, build output directory `site`, then add `yatsu.work` as a
custom domain. The page loads three.js from cdnjs/jsDelivr and fonts from Google Fonts, as the Artifact did.

## Credits

The opening brain is FreeSurfer's fsaverage surface (Fischl et al., Human Brain Mapping 1999). The cerebellum, brainstem and the
brain you ride through come from the ICBM 2009a nonlinear symmetric template (© 1993-2009 Louis Collins, McConnell Brain
Imaging Centre, Montreal Neurological Institute, McGill University), whose licence text is kept in `site/index.html`.
The arteries are generated from a simplified circle of Willis and are not traced from real anatomy.

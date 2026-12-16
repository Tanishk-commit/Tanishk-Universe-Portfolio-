# Tanishk Kekan · Personal Universe

[Portfolio](https://tanishk-universe.netlify.app/)

Serve the repository with `python -m http.server 8000` and visit http://localhost:8000. The static deployment needs index.html and Tanishk-Kekan-Resume.pdf. No build step or credentials are required.

## Explore

- Explore universe opens the Three.js solar system. Drag to orbit, scroll to zoom and select a planet. Portfolio returns to the landing page. Without Three.js, WebGL or with reduced motion enabled, the section map opens instead.
- Recruiter mode simplifies the layout. Use Ctrl+K or Cmd+K for navigation. Type play for the star game.
- Select a project to try the previews. The gesture walkthrough illustrates preprocessing without running a model. Basket, task and fictional patient data reset when the panel closes. No transactions or patient data are sent.
- Theme, motion and sound controls affect the current session. Sound starts muted.
- Contact uses Netlify Forms. Enable form detection and verify submissions after deployment. GitHub profile statistics load from the public API when opened. Local links remain available if the API fails.

## Maintenance

Update CONTACT, PROFILE, PROJECTS, SKILLS, EDUCATION, EXPERIENCE and ACHIEVEMENTS in index.html. Supply CONTACT.linkedin only after verifying the public profile. Keep projectOrder, categories, art and mountDemo aligned when adding projects. Regenerate Tanishk-Kekan-Resume.pdf using the print stylesheet after changing portfolio information. Print on A4 with browser headers and footers disabled.

## Smoke checks

Test with the CDN blocked and with WebGL enabled. Check the 2D map, desktop and mobile navigation, project filters, comparison selectors, all four demos, keyboard shortcuts, reduced motion and the résumé download. Use an authorized test submission on the deployment to verify delivery.

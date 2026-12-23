# A Little World for Penguin

A static, mobile-responsive surprise website for Pratity.

## Deploy to Vercel

This is a static website. In Vercel, import the GitHub repository and use these project settings:

- Framework preset: **Other**
- Root directory: the repository root
- Build command: leave blank
- Output directory: leave blank (or use `.` if Vercel requires a value)
- Install command: leave blank

The entry page is `index.html` in the repository root. Push changes to the connected branch to trigger a new Vercel deployment.

## Photos and music

The photo frames currently preview images selected from the visitor's device; those selections are not saved to the website. To share photos with all visitors, add the image files to the project and update the HTML to reference them.

The website includes `assets/Manwaye-batiya.mp3` as its shared background track. Visitors can start or pause it with the music button. The optional **Add song** control lets a visitor play a different track locally on their own device.

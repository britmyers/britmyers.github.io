# Natalia Navarro Lasso: consulting site (draft)

A one-page, bilingual (English/Spanish) site for GitHub Pages. It is a single `index.html` with no build step and no dependencies.

## Before publishing

1. **Review every line with Natalia.** The content comes from her CV and the Coiba project. Search the file for `TO CONFIRM` / `POR CONFIRMAR` (highlighted in yellow on the page):
   - Insights posts: keep them as "coming soon" or remove the section until there's a first piece
   - Whether "Book a free 30-minute call" and "fixed fee" match how she wants to work
2. **Photos.** The page loads five Coiba photos straight from Wikimedia Commons. All five are licensed CC BY 2.0, which allows use (including commercial) as long as the photographer is credited with a link to the license. The credits are already in the footer; keep them if you change the footer, and add a credit for any new photo you add.
   - Optional: download each file (a mid-size version, about 1,600–2,000 px wide) into `images/`, then change the five `--img-...` URLs at the top of `index.html` to `images/<name>.jpg`. That's faster and more reliable than loading from Wikimedia.

   | Used for | Photographer | License | Wikimedia Commons file |
   | --- | --- | --- | --- |
   | Hero | Alex Proimos | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:Coiba_National_Park,_Panama_(View_from_Isla_Coiba)_(8371374375).jpg |
   | Reef photo, insight card | Laszlo Ilyes | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:Healthy_Reef_(2067197055).jpg |
   | Case study | Laszlo Ilyes | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:Isla_Canales_de_Afuera_Shallows_(2063365818).jpg |
   | Contact background | dronepicr | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:Coiba_Panama_(26216765884).jpg |
   | Insight card | Laszlo Ilyes | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:Coral_hawkfish_(2063386479).jpg |

   More options: https://commons.wikimedia.org/wiki/Category:Parque_Nacional_Coiba. If a photo doesn't load, the page falls back to an ocean-colored gradient, so it never shows a broken image.

## Put it on GitHub Pages

1. Create a free GitHub account and a new **public** repository. Name it `<username>.github.io` for the address `https://<username>.github.io`, or any name for `https://<username>.github.io/<repo>`.
2. Upload `index.html`, `README.md`, the `images/` folder (her headshot) and the `files/` folder (her CV) (**Add file → Upload files**), then commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. The site is live within a few minutes.
4. Optional: buy a domain (for example `nataliananavarro.com`) and add it under **Settings → Pages → Custom domain**.

## How the page is structured

The layout follows common advice for independent consultants: say who you serve and what you solve in the first screen, show proof, frame services around problems and outcomes, and give one clear next step.

1. Hero: who she serves, the problem, the outcome, and one call to action (a free intro call)
2. Credibility strip (organizations she has worked with)
3. "Sound familiar?": problems visitors will recognize
4. Services, each with its outcome
5. Featured work: the Coiba case study (problem, approach, what it will produce), plus the climate law review and SOA Panama
6. How it works (call, scope and quote, delivery)
7. About, with headshot and credentials
8. Insights (short articles)
9. Contact

There are no testimonials yet. There's a comment in the HTML showing where to add them once a client or partner agrees to be quoted by name.

## Editing

- **Text:** every sentence appears twice, as `<span lang="en">` and `<span lang="es">`. Edit both. The ES/EN button switches language and remembers the choice; the default follows the visitor's browser language.
- **Colors:** set at the top of the `<style>` block (`--navy`, `--teal`, `--coral`, and so on).

## CV download

`files/Natalia-Navarro-Lasso-CV.pdf` is the ocean-governance CV with her phone number removed, because posted PDFs get picked up by scrapers. When she updates her CV, export a new PDF without the phone number and replace this file, keeping the same name so the links still work.

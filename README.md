<h1 align="center">giovaniohira.com</h1>

<p align="center">The fourth version of my portfolio. <a href="https://giovaniohira.com"><b>See it live</b></a></p>

<p align="center"><a href="https://giovaniohira.com"><img src="docs/images/home.png" width="100%" alt="Home page: I build web apps from the database to the button you click"></a></p>

<table>
<tr>
<td width="50%"><img src="docs/images/projects.png" alt="Project archive page"></td>
<td width="50%"><img src="docs/images/about.png" alt="About page"></td>
</tr>
</table>

## Stack

- **Next.js 16** and **React 19**, exported as a static site
- **Tailwind CSS 4** for styling, with light and dark themes
- **Framer Motion** for animation and **Lenis** for smooth scrolling

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # static site in out/
```

## Where things are

| Path | What |
|---|---|
| `src/data/site.ts` | All the content: text, experience, skills and projects |
| `src/app/` | Pages: home, about, projects, project details and contact |
| `src/components/` | Sections and shared pieces |

To change what the site says, edit `site.ts`. A push to `master` builds the site and deploys it to my server with GitHub Actions.

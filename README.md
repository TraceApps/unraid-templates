# TraceApps for Unraid

Unraid Community Applications templates for the four Trace apps and Periscope Server. Each one is a self-hosted web app in a single Docker container, open source under AGPL-3.0.

| App | What it is | Default port |
| --- | --- | --- |
| [NutriTrace](https://github.com/TraceApps/nutritrace) | Personal nutrition tracker | 3001 |
| [LiftTrace](https://github.com/TraceApps/lifttrace) | Weightlifting tracker | 3002 |
| [CookTrace](https://github.com/TraceApps/cooktrace) | Recipes, pantry and cooking | 3003 |
| [NoteTrace](https://github.com/TraceApps/notetrace) | Notes, checklists and reminders | 3004 |
| [Periscope](https://github.com/TraceApps/periscope) | Your own remote access platform (public preview) | 28740 |

## Install a Trace app

1. In Unraid, open the **Apps** tab and search for the app by name.
2. Click **Install**.
3. Fill in **JWT Secret** with a long random string, for example the output of `openssl rand -base64 48`. Keep it the same from then on: changing it signs everyone out.
4. Click **Apply**, then open the app from its **WebUI** link and create your account.

Data lives in `/mnt/user/appdata/<app>/db` (the SQLite database) and `/mnt/user/appdata/<app>/uploads` (photos and files). Back up both.

**Insecure Cookies** starts at `1`, so signing in works over plain `http://` on your LAN, which is how the WebUI link opens the app. Session cookies then travel unencrypted, so keep the app on a network you trust. Once the app sits behind an HTTPS reverse proxy, set it to `0`. More: [Plain-HTTP LAN](https://traceapps.github.io/docs/getting-started/lan-http/).

Every other setting the apps support (email, single sign-on, backups) is in each app's Settings or in the [documentation](https://traceapps.github.io/docs/). Any of their environment variables can be added to the container with **Add another Path, Port, Variable, Label or Device**.

## Install Periscope Server

Periscope is in public preview, so its template is marked as a beta and names the preview image. The image is x86_64 only.

1. In Unraid, open the **Apps** tab and search for **Periscope**.
2. Click **Install**.
3. Set **Public URL** to the HTTPS address people will open, for example `https://periscope.example.com`. Point a Cloudflare Tunnel or a reverse proxy that passes WebSockets on at the **Web Port**.
4. Set **Relay Address** to your home's address and the forwarded UDP port, for example `yourname.example.net:28740`, and forward the **Relay Port** (UDP) on your router. Leave it `off` to do without the relay from outside.
5. Click **Apply**, then open the container's **Logs**: they show a setup link and a setup code. Open the link, or open the **WebUI** and enter the code, and make your admin account.

Data lives in `/mnt/user/appdata/periscope` (the database, recordings and backups). Back it up.

Don't put a login page (Authelia or Authentik as forward auth, Cloudflare Access, basic auth) in front of Periscope: the agents and the app can't get past one. Use Periscope's own single sign-on instead. More: [Start Here](https://traceapps.github.io/periscope/start-here/) and [Periscope Server](https://traceapps.github.io/periscope/server/).

## Support

- Questions and help with an app: the Discussions on its GitHub repository ([NutriTrace](https://github.com/TraceApps/nutritrace/discussions), [LiftTrace](https://github.com/TraceApps/lifttrace/discussions), [CookTrace](https://github.com/TraceApps/cooktrace/discussions), [NoteTrace](https://github.com/TraceApps/notetrace/discussions), [Periscope](https://github.com/TraceApps/periscope/discussions)).
- A problem with a template itself: [open an issue here](https://github.com/TraceApps/unraid-templates/issues).

## License

[AGPL-3.0](LICENSE), the same license as the apps.

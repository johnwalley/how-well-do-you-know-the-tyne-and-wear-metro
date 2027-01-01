# How well do you know the Tyne and Wear Metro?

## Get started

Install the dependencies...

```bash
cd how-well-do-you-know-the-tyne-and-wear-metro
npm install
```

...then start [Rollup](https://rollupjs.org):

```bash
npm run dev
```

Navigate to [localhost:5000](http://localhost:5000). You should see your app running. Edit a component file in `src`, save it, and reload the page to see your changes.

By default, the server will only respond to requests from localhost. To allow connections from other computers, edit the `sirv` commands in package.json to include the option `--host 0.0.0.0`.

## Building and running in production mode

To create an optimised version of the app:

```bash
npm run build
```

You can run the newly built app with `npm run start`. This uses [sirv](https://github.com/lukeed/sirv), which is included in your package.json's `dependencies` so that the app will work when you deploy to platforms like [Heroku](https://heroku.com).

## Deploying to Cloudflare Pages

The site is fully static, so it deploys as a Cloudflare Pages project connected to this Git repository. Use these build settings:

| Setting                | Value           |
| ---------------------- | --------------- |
| Framework preset       | None            |
| Build command          | `npm run build` |
| Build output directory | `public`        |

The Node.js version comes from `.nvmrc`. Cloudflare installs dependencies with `npm ci` before running the build.

To deploy from your machine instead, build and upload with Wrangler:

```bash
npm run build
npx wrangler pages deploy public --project-name <your-project-name>
```

## Single-page app mode

By default, sirv will only respond to requests that match files in `public`. This is to maximise compatibility with static fileservers, allowing you to deploy your app anywhere.

If you're building a single-page app (SPA) with multiple routes, sirv needs to be able to respond to requests for _any_ path. You can make it so by editing the `"start"` command in package.json:

```js
"start": "sirv public --single"
```

### Prior art

https://www.buzzfeed.com/robinedds/how-well-do-you-know-the-tube-map

# TT

Minimal development workspace for the `tt` project.

## Development

Start the application with Docker Compose:

```sh
docker compose -f docker-compose.alloy.yaml up
```

The site listens on [http://localhost:3000](http://localhost:3000). In Alloy, open the preview at [http://localhost:8080](http://localhost:8080).

The development server watches `server.mjs` for changes. The bind-mounted `public/index.html` is read on every request, so frontend edits are also reflected after a refresh.

Run the syntax check with:

```sh
npm run check
```

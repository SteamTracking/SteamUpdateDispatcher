# Steam update dispatcher

Watches Steam for app updates and starts the GitHub workflows configured for each app, such as each GameTracking repository's `update.yml`.

To run it:

1. Copy `config/config.example.yaml` to `config/config.yaml`.
2. Set the Steam login and GitHub token in the config, or in `STEAM_USERNAME`, `STEAM_PASSWORD` and `GITHUB_ACCESS_TOKEN`.
3. Start the container:

```sh
docker compose up -d
```

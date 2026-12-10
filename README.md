# Catlyn project skeleton

An empty [Catlyn](https://github.com/catlynmdm/catlyn) application to start a project from.
You need Docker, nothing else.

```bash
docker run -u "$(id -u):$(id -g)" --rm -v "$PWD":/var/www/html catlynmdm/php:8.5 \
    composer create-project --stability=beta catlyn/skeleton my-project
cd my-project
docker compose up -d
docker compose exec php vendor/bin/catlyn-install
```

Then open the admin UI at <http://localhost/admin>.

Port 80 already in use? Start with `CATLYN_HTTP_PORT=8080 docker compose up -d` and open <http://localhost:8080> instead.

On Linux, if your user id is not 1000, run `export CATLYN_UID=$(id -u) CATLYN_GID=$(id -g)` before
`docker compose up`.

## Add the Catlyn workspace UI

The workspace, the product data UI at `/app`, is a bundle of its own. It works with whatever classes
your project has: every class gets a list, filters and a detail page without extra configuration.

```bash
docker compose exec php composer require catlyn/workspace-bundle
```

Enable it in `config/bundles.php`:

```php
Vezo\CatlynWorkspaceBundle\CatlynWorkspaceBundle::class => ['all' => true],
```

add its firewall to `config/packages/security.yaml`, under `firewalls`, after `catlyn_admin`:

```yaml
        catlyn_workspace: '%catlyn_workspace.firewall_settings%'
```

and install it:

```bash
docker compose exec php bin/console catlyn:bundle:install CatlynWorkspaceBundle
```

Then open <http://localhost/app>.

This repository is generated from the [catlynmdm/catlyn](https://github.com/catlynmdm/catlyn)
monorepo. Do not send pull requests here: open them in the monorepo.

Licensed under the GNU General Public License v3.0 (GPLv3). See [LICENSE.md](LICENSE.md).

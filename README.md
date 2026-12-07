# ns8-mattermost

Start and configure a mattermost instance.
The module uses [Mattermost Docker Image for Team Edition](https://hub.docker.com/r/mattermost/mattermost-team-edition).

## Documentation

The documenation is available at https://docs.mattermost.com/

You could configure the settings by  [Environment variables](https://docs.mattermost.com/configure/environment-configuration-settings.html), the container must be restarted once the Env vars has been changed

## Upgrade to Mattermost v11

The module follows the Mattermost ESR releases. The module now ships 11.7 ESR.

Read the [upgrade notes](https://docs.mattermost.com/administration-guide/upgrade/important-upgrade-notes) before upgrading. These Team Edition changes cannot be worked around:

- Team Edition is limited to 250 activated users, down from 1000.
- GitLab SSO is no longer available.
- The Playbooks plugin no longer works.
- Passwords are re-hashed with PBKDF2 at login. A rollback to 10.x locks out users who logged in on v11, so take a backup first.

Mattermost v11 refuses to start if some old settings keep a value it no longer supports. The module forces these settings with environment variables, so the System Console shows them as locked:

- `TeamSettings.ExperimentalViewArchivedChannels=true`. The setting is deprecated and archived channels are always visible to their members. A site that hid archived channels sees them again. To hide an archived channel, make it private and remove its members.
- `ExperimentalSettings.ClientSideCertEnable=false`. Certificate-based login was removed.
- `SqlSettings.DisableDatabaseSearch=false`. This is already the default. Bleve search was removed and Team Edition has no other search engine, so search works only from the database.

The module no longer mounts the `mattermost-bleve-indexes` volume. The update removes the old volume.

The bundled Agents (AI) plugin moves from v1 to v2. If you configured an AI provider in v1, follow the Agents upgrade guide linked from the v11.7 section of the upgrade notes.

### Reactivate a user above the 250 users limit

Team Edition refuses to activate a user when 250 users are already active.
The supported way is to deactivate other users first, then activate the one you need:

```
runagent -m mattermost1 podman exec mattermost-app mmctl --local user deactivate OLD_USER
runagent -m mattermost1 podman exec mattermost-app mmctl --local user activate MY_USER
```

If you cannot free a seat, you can reactivate the user directly in the database.
This bypasses the Team Edition limit. It is not supported by Mattermost, use it at your own risk.
The instance stays above the limit, so the next activation from Mattermost fails again.

```
runagent -m mattermost1 podman exec postgres-app psql -U mattuser -d mattermost -c \
  "update users set deleteat = 0, updateat = (extract(epoch from now())*1000)::bigint where username = 'MY_USER';"
runagent -m mattermost1 systemctl --user restart mattermost-app
```

The restart is needed because Mattermost keeps the deactivated user in its cache.

## Install

Instantiate the module with:

    add-module ghcr.io/nethserver/mattermost:latest 1

The output of the command will return the instance name.
Output example:

    {"module_id": "mattermost1", "image_name": "mattermost", "image_url": "ghcr.io/nethserver/mattermost:latest"}

## Configure

Let's assume that the mattermost instance is named `mattermost1`.

Launch `configure-module`, by setting the following parameters:
- `host`: a fully qualified domain name for the application
- `http2https`: enable or disable HTTP to HTTPS redirection
- `lets_encrypt`: enable or disable Let's Encrypt certificate

Example:

```
api-cli run module/mattermost1/configure-module --data - <<EOF
{
  "host": "mattermost.domain.com",
  "http2https": true,
  "lets_encrypt": false
}
EOF
```

The above command will:
- start and configure the mattermost instance
- configure a virtual host for trafik to access the instance

## Get the configuration

You can retrieve the configuration with

```
api-cli run get-configuration --agent module/mattermost1 --data null | jq
```

## Access the database

You can access the database of a running instance using this command:
```
podman exec -ti postgres-app psql -U mattuser
```

## Smarthost discovery

Mattermost registers to the event smarthost-changed, each time you enable or disable the smarthost settings in the node, you restart mattermost.
Before to start the containers we trigger the script discover-smarthost to find and write to an environment file `smarthost.env` the settings of the smarthost and enable the email notification.

## Uninstall

To uninstall the instance:

    remove-module --no-preserve mattermost1

## Running tests locally

This module uses the NS8 standard testing infrastructure. For instructions on how to run the test suite locally, refer to the [Running tests locally](https://github.com/NethServer/ns8-github-actions/blob/v1/README.md#running-tests-locally) section of the ns8-github-actions repository.

## UI translation

Translated with [Weblate](https://hosted.weblate.org/projects/ns8/).

To setup the translation process:

- add [GitHub Weblate app](https://docs.weblate.org/en/latest/admin/continuous.html#github-setup) to your repository
- add your repository to [hosted.weblate.org](https://hosted.weblate.org) or ask a NethServer developer to add it to ns8 Weblate project

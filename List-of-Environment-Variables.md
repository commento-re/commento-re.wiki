#### `COMMENTO_ORIGIN`

This should be set to the subdomain or the IP address hosting Commento. All API requests will go to this server. This may include subdirectories if Commento is hosted behind a reverse proxy, for example. Include the protocol in the value to use HTTP/HTTPS.

Example: `COMMENTO_ORIGIN=https://example.com`

__Required__

***
#### `COMMENTO_POSTGRES`

A PostgreSQL server URI, including the database name.

Example: `COMMENTO_POSTGRES=postgres://user:password@localhost:5432?sslmode=disable`

__Required__

***
#### `COMMENTO_CONFIG_FILE`

A configuration file for Commento. See the [section on the configuration file](https://docs.commento.io/configuration/backend/#configuration-file) for more details. Useful to store secrets and credentials. No config file will be loaded by default, if left unspecified.

Example: `COMMENTO_CONFIG_FILE=/etc/commento.env`

***
#### `COMMENTO_BIND_ADDRESS`

The address to bind the Commento server to. Useful if the server has multiple network interfaces. If not specified, this value defaults to `COMMENTO_ORIGIN`.

Example: `COMMENTO_BIND_ADDRESS=172.0.0.17`

***
#### `COMMENTO_PORT`

The port to bind the Commento server to. Defaults to `8080`.

Allowed: 0 - 65535

***
#### `COMMENTO_CDN_PREFIX`

Useful if you'd like to use a CDN with Commento (like AWS Cloudfront, for example) for faster delivery of static assets. You must set the CDN's origin value as `COMMENTO_ORIGIN`. If not specified, a CDN is not used.

Example: `COMMENTO_CDN_PREFIX=http://d111111abcdef8.cloudfront.net`

***
#### `COMMENTO_FORBID_NEW_OWNERS `

Used to disable new dashboard registrations. Useful if you are the only person using Commento on your server. Does not impact the creation of accounts for your readers. Defaults to false.

Allowed: true, false

***
#### `COMMENTO_STATIC `

If you want to store the binary in a different directory from the static assets, set this directory to point to the static assets (HTML, JS, CSS, email templates and database migrations). Defaults to the same directory as the binary.

***
#### `COMMENTO_GZIP_STATIC`

If set to true, all static content will be served GZipped if the client's browser supports compression. Defaults to false.

***
#### `COMMENTO_SMTP_HOST`
#### `COMMENTO_SMTP_PORT`
#### `COMMENTO_SMTP_USERNAME`
#### `COMMENTO_SMTP_PASSWORD`
#### `COMMENTO_SMTP_FROM_ADDRESS`
#### `COMMENTO_SMTP_HELO_FQDN`

SMTP credentials and configuration the server should use to send emails. By default, all settings are empty and email features such as email notification and reset password are turned off. `COMMENTO_SMTP_HELO_FQDN` will be sent at the begining of communication between SMTP server and commento. If not set, `localhost` will be used but some MTAs, e.g. Postfix, rejects such a client.

Example:
- `COMMENTO_SMTP_HOST=smtp.gmail.com`
- `COMMENTO_SMTP_PORT=587`
- `COMMENTO_SMTP_USERNAME=example@gmail.com`
- `COMMENTO_SMTP_PASSWORD=hunter2`
- `COMMENTO_SMTP_FROM_ADDRESS=no-reply@example.com`
- `COMMENTO_SMTP_HELO_FQDN=commento.example.com`

***
#### `COMMENTO_AKISMET_KEY`

Akismet API key. Create a key in your [Akismet dashboard](https://akismet.com/account/). By default, Akismet integration is turned off when this value is left empty.

Example: `COMMENTO_AKISMET_KEY=836d01853fd6`

***
#### `COMMENTO_GOOGLE_KEY`
#### `COMMENTO_GOOGLE_SECRET`

Google OAuth configuration. Create a new project in the [Google developer console](https://console.developers.google.com/project) to generate a set of credentials. By default, Google login is turned off when these values are left empty.

Example:
- `COMMENTO_GOOGLE_KEY=961031300431-0fe76kc72xvo0otts78ug2aqmi4is067.apps.googleuserconte…`
- `COMMENTO_GOOGLE_SECRET=XmaKz7gRkWw3MQgoAHmApuwb`

***
#### `COMMENTO_FACEBOOK_KEY`
#### `COMMENTO_FACEBOOK_SECRET`

Facebook OAuth configuration. Create a new app in the [Meta for Developer](https://developers.facebook.com/apps/) to generate a set of credentials. By default, Facebook login is turned off when these values are left empty.

Example:
- `COMMENTO_FACEBOOK_KEY=2461234567890123`
- `COMMENTO_FACEBOOK_SECRET=4f13c0ea19b278dcdc2b55031ff4e9b2`

***
#### `COMMENTO_TWITTER_KEY`
#### `COMMENTO_TWITTER_SECRET`

Twitter OAuth configuration. Create an app in the [Twitter developer dashboard](https://developer.twitter.com/en/apps) to generate a set of credentials. By default, Twitter login is turned off when these values are left empty.

Exanple:
- `COMMENTO_TWITTER_KEY=HsWM4q8lcKNiv6idWvRdeSjS`
- `COMMENTO_TWITTER_SECRET=9j60WfN3LG6GAMbU5LCch1HQ6tT4ytiOzO95rM3DVD5dXHFT`

***
#### `COMMENTO_GITHUB_KEY`
#### `COMMENTO_GITHUB_SECRET`

GitHub OAuth configuration. Create a new OAuth app in [GitHub developer settings](https://github.com/settings/developers) to generate a set of credentials. By default, GitHub login is turned off when these values are left empty.

Example:
- `COMMENTO_GITHUB_KEY=uk3juvzyyejgxhbym1sqkn3t`
- `COMMENTO_GITHUB_SECRET=2fbdc6bdbb7c02119fd8fa70b7bdcfa7af8e2c`

***
#### `COMMENTO_GITLAB_KEY`
#### `COMMENTO_GITLAB_SECRET`
#### `COMMENTO_GITLAB_URL`

Gitlab OAuth configuration. Create a new application in your [GitLab settings](https://gitlab.com/profile/applications) to generate a set of credentials. By default, GitLab login is turned off when these values are left empty. The default value of `COMMENTO_GITLAB_URL` is `https://gitlab.com`.

Example:
- `COMMENTO_GITLAB_KEY=78433742e6bad8fdf11261716daf6d1729c805d534a09707342d986cd52093d4`
- `COMMENTO_GITLAB_SECRET=cf73049b59f63915bbdc318b1e2e8ecbbf5b8bafb18f1dd84d68adf8951b762b…`
- `COMMENTO_GITLAB_URL=https://gitlab.com`
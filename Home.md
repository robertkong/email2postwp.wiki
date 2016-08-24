Welcome to the email2postwp wiki!


# email2postwp

This is a simple module that retrieves new emails from an IMAP server and creates posts to a WordPress site.

## Prerequisite

A working IMAP email address and a WordPress with WP Rest API enabled with basic authentication.

To use this module, use imapsettings.js.sample and wpsettings.js.sample as a base to configure your integration settings.

## Installation

As simple as installing any other global node package. Be sure to have npm and node installed and launch:

```bash
$ npm install -g email2postwp
```

## Configuration

The email2postwp is configurable through environment variables. There are several variable available:

| Environment variable | Description |
|----------------------|-------------|
*  EMAIL2POSTWP_HOST: imap mail host
*  EMAIL2POSTWP_USERNAME: imap username.
*  EMAIL2POSTWP_PASSWORD: imap password.



## Launching from source

If you downloaded the source code of the bot you can run it using NPM with:

```bash
$ npm start
```

Don't forget to set your `BOT_API_KEY` environment variable bedore doing so. Alternatively you can also create a file called `imapsettings.js` in the root folder and put your token there (you can use the `imappsettings.js.example` file as a reference) and a file called `wpsettings.js` in the root folder and put your token there (you can use the `wpsettings.js.example` file as a reference).

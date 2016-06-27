This document detail how authentication works with the [Passmarked](http://passmarked.com) API. The service itself is open to everyone with users only having to login to run bigger number of tests and a crawl of an entire website.

## Tokens

To authenticate with the API a token is used, these tokens never expire and have a limited scope. Tokens for the API can be created for various "levels":

* User - The token will represent a user and all websites they own
* Team - The token represents the team and all websites it owns
* Website - The token presents only the configured website, allow apps to be limited to a single site.

The easiest way to see the profile of the current token is to call `https://api.passmarked.com/v1/me?token=<token>`.

## Creating a Token

To create a token all apps can head over to `https://passmarked/grant` where the user will be presented with a UI that can be used to create a token and then copied for use.

## Permissions

Tokens are allowed to only do a certain amount of actions, the rest will need to happen on [passmarked.com](https://passmarked.com).

The following actions are allowed:

* Run a report using the credits from the user/team account.
* Start a crawl on a registered website.
* List registered websites
* Get the current profile (user/team/website).
* Get the balance of available credits for the user/team.

## Token Expiration

Due to the limited nature of tokens, they will never expire. The idea is to keep it as simple as possible as the tokens will be used in integrations.
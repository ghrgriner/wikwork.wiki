## No Account Required 

Users do not need to have an account on any Wikimedia project to use the application. However, the permitted
rate of API calls per hour is ten times lower for anonymous users than for users using some authorization method such as a personal API token.

## Authorization With Access Tokens 

Users who authorize with an access token must have an account on all Wikimedia projects the application will access. Otherwise, an authorization failure (i.e., error code 403) will occur. In particular, for the typical use case where the application is used to retrieve information about both words and audio files on Wiktionary, users must have access to the following two projects:

1. The Wiktionary being accessed (e.g., https://de.wiktionary.org for the German Wiktionary), and 

2. Wikimedia Commons (i.e., https://commons.wikimedia.org), which hosts the audio files.

To obtain an access token, a user must sign up for an account on a Wikimedia project and obtain an access token associated with that account. The [same username and password](https://meta.wikimedia.org/wiki/Help:Unified_login) can be used to log into other Wikimedia projects. The important point is that before using this application, the user's account must exist on the desired projects. This can be accomplished by simply logging into the project's website with the username and password before calling the application. (This log-in only needs to happen once in the lifetime of the account, as logging in causes the account to be associated with the project.)
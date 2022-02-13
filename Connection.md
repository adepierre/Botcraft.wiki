Botcraft supports both servers in offline and online mode. If the server is in online mode, a valid account (Mojang while they still work or Microsoft) owning the game is required. The connection is perfomed by the [Connect function](https://github.com/adepierre/Botcraft/blob/5b1c223a7bf4c4e8e681498eca5b1d00439c756b/botcraft/src/Game/ConnectionClient.cpp#L20) of the client. Botcraft uses a cache file to avoid asking credentials everytime. Please note that no credentials are stored in files at any time. Only access tokens.

# Offline mode

If you know the server you want to connect to is in offline mode, a minecraft account is not required. Any login can be used, and ``force_microsoft_account`` must be set to false (it is by default if omitted). In this case, there will be no connection made to authentication server, and no credentials are used.

# Mojang account

(Mojang accounts won't work anymore after March 10 2022, see [this](https://www.minecraft.net/en-us/article/last-call-voluntarily-migrate-java-accounts))

To connect using a Mojang account, you'll need to use the connect function with your username (email or account name for very old accounts) and password, just like you use them in the official minecraft launcher. Before the connection to the server, Botcraft will try to get a minecraft token with these credentials by contacting the minecraft authentication server. This token will be cached in the ``botcraft_cached_credentials.json`` file, using the provided login as key. Multiple accounts with multiple login can thus be used, they'll all be cached in the same file.

If the cache file exists and has a valid entry for the current login, then the connect function can be called with any string as password, as it won't be used. It must be non empty though, as calling the connect function with an empty password would call the offline connection process otherwise.

# Microsoft account

If you want to connect with a Microsoft account, you have two choices. The first solution is to call connect with an empty login, the second is to use any login you want and to set ``force_microsoft_account`` to true. Botcraft will contact the microsoft authentication server, and display a link and a code in the console. You'll have to follow the instructions on this link in your browser to connect with the microsoft account you want to use. Once done, botcraft will store the access token in the cache file for future use using the provided login as key. Therefore, only one microsoft account can be stored in the cache if you're using the empty login solution. If you're using the ``force_microsoft_account`` solution, an arbitrary number of accounts can be used, using the login field to identify them uniquely.
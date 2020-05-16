The API is one of the most important components, as it provides access to all the data of the mod combinations, using
a JSON based interface.

**API specification: https://docs.factorio-item-browser.com/api**

## System architecture

[[/asset/image/export-queue/system-architecture.png|System architecture]]

The API uses a MySQL database to store all the data to all known combinations of mods. This database will grow as more
and more combinations get imported into it.

The API itself is only reading from its database (except a caching table). Only the API Import is actually writing new
data to the database, making it the active companion to the passive API. Database migrations exist in the API though,
so when the database need to change, the API must be updated first.
 
The consumers of the API and thus of all the data are the Portal API as well as other external tools. From the view 
point of the API the Portal API is like any other external tool, it does not have any special privileges. This means 
everything you see in the FIB can be achieved with another tool as well.

## Combination of mods

A very important aspect of the API is that its data base on _Combination of mods_. A combination of mods is simply a 
list of all mods which are in use by the player, i.e. the same list you see in Factorio in the Mods menu. The unmodded
Vanilla game consists of the "base" mod alone, thus this is the most basic combination to work with.

A combination of mods get internally translated into a UUID identifying this combination. The same list of mods will
always translate to the same combination id, e.g. `2f4a45fa-a509-a9d1-aae6-ffcf984a7a76` for the "base" mod (Vanilla).

See also: [[Calculation of Combination Ids]]

## Authorization

The first request must always be the `/auth` request, sending the combination of mods and retrieving a JWT token. This
token must be specified in all other requests to tell the API, which data to use. The JWT token will time out after an
hour and a new `/auth` request must be sent afterwards. (There is currently no mechanism to renew an existing token.)

The JWT token has the following pieces of information:

- **exp:** The expiration timestamp as of convention by JWT.
- **agt:** The agent which created the token, identified by the accessKey used in the initial `/auth` request.
- **cmb:** The combination id. The API uses this id to select the data in subsequent requests. If you need this id,
  use the `/combination/status` request to retrieve it.
- **mds:** The list of mods of the combination. Used when data of the combination is not yet available and an export
  must be triggered.

As you can see, the language is not part of the token: With the same token you are free to change the language between
the requests as of user preferences. **Because the combination of mods are part of the token, it must be invalidated as
soon as the combination get changed.**

## Localisation

The API supports all languages of the Factorio game, and will translate labels and descriptions as long as the mods
are providing the translations themselves. Missing translations will automatically be replaced with English as they
would in-game. Missing English translations will result in empty strings. The API will **not** replace missing 
translations with some placeholder as the game would do.

The language must be specified in each request using the `Accept-Language` header. The values must be those used by 
Factorio, the API will **not** try to find a best-match. E.g. for German the value **must** be "de" and not "de-DE", 
"deu" or "dt", because Factorio internally uses "de". Default language is "en".

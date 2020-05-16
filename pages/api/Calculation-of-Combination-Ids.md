The API server takes over the task of actually calculating the IDs used to identify a combination of mods. Because 
these IDs get used throughout the whole project of the FIB, it is important to have stable IDs for all of them. This
page explains how they get calculated.

If a consumer of the API needs the combination id, it is advised to use the combination of `/auth` and 
`/combination/status` requests to retrieve it. Doing that way will still let the API calculate the ID for you.

| # | Step | Description | Example |
|---|------|-------------|---------|
|0.|Initial mod list|The initial list of the mod names used to calculate the combination id.|base, Foo, Bar|
|1.|Sort mod names|The mod names get sorted by their name using their ASCII codes.|Bar, Foo, base|
|2.|JSON encode|The mod names get encoded as a simple string array to minimal JSON.|["Bar","Foo","base"]|
|3.|Calculate md5 hash|The md5 hash of the JSON string is calculated.|83f899a6ba398f56a70492907650dc3e|
|4.|Transform to UUID|The md5 hash is transformed into a UUID.|83f899a6-ba39-8f56-a704-92907650dc3e|

##### Notes:

- The sorting uses the ASCII codes of the characters. This is why capital letters gets sorted before small ones,
  i.e. why "Foo" is before "base" in the example above. 
- The transformation to a UUID is only cosmetic, but makes it a little more readable. The API uses UUIDs across many
  places. UUIDs are stored in their binary form in the database.
- The combination id of Vanilla is `2f4a45fa-a509-a9d1-aae6-ffcf984a7a76`.

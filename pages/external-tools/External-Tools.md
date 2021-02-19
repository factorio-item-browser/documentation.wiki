This page is directed to developers of external tools, who are interested in accessing the data from the APIs of the
Factorio Item Browser.

## The two kinds of APIs

[[/asset/image/external-tools/system-architecture.png|System architecture]]

The data of the Factorio Item Browser is actually split between two separate APIs: The Combination API holding 
information of combinations on a meta level, and the Data API holding the actual information about items, recipes etc.

### Combination API

- **Base URL: https://combination-api.factorio-item-browser.com/**
- **API Specification: https://docs.factorio-item-browser.com/combination-api/**

The Combination API manages the metadata of combinations, whether their data is available in the Data API, their export
status, and so on. 

A "Combination" is a list of mods, which the player is using for their game. While the list of mod names already
identifies a combination, the API introduces Combination IDs for easier management of the combinations across the 
different components of the FIB.

Most of the data of the Combination API is provided by its consumers: Combinations are created as they get requested
through their mod names, and export status get updated by the several components of the FIB. An exception to this is
validating a combination, i.e. checking whether the contained mods are compatible to each other and the latest version
of Factorio. For this, the Combination API accesses the Factorio Mod Portal to fetch the data of mods and their 
releases. 

### Data API (a.k.a. "API")

- **Base URL: https://data-api.factorio-item-browser.com/**
- **API Specification: https://docs.factorio-item-browser.com/data-api/**

The Data API, or historically only the "API" as it was the first one to be built, is the most complex API, because it
holds all the data of the items, recipes etc.

The data source for the Data API is (indirectly) the Factorio game itself, using the mods from the Factorio Mod Portal
and dumping the required data to a database through a fully automated process.

### Getting Access to the APIs

Both APIs require an API Key to be allowed to access any data of it. If you are interested in the APIs and their data,
contact me (BluePsyduck#8206) in my [Discord Server](https://discord.gg/QDEwgxV) and I will be happy to provide you the
keys. 

One exception is the Data API and using the combination id `2f4a45fa-a509-a9d1-aae6-ffcf984a7a76` representing the 
vanilla game: The data of this combination is not locked behind an API key, if you first want to take a look on the
actual data.

## Example of using the API

At this point, I want to give some examples of accessing the APIs and what data to expect. This should hopefully make
clear of how the APIs work. If anything is not clear, feel free to ask me on my discord server.

For the example, we are taking the combination consisting of the base mod, and Krastorio2.

### Example 1: Fetch combination status from the Combination API

A first step in most cases is to request the status of a combination from the Combination API, with the side effect
that a list of mod names get "converted" to the combination id needed to access the Data API.

```http request
GET /status HTTP/2
Host: combination-api.factorio-item-browser.com
Mod-Names: base,Krastorio2
Api-Key: abc
```

This request will yield the following response:

```json
{
  "id": "b5775459-78a6-d8bb-d175-ad8a210ba378",
  "shortId": "5wq8Z34w6Jpqorl6j0prxS",
  "modNames": [
    "Krastorio2",
    "base"
  ],
  "isDataAvailable": true,
  "exportTime": "2020-09-19T12:04:02+02:00"
}
```

The important things to note are the `id`, which will need to access the Data API, and that `isDataAvailable` is set to
`true` meaning the data is actually available in the Data API.

If you already know the combination id, you can specify that instead of the mod names. The following request will return
the same response:

```http request
GET /status HTTP/2
Host: combination-api.factorio-item-browser.com
Combination-Id: b5775459-78a6-d8bb-d175-ad8a210ba378
Api-Key: abc
```

As a note: The `shortId` can be used to view the combination in the FIB by playing it into the URL: 
https://www.factorio-item-browser.com/5wq8Z34w6Jpqorl6j0prxS/

### Example 2: Request production recipes of an item

With knowing the id of our combination, and that the data is actually available, we can now send requests to the Data
API.

As an example, we request all recipes which have a `electronic-circuit` as a product, i.e. all recipes with which we can
create that item.

```http request
POST /b5775459-78a6-d8bb-d175-ad8a210ba378/item/product HTTP/2
Host: data-api.factorio-item-browser.com
Api-Key: abc
Accept-Language: en
Content-Type: application/json

{
  "type": "item",
  "name": "electronic-circuit",
  "numberOfResults": 10,
  "indexOfFirstResult": 0
}
```

As you can see, the combination id is part of the request URL, so that the Data API knows of which combination you want
the data from.

Part of the header is also the `Accept-Language`: The data API supports all languages from Factorio, as long as the mods
provide the translations for their items and recipes. Changing the language will result in the properties `label` and
`description` in the response to be translated accordingly.

The request will result in the following response:

```json
{
    "item": {
        "type": "item",
        "name": "electronic-circuit",
        "label": "Electronic circuit",
        "description": "",
        "recipes": [
            {
                "name": "electronic-circuit",
                "label": "Electronic circuit",
                "description": "",
                "mode": "normal",
                "ingredients": [
                    {
                        "type": "item",
                        "name": "wood",
                        "label": "Wood",
                        "description": "",
                        "amount": 1.0
                    },
                    {
                        "type": "item",
                        "name": "iron-plate",
                        "label": "Iron plate",
                        "description": "",
                        "amount": 1.0
                    },
                    {
                        "type": "item",
                        "name": "copper-cable",
                        "label": "Copper cable",
                        "description": "Can also be used to manually connect and disconnect electric poles and power switches with [Build].",
                        "amount": 4.0
                    }
                ],
                "products": [
                    {
                        "type": "item",
                        "name": "electronic-circuit",
                        "label": "Electronic circuit",
                        "description": "",
                        "amount": 2.0
                    }
                ],
                "craftingTime": 2.0,
                "expensiveVersion": {
                    "name": "electronic-circuit",
                    "label": "Electronic circuit",
                    "description": "",
                    "mode": "expensive",
                    "ingredients": [
                        {
                            "type": "item",
                            "name": "wood",
                            "label": "Wood",
                            "description": "",
                            "amount": 1.0
                        },
                        {
                            "type": "item",
                            "name": "iron-plate",
                            "label": "Iron plate",
                            "description": "",
                            "amount": 1.0
                        },
                        {
                            "type": "item",
                            "name": "copper-cable",
                            "label": "Copper cable",
                            "description": "Can also be used to manually connect and disconnect electric poles and power switches with [Build].",
                            "amount": 4.0
                        }
                    ],
                    "products": [
                        {
                            "type": "item",
                            "name": "electronic-circuit",
                            "label": "Electronic circuit",
                            "description": "",
                            "amount": 1.0
                        }
                    ],
                    "craftingTime": 2.0
                }
            }
        ],
        "totalNumberOfRecipes": 1
    }
}
```

The essential data is below the `recipes` key: Here you find the one recipe producing an electronic circuit, together
with its expensive variant. The Data API will always return both variants (if available) in this format whenever a 
recipe is returned.

### Example 3: Machines able to produce a recipe

But which machines can actually produce the recipe from example #2? Let's find it out :D

```http request
POST /b5775459-78a6-d8bb-d175-ad8a210ba378/recipe/machines HTTP/2
Host: data-api.factorio-item-browser.com
Api-Key: abc
Accept-Language: en
Content-Type: application/json

{
  "name": "electronic-circuit",
  "numberOfResults": 10,
  "indexOfFirstResult": 0
}
```

When sending this request, we will receive the following response:

```json
{
  "machines": [
    {
      "name": "character",
      "label": "Character",
      "description": "",
      "craftingSpeed": 1.0,
      "numberOfItemSlots": 255,
      "numberOfFluidInputSlots": 0,
      "numberOfFluidOutputSlots": 0,
      "numberOfModuleSlots": 0,
      "energyUsage": 0.0,
      "energyUsageUnit": "W"
    },
    {
      "name": "assembling-machine-1",
      "label": "Assembling machine 1",
      "description": "",
      "craftingSpeed": 0.5,
      "numberOfItemSlots": 255,
      "numberOfFluidInputSlots": 0,
      "numberOfFluidOutputSlots": 0,
      "numberOfModuleSlots": 0,
      "energyUsage": 75.0,
      "energyUsageUnit": "kW"
    },
    {
      "name": "assembling-machine-2",
      "label": "Assembling machine 2",
      "description": "",
      "craftingSpeed": 0.75,
      "numberOfItemSlots": 255,
      "numberOfFluidInputSlots": 1,
      "numberOfFluidOutputSlots": 1,
      "numberOfModuleSlots": 2,
      "energyUsage": 125.0,
      "energyUsageUnit": "kW"
    },
    {
      "name": "assembling-machine-3",
      "label": "Assembling machine 3",
      "description": "",
      "craftingSpeed": 1.25,
      "numberOfItemSlots": 255,
      "numberOfFluidInputSlots": 1,
      "numberOfFluidOutputSlots": 1,
      "numberOfModuleSlots": 4,
      "energyUsage": 200.0,
      "energyUsageUnit": "kW"
    },
    {
      "name": "kr-advanced-assembling-machine",
      "label": "Advanced assembling machine",
      "description": "",
      "craftingSpeed": 5.0,
      "numberOfItemSlots": 8,
      "numberOfFluidInputSlots": 1,
      "numberOfFluidOutputSlots": 1,
      "numberOfModuleSlots": 4,
      "energyUsage": 925.0,
      "energyUsageUnit": "kW"
    }
  ],
  "totalNumberOfResults": 5
}
```

Here we see that a total of 5 machines can produce the recipe `electronic-circuit`. One of the machines is actually the
character entity, meaning that this recipe can be crafted in-hand without any machines at all. If the recipe is 
hand-craftable, the "Character" machine will always return as first result.

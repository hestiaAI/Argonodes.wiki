This page aims to explain the steps to perform semantic addition on data.

This methodology assumes a preliminary knowledge of the tool and the terms.

## Reminder of the available fields

As a reminder, the fields to be filled in are the following:
* `descriptiveType` (URL/URI): The semantic link of the value type description.
* `unique` (Boolean (true/false)): Whether the value is unique or not.
* `default`: Default value of the field.
* `description`: Human-readable description of the field.
* `choices` (List): If the values are discrete, which values can be chosen.
* `regex`: Which regex can be used to recognise the field value.

### Special values for fields

* If a field is not yet known (e.g. not yet filled), the word "none" must be set.
* If a field cannot be used (e.g. by relevant), the word "N/A" should be used.

## Semantic sources

The semantic sources to use are, in this order
* [Schema.org](https://schema.org/): En général utilisé pour ajouter de la sémantique de haut-niveau.
* [Wikidata](https://www.wikidata.org/): En général utilisé pour ajouter de la sémantique avec une granularité plus fine.
* [Custom Argonodes](https://github.com/hestiaAI/Argonodes/wiki/): Si aucune sémantique suffisante n'existe, il faut en créer sur le Wiki (cf. ).


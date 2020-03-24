[Home](Home) / [API](API) / [Schemas](Schemas)

### A number of Json schemas are applied in the application

## JSON-stat Schema

This schema defines JSON-stat as a schema for data transfer and representation
Please view the [JSON-stat schema](https://json-stat.org/format/schema/2.0/)

## Query Schema

The Query Schema defines how data may be queried.

### Structure

```json
{
	"$schema": "http://json-schema.org/draft-04/schema#",
	"title": "JSON-stat 2.0 Dataset Query Schema",
	"id": "https://json-stat.org/format/schema/2.0/dataset.query.json",
	"description": "This is version 1.00 of the JSON-stat 2.0 Dataset Query Schema (2020-02-27 10:55)",

	"definitions": {
		"strarray": {
			"type": "array",
			"items": {
				"type": "string"
			},
			"uniqueItems": true
		},
		"version": {
			"type": "string",
			"enum": ["2.0"]
		},
		"extension": {
			"type": "object"
		},
		"category": {
			"type": "object",
			"properties": {
				"index": {
					"oneOf":
					[{
							"$ref": "#/definitions/strarray"
						}, {
							"type": "object",
							"additionalProperties": {
								"type": "number"
							}
						}
					]
				}
			},
			"additionalProperties": false
		}
	},
	"type": "object",
	"properties": {
		"class": {
			"type": "string",
			"enum": ["query"]
		},
		"version": {
			"$ref": "#/definitions/version"
		},
		"extension": {
			"$ref": "#/definitions/extension"
		},
		"id": {
			"$ref": "#/definitions/strarray"
		},
		"dimension": {
			"type": "object",
			"additionalProperties": {
				"type": "object",
				"properties": {
					"category": {
						"$ref": "#/definitions/category"
					}
				},
				"additionalProperties": false,
				"required": ["category"]
			}
		}
	},
	"additionalProperties": false,
	"required": ["version", "class", "id", "dimension"]
}
```
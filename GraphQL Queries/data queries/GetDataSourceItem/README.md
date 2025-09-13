## this file contains a sample GraphQL query to get datasource details including nested linked items

## You can modify the datasourcePath and language variables as needed.

## you can modify the template names CardDatasource and CardTemplate in the query as per your environment.

# Variables

```json
{
  "datasourcePath": "enter your path",
  "language": "en"
}
```

# Results

```json
{
  "data": {
    "item": {
      "id": "GUID of the datasource item",
      "name": "Card Datasource",
      "introTitle": {
        "value": "Your values here"
      },
      "text": {
        "value": "Your values here"
      },
      "cards": {
        "targetItems": [
          {
            "id": "GUID of the linked item",
            "name": "name of the linked item",
            "introTitle": {
              "value": "your values here"
            },
            "text": {
              "value": "your values here"
            },
            "image": {
              "value": "<image mediaid=\"{MEDIA-GUID}\" />",
              "src": "https://your-sitecore-instance/-/media/path-to-your-image.webp",
              "alt": ""
            },
            "link": {
              "text": "your link text here",
              "url": "https://your-link-url-here",
              "target": null
            }
          },
          {
            "id": "GUID of another linked item",
            "name": "name of another linked item",
            "introTitle": {
              "value": "your values here"
            },
            "text": {
              "value": "your values here"
            },
            "image": {
              "value": "<image mediaid=\"{ANOTHER-MEDIA-GUID}\" />",
              "src": "https://your-sitecore-instance/-/media/path-to-another-image.webp",
              "alt": ""
            },
            "link": {
              "text": "your link text here",
              "url": "https://your-link-url-here",
              "target": null
            }
          }
        ]
      }
    }
  }
}
```

# this query retrieves a datasource item and its nested fields using fragments for reusability

# Results Example with Fragments

```json
{
  "data": {
    "item": {
      "id": "GUID of the datasource item",
      "name": "Card Datasource",
      "introTitle": {
        "value": "Your values here"
      },
      "text": {
        "value": "Your values here"
      },
      "cards": {
        "targetItems": [
          {
            "id": "GUID of the linked item",
            "name": "name of the linked item",
            "introTitle": {
              "value": "your values here"
            },
            "text": {
              "value": "your values here"
            },
            "image": {
              "value": "<image mediaid=\"{MEDIA-GUID}\" />",
              "src": "https://your-sitecore-instance/-/media/path-to-your-image.webp"
            },
            "link": {
              "text": "your link text here",
              "url": "https://your-link-url-here"
            }
          },
          {
            "id": "GUID of another linked item",
            "name": "name of another linked item",
            "introTitle": {
              "value": "your values here"
            },
            "text": {
              "value": "your values here"
            },
            "image": {
              "value": "<image mediaid=\"{ANOTHER-MEDIA-GUID}\" />",
              "src": "https://your-sitecore-instance/-/media/path-to-another-image.webp"
            },
            "link": {
              "text": "your link text here",
              "url": "https://your-link-url-here"
            }
          }
        ]
      }
    }
  }
}
```

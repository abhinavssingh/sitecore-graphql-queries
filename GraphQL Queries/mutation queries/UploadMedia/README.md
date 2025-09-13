## Upload a media

Uploading a media through authoring api is a complex process.

- Obtaining an Additional Access Token using HTTP Request
-                or
- Obtaining Access Token using Sitecore CLI
- Create presignedUploadUrl using Authoring Playground
-                or
- Create presignedUploadUrl using HTTP Reuest
- Upload a media using HTTP Request

---

## Table of Contents

- [Obtaining an Access Token](#obtaining-an-access-token)
- [Obtaining an Additional Access Token (Optional)](#obtaining-an-additional-access-token-optional)
- [Authorizing the GraphQL IDE](#authorizing-the-graphql-ide)
- [Authorizing HTTP Requests](#authorizing-http-requests)
- [Create presignedUploadUrl using Authoring Playground](#create-presigneduploadurl-using-authoring-playground)
- [Create presignedUploadUrl using HTTP Request](#create-presigneduploadurl-using-http-request)
- [Upload media using HTTP Request](#upload-media-using-http-request)

---

## Obtaining an Access Token

1. Log in to your XM Cloud environment:
   ```sh
   dotnet sitecore cloud login
   ```
2. After login, copy the `accessToken` value from `./sitecore/user.json`.
3. Store this token for use in authorization headers.

---

## Obtaining an Additional Access Token (Optional)

1. Create an [automation client](https://doc.sitecore.com/xmc/en/developers/xm-cloud/manage-client-credentials-for-an-xm-cloud-organization-or-environment.html#create-an-automation-client-for-an-xm-cloud-environment) for your environment.
2. Request a Bearer token using `curl`:
   ```sh
   curl --location --request POST '<authority-url>/oauth/token' \
     --header 'Content-Type: application/x-www-form-urlencoded' \
     --data-urlencode 'client_id=<your-client-id>' \
     --data-urlencode 'client_secret=<your-client-secret>' \
     --data-urlencode 'audience=<audience-url>' \
     --data-urlencode 'grant_type=client_credentials'
   ```
   - Replace placeholders with values from `.sitecore/user.json`.
3. Copy the `access_token` value from the response and store it.
4. **Note:** The `expires_in` property indicates token validity. Request a new token after expiration.

## results

```
{
    "access_token": "token value",
    "scope": "xmcloud.cm:admin xmcpub.queue:r xmcpub.jobs.t:r xmcpub.jobs.t:w xmcdata.items.t:r xmcdata.prvds.t:rc xmcdata.prvds.t:r xmcdata.prvds.t:w xmcdata.prvds.t:l",
    "expires_in": 59460,
    "token_type": "Bearer"
}
```

---

## Authorizing the GraphQL IDE

1. Open the IDE in your browser:
   ```
   https://<your-server>/sitecore/api/authoring/graphql/ide/
   ```
2. In the IDE's HTTP Headers tab (lower-left pane), add:
   ```json
   {
     "Authorization": "Bearer <access-token>"
   }
   ```
3. Ensure the endpoint is:
   ```
   https://<your-instance>/sitecore/api/authoring/graphql/v1/
   ```
4. Test with a query:
   ```graphql
   query {
     sites {
       name
     }
   }
   ```
   - A successful response returns a list of your websites.

---

## Authorizing HTTP Requests

Include the Authorization header in your HTTP requests:

```http
Authorization: Bearer <access-token>
```

**Example using curl:**

```sh
curl -H "Authorization: Bearer <access-token>" \
     https://<your-instance>/sitecore/api/authoring/graphql/v1/
```

---

## Create presignedUploadUrl using Authoring Playground

Query is mentioned in UploadMedia.gql

## results

```
{
  "data": {
    "uploadMedia": {
      "presignedUploadUrl": "https://your-instance-url/sitecore/api/v1/authoring/media/upload?token=<random-token-value>"
    }
  },
  "extensions": {}
}
```

## Create presignedUploadUrl using HTTP Request

```sh
curl --location 'https://<your-instance>/sitecore/api/authoring/graphql/v1' \
--header 'Content-Type: application/json' \
--header 'Authorization: bearer <access-token>' \
--data '{"query":"mutation {\r\n  # The itemPath parameter should not include the Sitecore media library obsolete path\r\n  # The media item name should be included in the itemPath\r\n  uploadMedia(input: { itemPath: \"Default Website/SitecoreXM_Test\" }) {\r\n    presignedUploadUrl\r\n  }\r\n}\r\n","variables":{}}'
```

## results

```
{
    "data": {
        "uploadMedia": {
            "presignedUploadUrl": "https://your-instance-url/sitecore/api/v1/authoring/media/upload?token=<random-token-value>"
        }
    },
    "extensions": {
        "tracing": {
            "version": 1,
            "startTime": "2025-09-12T18:16:41.7672486Z",
            "endTime": "2025-09-12T18:16:41.7679162Z",
            "duration": 667600,
            "parsing": {
                "startOffset": 10400,
                "duration": 3200
            },
            "validation": {
                "startOffset": 21400,
                "duration": 2900
            },
            "execution": {
                "resolvers": [
                    {
                        "path": [
                            "uploadMedia"
                        ],
                        "parentType": "Mutation",
                        "fieldName": "uploadMedia",
                        "returnType": "UploadMediaPayload",
                        "startOffset": 78800,
                        "duration": 533800
                    },
                    {
                        "path": [
                            "uploadMedia",
                            "presignedUploadUrl"
                        ],
                        "parentType": "UploadMediaPayload",
                        "fieldName": "presignedUploadUrl",
                        "returnType": "String",
                        "startOffset": 641100,
                        "duration": 6500
                    }
                ]
            }
        }
    }
}
```

---

## Upload media using HTTP Request

```sh
curl --location 'presignedUploadUrl' \
--header 'Authorization: Bearer <access-token>' \
--form 'File=@<path_to_your_file>'

```

## results

```
{
    "Id": "c0edcb20-9be8-4777-87dc-ac7326f46e04",
    "Name": "SitecoreXM_Test",
    "ItemPath": "/sitecore/media library/Default Website/SitecoreXM_Test"
}
```

---

## References

- [XM Cloud Authoring](https://doc.sitecore.com/xmc/en/developers/xm-cloud/walkthrough--enabling-and-authorizing-requests-to-the-authoring-and-management-api.html)
- [XM Cloud Automation Client](https://doc.sitecore.com/xmc/en/developers/xm-cloud/manage-client-credentials-for-an-xm-cloud-organization-or-environment.html#create-an-automation-client-for-an-xm-cloud-environment)

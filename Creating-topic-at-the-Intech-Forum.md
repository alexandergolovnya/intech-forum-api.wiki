To create new topic you should make POST request to the http://[host]:[port]/forum/api/topics

Parameters are transmitted via Request Payload at JSON format.

| Parameter name | Parameter name | Parameter type | Parameter requirement | Parameter uniqueness |
| --- | --- | --- | --- | --- |
| title | Title of a topic | String | Required | Unique |
| description | Description of a topic | String | Optional | Not |

Example of the request to create a topic:
```json
{
  "title": "Topic title",
  "description": "Topic description"
}
```
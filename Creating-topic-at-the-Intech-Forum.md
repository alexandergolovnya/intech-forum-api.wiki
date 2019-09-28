## Creating topic at the Intech Forum

To create new topic you should make POST request to the http://[host]:[port]/forum/api/topics

Parameters are transmitted via Request Payload at JSON format.

```json
{
  "title"        : <Topic title>,
  "description"  : <Topic description>
}
```
Where:
* title - string, required and unique param, represents title of the topic
* description - string, optional param, represents title of the topic

Example of the request of creation a topic:
```json
{
	"title": "Topic title",
	"description": "Topic description"
}
```
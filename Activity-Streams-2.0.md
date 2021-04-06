Activity stream is a format specification to describe activities in a human-friendly but machine-processable format.

A sample activity  from w3c activity stream documentation and its JSON representation is below:

Activity: "Martin Smith added an article to the blog 'Martin's Blog' at 3:04 PM UTC on February 10, 2015."

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Martin added an article to his blog",
  "type": "Add",
  "published": "2015-02-10T15:04:55Z",
  "actor": {
   "type": "Person",
   "id": "http://www.test.example/martin",
   "name": "Martin Smith",
   "url": "http://example.org/martin",
   "image": {
     "type": "Link",
     "href": "http://example.org/martin/image.jpg",
     "mediaType": "image/jpeg"
   }
  },
  "object" : {
   "id": "http://www.test.example/blog/abc123/xyz",
   "type": "Article",
   "url": "http://example.org/blog/2011/02/entry",
   "name": "Why I love Activity Streams"
  },
  "target" : {
   "id": "http://example.org/blog/",
   "type": "OrderedCollection",
   "name": "Martin's Blog"
  }
}
```

For more information and examples see [Activity Streams 2.0](https://www.w3.org/TR/2017/REC-activitystreams-core-20170523/) documentation.



https://www.w3.org/TR/2017/REC-activitystreams-core-20170523/
# JSON Path
REST projects can be configured to use JSON Path as a response strategy. The incoming request will match a predefined JSON Path definition for a mocked response. The mocked response's JSON Path that matches the incoming request will be chosen as the response.

A default mocked response can be configured in case the incoming request would not match any of the defined JSON Paths in the mocked responses.

## Example

### Request
```json
{
  "store": {
    "book": [
      {
        "category": "fiction",
        "author": "J. K. Rowling",
        "title": "Harry Potter and the Philosopher's Stone",
        "isbn": "0-747-53274-5",
        "price": 5.99
      },
      {
        "category": "fiction",
        "author": "Herman Melville",
        "title": "Moby Dick",
        "isbn": "0-553-21311-3",
        "price": 8.99
      },
      {
        "category": "fiction",
        "author": "J.R.R. Tolkien",
        "title": "The Lord of the Rings",
        "isbn": "0-395-19395-8",
        "price": 22.99
      }
    ],
    "games": {
      "title": "World Of Warcraft",
      "developer": "Blizzard",
      "price": 19.95
    }
  },
  "expensive": 10
}
```

### JSON Path

The following expression will be matched if the incoming JSON has a book author named Nigel Rees.
```
$.store.book[?(@.author == 'Nigel Rees')]
```

The next expression will be matched if the incoming JSON has a book with a lower price of 10.
```
$.store.book[?(@.price < 10)]
```

The final expression will be matched if expensive is equal to 10
```
$.[?(@.expensive == 10)]
```
[json api](https://jsonapi.org/format/)

# Document Structure

## Top Level - 至少有下面其中一項

//MUST 
data - the document’s “primary data”  
必須要有 
1. a single resource object - a single resource identifier object / null


```
//Resource Objects
MUST  
1. id (string)
2. type (string)
MAY 
1. attributes
2. relationships
3. links
4. meta

{
  "data": {
    "type": "articles",
    "id": "1",
    "attributes": {
      // ... this article's attributes
    },
    "relationships": {
      // ... this article's relationships
    }
  }
}

{
  "data": {
    "type": "articles",
    "id": "1"
  }
}
```

2. an array of resource objects - an array of resource identifier objects, or an empty array ([])



errors - an array of error objects  
meta - a meta object that contains non-standard meta-information  

//MAY 
jsonapi - an object describing the server’s implementation  
links - a links object related to the primary data  
或許會有
1. self -  the link that generated the current response document.
2. related -  a related resource link when the primary data represents a resource relationship

included - an array of resource objects that are related to the primary data and/or each other 





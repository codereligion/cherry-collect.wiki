All methods of ```Collections2``` which return implementations of Collections are "live views". This means any operation on such a view causes the underlying collection to be filtered and/or transformed. The usual fix to this problem is to directly copy the result into a new collection.


```java
// each call to size causes the filter (predicate) to be applied to all elements, which means the time complexity is O(n)
Collections2.filter(input, predicate).size();

// since this is a copy of the live view, the size call has the complexity of the implementation the elements where copied into, meaning O(1)
new ArrayList<String>(Collections2.filter(input, predicate)).size();
```

Since the later version of the examples from above is not very elegant and still creates quite a few objects just to disregard the in the next moment, it is not the most ideal way to filter and transform one collection into another.
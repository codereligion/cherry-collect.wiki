The all methods of ```Collections2``` which return implementations of Collections are "live views". This means any operation on such a view causes the underlying collection to be filtered and or transformed. The usual fix to this problem is to directly copy the result into a new collection.


```
List<String> bad = Collections2.filter(input, predicate);

// each call to size causes the filter (predicate) to be applied to all elements meaning a time complexity of O(n)
bad.size();

List<String> better = new ArrayList<>(Collections2.filter(input, predicate));

// since this is a copy of the live view, the size call has the complexity of the implementation the elements where copied into, meaning O(1)
better.size();
```
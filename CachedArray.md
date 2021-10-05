CachedArray is an integer-only (size_t) indexed array of any type. It is cached by  LruClockCache but accepts only size_t indexing and implements cache-line concept to load multiple data into memory at once. Having a cache line size of 2k elements boosts performance when a row of pixel values are required at once. CachedArray has methods for multiple value update: getSubArray and setSubArray. These methods reduce number of unordered_map lookups by line-size times and lets user load/store line-size elements at once possibly in parallel in the cache miss functions.

Here, cache miss functions work with vector of values and a cache-line key as a start point. CachedArray expects user to do the data updates in these functions with stride of cache line width to not overlap with any unique key. Example:

```
     Function parameter: cache_line_key
     For i from 0 to cacheLineWidth
         index = cache_line_key*cacheLineWidth + i;
         use index as normal key

     If this is read-miss, return vector of values
     If this is write-miss, update from vector values
```

Extra book-keeping for the cache line makes random-access performance bad. Improves only high-data-reuse scenarios with many sequential accesses and only through setSubArray & getSubArray functions. For chaotic access patterns, normal cache (LruClockCache) should be used and its bandwidth would depend on the sizeof value type. For 32bit integer values and low end system, its around 110MB/s. So, several kB per object would catch max RAM bandwidth in random access pattern.
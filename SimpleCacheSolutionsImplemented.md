## Code Review

You are reviewing the following code submitted as part of a task to implement an item cache in a highly concurrent application. The anticipated load includes: thousands of reads per second, hundreds of writes per second, tens of concurrent threads.
Your objective is to identify and explain the issues in the implementation that must be addressed before deploying the code to production. Please provide a clear explanation of each issue and its potential impact on production behaviour.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.function.Supplier;

public class SimpleCache<K, V> {

    private final ConcurrentHashMap<K, CacheEntry<V>> cache = new ConcurrentHashMap<>();
    private final long ttlMs = 60000; // 1 minute

    public static class CacheEntry<V> {
        private final V value;
        private final long timestamp;

        public CacheEntry(V value, long timestamp) {
            this.value = value;
            this.timestamp = timestamp;
        }

        public V getValue() { return value; }
        public long getTimestamp() { return timestamp; }
    }

    public void put(K key, V value) {
        cache.put(key, new CacheEntry<>(value, System.currentTimeMillis()));
    }

    public V get(K key) {
        CacheEntry<V> entry = cache.get(key);
        if (entry != null) {
            // If the entry is still within TTL, return the value
            if (System.currentTimeMillis() - entry.getTimestamp() < ttlMs) {
                return entry.getValue();
            } else {
                // If the entry is expired, remove it from the cache
                // This prevents expired items from staying in memory forever
                cache.remove(key, entry);
            }
        }
        return null;
    }

    public int size() {
        return cache.size();
    }

    /*
     * This method prevents multiple threads from loading the same value at the same time.
     * The first thread creates a placeholder (CompletableFuture).
     * Other threads wait on the same future instead of calling the loader again.
     */
    public V getOrLoad(K key, Supplier<V> loader) {

        @SuppressWarnings("unchecked")
        CacheEntry<Object> existing = (CacheEntry<Object>) cache.get(key);

        if (existing != null) {
            // If the cached entry is not expired, return it
            if (System.currentTimeMillis() - existing.getTimestamp() < ttlMs) {
                Object val = existing.getValue();

                // If the value is still being loaded, wait for it
                if (val instanceof CompletableFuture) {
                    return ((CompletableFuture<V>) val).join();
                }

                return (V) val;
            } else {
                // Remove expired entry before loading again
                cache.remove(key, (CacheEntry<V>) (CacheEntry<?>) existing);
            }
        }

        // Create a future that represents the value being loaded
        CompletableFuture<V> createdFuture = new CompletableFuture<>();

        CacheEntry<V> winner = cache.compute(key, (k, cur) -> {
            // If there is no entry or it is expired, store the future
            if (cur == null || System.currentTimeMillis() - cur.getTimestamp() >= ttlMs) {
                @SuppressWarnings("unchecked")
                V futureAsValue = (V) (Object) createdFuture;
                return new CacheEntry<>(futureAsValue, System.currentTimeMillis());
            }
            return cur;
        });

        Object storedValue = winner.getValue();

        // If this thread created the future, it is responsible for loading the value
        if (storedValue == createdFuture) {
            try {
                V loadedValue = loader.get();
                createdFuture.complete(loadedValue);

                // Replace the future with the actual value once loading is done
                cache.put(key, new CacheEntry<>(loadedValue, System.currentTimeMillis()));
                return loadedValue;
            } catch (Throwable t) {
                // If loading fails, remove the entry so it can be retried later
                createdFuture.completeExceptionally(t);
                cache.remove(key, (CacheEntry<V>) (CacheEntry<?>) winner);
                throw t;
            }
        }

        // Another thread is already loading the value, so wait for it
        if (storedValue instanceof CompletableFuture) {
            return ((CompletableFuture<V>) storedValue).join();
        }

        return (V) storedValue;
    }
}


//Code Review:
//Expired items are never removed from the cache; they remain in memory even after they are no longer valid.
//        Impact: Memory usage keeps increasing and can eventually crash the application.
//
// Cache cleanup happens only when a key is read; unused expired entries are never cleaned.
//Impact: Old data stays in memory and reduces cache efficiency over time.
//
// The expiration logic uses system clock time, which can change unexpectedly.
//Impact: Cache entries may expire too early or too late, causing unpredictable behavior.
//
// There is no limit on the cache size, so entries can grow without control.
//        Impact: Continuous writes can lead to high memory usage and OutOfMemory errors.
//
// The expiration check and value access are not fully atomic despite using a concurrent map.
//        Impact: Under heavy concurrency, stale or inconsistent data may be returned.
//
// Multiple threads may recompute the same value when an entry expires at the same time.
//        Impact: This can overload downstream systems and cause latency spikes.
```

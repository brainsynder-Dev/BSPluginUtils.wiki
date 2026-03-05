## ListPager

A paginated `ArrayList` that splits its contents into fixed-size pages.

```java
// 5 items per page, pre-populated
ListPager<String> pager = new ListPager<>(5, "A", "B", "C", "D", "E", "F", "G");

pager.totalPages();        // 2
pager.getContentLimit();   // 5
pager.exists(1);           // true
pager.exists(3);           // false

List<String> page1 = pager.getPage(1); // ["A","B","C","D","E"]
List<String> page2 = pager.getPage(2); // ["F","G"]
```

Since `ListPager` extends `ArrayList`, standard list operations work normally:

```java
pager.add("H");
pager.remove("A");
pager.size();
```

### Typical paginated-command pattern

```java
ListPager<String> homes = new ListPager<>(8, homeNames);
int page = 1; // from command argument

if (!homes.exists(page)) {
    sender.sendMessage("§cPage " + page + " doesn't exist (max " + homes.totalPages() + ").");
    return;
}

for (String name : homes.getPage(page)) {
    sender.sendMessage("§a- " + name);
}
sender.sendMessage("§7Page " + page + "/" + homes.totalPages());
```

---

## ExpireHashMap

A hash map where each entry has its own expiration time. Expired entries are evicted lazily on any read or write operation.

```java
ExpireHashMap<String, String> sessions = new ExpireHashMap<>();

// Store for 30 seconds
sessions.put("player123", "session_token", 30, TimeUnit.SECONDS);

// Standard map operations (expired entries are removed first)
String token = sessions.get("player123");   // null if expired
boolean active = sessions.containsKey("player123");
sessions.removeKey("player123");
sessions.size();                             // excludes expired entries

// View all non-expired data
Map<String, String> snapshot = sessions.asMap();
Set<String> keys = sessions.keySet();
Collection<String> values = sessions.values();

// Clear everything (including unexpired)
sessions.clear();

// Rebuild the internal priority queue (call after bulk operations)
sessions.collect();
```

> **Note:** Expiry delay must be > 0. `TimeUnit.NANOSECONDS` through `TimeUnit.DAYS` all work.

---

## RandomCollection

A weighted collection for probability-based random selection.<br>
Items with higher weights are selected more often.

### Building and drawing

```java
RandomCollection<String> loot = new RandomCollection<>();
loot.add(60, "wood");      // 60% weight
loot.add(30, "stone");     // 30% weight
loot.add(10, "diamond");   // 10% weight

String drop = loot.next();         // weighted random pick
String removed = loot.nextRemove(); // pick and remove (no replacement)
```

### Default weight

```java
loot.add("iron");      // weight = 50 (default)
```

### Building from a collection

```java
// All items get equal weight (50)
RandomCollection<String> rc = RandomCollection.fromCollection(names);

// Custom equal weight
RandomCollection<String> rc = RandomCollection.fromCollection(names, 25);
```

### One-shot random pick

```java
// Pick one element from a list (equal weight)
String winner = RandomCollection.randomize(playerNames);

// Pick one element with a specific weight applied equally
String winner = RandomCollection.randomize(playerNames, 75);
```

### Utility methods

```java
loot.values();    // Collection<E> of all elements (ignores weights)
loot.getSize();   // number of distinct entries
loot.isEmpty();   // true if no entries
```

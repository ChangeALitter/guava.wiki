Welcome to the guava wiki!
# 1.collect
## 为什么要有不可变集合
(1) guava实现的不可变集合不支持NULL值，如果要支持可以用Collections.unmodifiableList.
(2) 当不希望改变一个集合或希望一个集合保持不变，用不可变集合是一种很好的defensively copy.
## 怎样使用不可变集合
(1) copyOf：ImmutableSet => ImmutableList O(constant time)
ImmutableSet.copyOf(set)
(2) of
ImmutableSet.of("a","b","c) or ImmutableMap.of("a",1,"b",2,"c",3)
(3) Builder
 public static final ImmutableSet<MyEvent> GOOD_EVENT = ImmutableSet.<MyEvent>builder()
            .add(new MyEvent(1, "game"))
            .build();
note:
    除了有序集合，在构建时有序
     var immutableSet = ImmutableSet.of("a","b","c","b","a","d","a");
        var iterator = immutableSet.iterator();
        while (iterator.hasNext()) {
            System.out.println(iterator.next());
        }
     result:
        a b c d
## detail
1.ImutableMultimap 一个键对应多个值，其子类有：ImmutableSetMultimap 一个键对应多个值，但值是不同的（set集合）;ImmutableListMultimap 一个键对应多个值，但值是允许重复的（list集合）。
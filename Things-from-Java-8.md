# Things from Java 8
## 1. default method:
### e.g., Collection Interface: 
removeIf
// filter a predicate which returns {@code true} for elements to be removed

    default boolean removeIf(Predicate<? super E> filter) {
        Objects.requireNonNull(filter);
        boolean removed = false;
        final Iterator<E> each = iterator();
        while (each.hasNext()) {
            if (filter.test(each.next())) {
                each.remove();
                removed = true;
            }
        }
        return removed;
    }
##Iterator
任意需要iterator的数据结构，都要自己实现一个内部 class 实现 Iterator 接口, 

    _private class Itr implements Iterator<E> { //to-do}_

数据结构class 将返回这个内部Iterator的一个instance。

    public Iterator<E> iterator() {
        return new Itr();
    }

##ArrayList, 

默认扩容是，增加两倍容量--》 三倍。

    int newCapacity = oldCapacity + (oldCapacity >> 1);

ArrayList 删除元素， boolean remove(Object) 和 E remove(int index) 复杂度是 O（n）的

    public E remove(int index) {
        rangeCheck(index);

        modCount++;
        E oldValue = elementData(index);

        int numMoved = size - index - 1;
        if (numMoved > 0)
            System.arraycopy(elementData, index+1, elementData, index,
                             numMoved);
        elementData[--size] = null; // clear to let GC do its work

        return oldValue;
    }


## random access

_from wiki or java doc_

In data structures, direct access implies the ability to access any entry in a list in constant time (independent of its position in the list and of list's size). Very few data structures can guarantee this, other than arrays (and related structures like dynamic arrays). Direct access is required, or at least valuable, in many algorithms such as binary search, integer sorting or certain versions of sieve of Eratosthenes.[3]

Other data structures, such as linked lists, sacrifice direct access to permit efficient inserts, deletes, or reordering of data. Self-balancing binary search trees may provide an acceptable compromise, where access time is not equal for all members of a collection, but the maximum time to retrieve a given member grows only logarithmically with its size.

<java doc>
As a rule of thumb, a List implementation should implement this interface if, for typical instances of the class, this loop:

     for (int i=0, n=list.size(); i < n; i++)
         list.get(i);
 
runs faster than this loop:

     for (Iterator i=list.iterator(); i.hasNext(); )
         i.next();
 
All Known Implementing Classes:
    **ArrayList, AttributeList, CopyOnWriteArrayList, RoleList, RoleUnresolvedList, Stack, Vector **

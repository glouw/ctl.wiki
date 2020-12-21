```C
#include <set.h>
```

The CTL `set`, analogous to the STL `std::set`, is a container specializing in unique key value pairs with `O(log2N)` lookup, insertion, and deletion times. The `set` is implemented as a red-black tree, and pointers to elements within a `set` remain valid as new elements are inserted and erased into and from a `set`. The `set` container also includes conventional mathematical functions, such as intersections and differences.

```C
typedef struct B
{
    struct B* l;
    struct B* r;
    struct B* p;
    T key;
    int color; // RED 0, BLK 1.
}
B;

typedef struct A
{
    B* root;
    int (*compare)(T*, T*);
    void (*free)(T*);
    T (*copy)(T*);
    size_t size;
}
A;

typedef struct I
{
    void (*step)(struct I*);
    B* end;
    B* node;
    T* ref;
    B* next;
    int done;
}
I;

static inline B*
JOIN(A, begin)(A* self);

static inline B*
JOIN(A, end)(A* self);

static inline int
JOIN(A, empty)(A* self);

static inline A
JOIN(A, init)(int _compare(T*, T*));

static inline B*
JOIN(A, find)(A* self, T key);

static inline int
JOIN(A, count)(A* self, T key);

static inline int
JOIN(A, contains)(A* self, T key);

static inline B*
JOIN(A, insert)(A* self, T key);

static inline void
JOIN(A, erase)(A* self, T key);

static inline void
JOIN(A, clear)(A* self);

static inline void
JOIN(A, free)(A* self);

static inline void
JOIN(A, swap)(A* self, A* other);

static inline void
JOIN(I, step)(I* self);

static inline I
JOIN(I, range)(B* begin, B* end);

static inline I
JOIN(I, each)(A* a);

static inline int
JOIN(A, equal)(A* self, A* other, int _equal(T*, T*));

static inline A
JOIN(A, copy)(A* self);

static inline size_t
JOIN(A, remove_if)(A* self, int (*_match)(T*));

static inline A
JOIN(A, intersection)(A* a, A* b);

static inline A
JOIN(A, union)(A* a, A* b);

static inline A
JOIN(A, difference)(A* a, A* b);

static inline A
JOIN(A, symmetric_difference)(A* a, A* b);
```

## Example 1: Storing and Summing a Sorted Set of Random Integers
A `set` stores its elements in order by relation of a `key_compare` function. The `key_compare` function must return `-1` upon comparison if less, `1` if greater, and `0` if equal. Similar the `vec` example, a `set` is naturally always sorted, and therefor has no sort function.

```C
#include <stdio.h>

#define P
#define T int
#include <set.h>

int key_compare(int* a, int* b)
{
    return (*b == *a) ? 0 : (*b < *a) ? -1 : 1;
}

int main(void)
{
    set_int a = set_int_init(key_compare);
    for(int i = 0; i < 32; i++)
        set_int_insert(&a, rand() % 1024);
    int sum = 0;
    int index = 0;
    foreach(set_int, &a, it, 
        printf("%2d: %4d\n", index, *it.ref);
        sum += *it.ref;
        index += 1;
    )   
    printf("%d\n", sum);
    set_int_free(&a);
}
```
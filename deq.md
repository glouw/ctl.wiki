```C
#include <deq.h>
```

The CTL `deq`, analogous to the STL `std::<deque>`, is a container specializing in paged allocations. A `deq` can be used in place of a `vec` when `push_front` and `pop_front` is desired, or when the collection of elements is large enough to warrant a copy-free reallocation less prone to receiving the C equivalent of a `bad_alloc`. The performance of a `deq` is similar to that of a `vec` with `O(1)` access time to elements within the `deq`, but does not guarantee a contiguous array of elements like that of a `vec`. Pointers to elements within a `deq` are valid as the `deq` grows with `push_back` and `push_front`, but invalidated when an element is inserted or erased from the middle of the `deq`.

```C
typedef struct B
{
    T value[DEQ_BUCKET_SIZE];
    int16_t a;
    int16_t b;
}
B;

typedef struct A
{
    void (*free)(T*);
    T (*copy)(T*);
    B** pages;
    size_t mark_a;
    size_t mark_b;
    size_t capacity;
    size_t size;
}
A;

typedef struct I
{
    void (*step)(struct I*);
    A* container;
    T* ref;
    size_t index;
    size_t index_next;
    size_t index_last;
    int done;
}
I;

static inline int
JOIN(A, empty)(A* self);

static inline A
JOIN(A, init)(void);

static inline B**
JOIN(A, first)(A* self);

static inline B**
JOIN(A, last)(A* self);

static inline T*
JOIN(A, at)(A* self, size_t index);

static inline T*
JOIN(A, front)(A* self);

static inline T*
JOIN(A, back)(A* self);

static inline T*
JOIN(A, begin)(A* self);

static inline T*
JOIN(A, end)(A* self);

static inline void
JOIN(A, set)(A* self, size_t index, T value);

static inline void
JOIN(A, alloc)(A* self, size_t capacity, size_t shift_from);

static inline void
JOIN(A, push_front)(A* self, T value);

static inline void
JOIN(A, pop_front)(A* self);

static inline void
JOIN(A, push_back)(A* self, T value);

static inline void
JOIN(A, pop_back)(A* self);

static inline void
JOIN(A, erase)(A* self, size_t index);

static inline void
JOIN(A, insert)(A* self, size_t index, T value);

static inline void
JOIN(A, resize)(A* self, size_t size, T value);

static inline void
JOIN(A, assign)(A* self, size_t size, T value);

static inline void
JOIN(A, clear)(A* self);

static inline void
JOIN(A, free)(A* self);

static inline void
JOIN(A, swap)(A* self, A* other);

static inline A
JOIN(A, copy)(A* self);

static inline void
JOIN(A, sort)(A* self, int _compare(T*, T*));

static inline void
JOIN(I, step)(I* self);

static inline I
JOIN(I, range)(A* container, T* begin, T* end);

static inline I
JOIN(I, each)(A* a);

static inline size_t
JOIN(A, remove_if)(A* self, int (*_match)(T*));

static inline int
JOIN(A, equal)(A* self, A* other, int _equal(T*, T*));

static inline T*
JOIN(A, find)(A* self, T key, int _equal(T*, T*));
```

## Example 1: Storing, Sorting, and Summing Integers

A `deq` can inserted elements at the back of the container, like `vec`, but also supports fast element insertion at the front of the container:

```C
#include <stdlib.h>
#include <stdio.h>

#define P
#define T int
#include <deq.h>

int compare(int* a, int* b) { return *b < *a; }

int main(void)
{
    deq_int a = deq_int_init();
    for(int i = 0; i < 16; i++)
    {
        deq_int_push_back(&a, rand() % 1024);
        deq_int_push_front(&a, rand() % 1024);
    }
    deq_int_sort(&a, compare);
    int sum = 0;
    foreach(deq_int, &a, it)
    {
        printf("%d\n", *it.ref);
        sum += *it.ref;
    }
    printf("sum: %d\n", sum);
    deq_int_free(&a);
}
```

As per usual, `#define P` states no per-element cleanup is necessary once the `deq` is freed. A `deq` offers `O(1)` access time to any element within a `deq`, given access is performed with `_at`. The `foreach` statement above can be replaced with a conventional `for` loop:

```C
    int sum = 0;
    for(size_t i = 0; i < a.size; i++)
    {
        int* ref = deq_int_at(&a, i);
        printf("%d\n", *ref);
        sum += *ref;
    }
```

## Example 2: Queuing and Inspecting Strings

The `deq` container serves as an ideal double ended queue. By enqueuing random IP addresses to the back of a `deq`, the front of the `deq` can be popped, inspected, and re-inserted, all within `O(1)` time.

```C
#include <stdlib.h>
#include <stdio.h>
#include <limits.h>

#include <str.h>

#define T str
#include <deq.h>

int main(void)
{
    deq_str a = deq_str_init();
    for(size_t i = 0; i < 32; i++)
    {
        str ip = str_init("");
        size_t max = 4;
        for(size_t j = 0; j < max; j++)
        {
            char sub[16];
            sprintf(sub, "%03d", rand() % UINT8_MAX);
            str_append(&ip, sub);
            if(j != max - 1)
                str_append(&ip, ".");
        }
        deq_str_push_back(&a, ip);
    }
    str s = str_copy(deq_str_front(&a));
    deq_str_pop_front(&a);
    puts(str_c_str(&s));
    deq_str_push_front(&a, s);
    deq_str_free(&a);
}
```

The `deq_str` container omits the `#define P` directive, and inherits `_copy` and `_free` from the `str` type provided by the `#include <str.h>` line. At time of freeing, each `str` element of the `deq` is correctly freed.

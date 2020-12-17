```
#include <lst.h>
```

The CTL `lst`, analogous to the STL `std::list`, is a container specializing in element pointer validity. A `lst` maybe used in place of a `vec` when _all_ elements are consistently accessed and modified in batch operations (eg. with foreach). While slower to iterate than the [<vec.h> template](https://github.com/glouw/ctl/wiki/vec.h), pointers to list element remain valid as the list both grows in size, and sorted.

```
typedef struct B
{
    struct B* prev;
    struct B* next;
    T value;
}
B;

typedef struct A
{
    void (*free)(T*);
    T (*copy)(T*);
    B* head;
    B* tail;
    size_t size;
}
A;

typedef struct I
{
    void (*step)(struct I*);
    T* ref;
    B* begin;
    B* node;
    B* next;
    B* end;
    int done;
}
I;

static inline A
JOIN(A, init)(void)

static inline B*
JOIN(B, init)(T value)
    
static inline int
JOIN(A, empty)(A* self)

static inline T*
JOIN(A, front)(A* self)

static inline T*
JOIN(A, back)(A* self)

static inline B*
JOIN(A, begin)(A* self)

static inline B*
JOIN(A, end)(A* self)

static inline void
JOIN(A, disconnect)(A* self, B* node)

static inline void
JOIN(A, connect)(A* self, B* position, B* node, int before)

static inline void
JOIN(A, push_back)(A* self, T value)

static inline void
JOIN(A, push_front)(A* self, T value)

static inline void
JOIN(A, transfer)(A* self, A* other, B* position, B* node, int before)

static inline void
JOIN(A, erase)(A* self, B* node)

static inline void
JOIN(A, pop_back)(A* self)

static inline void
JOIN(A, pop_front)(A* self)

static inline void
JOIN(A, insert)(A* self, B* position, T value)

static inline void
JOIN(A, clear)(A* self)

static inline void
JOIN(A, free)(A* self)

static inline void
JOIN(A, resize)(A* self, size_t size, T value)

static inline void
JOIN(A, swap)(A* self, A* other)

static inline A
JOIN(A, copy)(A* self)

static inline void
JOIN(I, step)(I* self)

static inline I
JOIN(I, each)(A* a)

static inline void
JOIN(A, assign)(A* self, size_t size, T value)

static inline void
JOIN(A, reverse)(A* self)

static inline size_t
JOIN(A, remove_if)(A* self, int _equal(T*))

static inline void
JOIN(A, splice)(A* self, B* position, A* other)

static inline void
JOIN(A, merge)(A* self, A* other, int _compare(T*, T*))

static inline int
JOIN(A, equal)(A* self, A* other, int _equal(T*, T*))

static inline void
JOIN(A, sort)(A* self, int _compare(T*, T*))

static inline void
JOIN(A, unique)(A* self, int _equal(T*, T*))

static inline B*
JOIN(A, find)(A* self, T key, int _equal(T*, T*))
```

## Example 1: Storing, Sorting, and Summing Random Integers

```
#include <stdio.h>

#define P
#define T int
#include <lst.h>

int compare(int* a, int* b)
{
    return *b < *a;
}

int main(void)
{
    lst_int a = lst_int_init();
    for(int i = 0; i < 32; i++)
        lst_int_push_back(&a, rand() % 1024);
    lst_int_sort(&a, compare);
    int sum = 0;
    int index = 0;
    foreach(lst_int, &a, it, 
        printf("%2d: %4d\n", index, *it.ref);
        sum += *it.ref;
        index += 1;
    )   
    printf("%d\n", sum);
    lst_int_free(&a);
}
```
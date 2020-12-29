```C
#include <pqu.h>
```

The CTL `pqu`, analogous to the STL `std::priority_queue`, is a
container specializing in prioritized queue operations. A pqu can be
seen as a simplified `vec`, and therefor maintains all pointer validity
and memory contiguousness properties of a `vec`.


```C
static inline A
JOIN(A, init)(int _compare(T*, T*));

static inline void
JOIN(A, free)(A* self);

static inline T*
JOIN(A, front)(A* self);

static inline void
JOIN(A, push)(A* self, T value);

static inline void
JOIN(A, pop)(A* self);
```

## Example: Highest Priority Queuing

```C
#include <stdio.h>

#define P
#define T int
#include <pqu.h>

int compare(int* a, int* b)
{
    return *b < *a;
}

int main(void)
{
    pqu_int a = pqu_int_init(compare);
    for(int i = 0; i < 32; i++)
        pqu_int_push(&a, rand() % 1024);
    int sum = 0;
    int index = 0;
    while(!pqu_int_empty(&a))
    {
        int* x = pqu_int_top(&a);
        printf("%2d: %4d\n", index, *x);
        sum += *x;
        index += 1;
        pqu_int_pop(&a);
    }
    printf("%d\n", sum);
    pqu_int_free(&a);
}
```

```shell
gcc main.c -I ctl
```

Lower priority elements can be queued first by reversing the
comparison operator.
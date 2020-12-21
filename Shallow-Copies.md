CTL passes all types `T` by value to various container functions, giving an easy to use syntax for modifying a container with a single line:

```C
{
    vec_int_push_back(&a, 1); 
}
```

The following is valid:
```C
{
    int value = 1;
    vec_int_push_back(&a, value); 
}
```

But types with memory ownership, functions _consume_ (shallow copy) types with memory ownership:

```C
typedef struct { int* x; } digit;

digit
digit_init(int value)
{
    digit d = { malloc(sizeof(int)) };
    d.x = value;
    return d;
}

...

{
    digit d = digit_init(42);
    vec_digit_push_back(&a, d); 
}
```

`digit d` is copied by value (shallow copied) and inserted as a new element into the `vec` container. A free on `d` after its `insertion` will cause a `heap use after free` runtime fault, or potentially a `double free` runtime fault. Syntax `vec_int_push_back(&a, 1)`, where the function call and type resides on the same line, aids in preventing `heap use after free` runtime faults, or `double free` runtime faults with memory owner ship types, by conjoining the construction of the type with its container call, as below:

```C
{
    vec_digit_push_back(&a, digit_init(42));
}
```

All CTL functions are marked as static inline. Given compilation with `gcc` is done with optimization settings `-O1` or higher, superfluous copies by value will largely be eliminated. In summary, functions with type `T` (see below) _consume_ their type, and are best used with the single line syntax outlined above.

```C
static inline void
JOIN(A, resize)(A* self, size_t size, T value);

static inline void
JOIN(A, assign)(A* self, size_t size, T value);

static inline void
JOIN(A, push_back)(A* self, T value);

static inline void
JOIN(A, push_front)(A* self, T value);
```

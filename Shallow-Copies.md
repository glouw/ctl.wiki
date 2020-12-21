CTL passes all types `T` by value to various container functions. In terms of built-in types, this gives an easy to use syntax for modifying the container with a single line:

```C
{
    vec_int_push_back(&a, 1); 
}
```

Of course, the following is valid:
```C
{
    int value = 1;
    vec_int_push_back(&a, value); 
}
```

But in terms of types with memory ownership, functions "consume" (shallow copy) types with  ownership:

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

With the above syntax - however _useful_ type `digit` may be - `digit d` is copied by value (shallow copied) and inserted as a new element into the `vec` container. A clumsy free on `d` after its `insertion` will cause a `heap use after free` runtime fault, or potentially a `double free` runtime fault. Like `vec_int_push_back(&a, 1);`, where the function call and type resides on the same line, the defensive stance to prevent `heap use after free` runtime faults, or double free runtime faults, is to conjoin the construction of the type with its container call, as below:

```C
{
    vec_digit_push_back(&a, digit_init(42));
}
```

All CTL functions are marked as static inline, so given compilation with `gcc` is done with optimization settings `-O1` or higher, superfluous copies by value will largely be eliminated. 

To summarize, as a rule of thumb, functions with type `T` _consume_ their type. Functions included, are, but not limited to: 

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

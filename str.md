```C
#include <str.h>
```

The CTL `str`, analogous to the STL `std::string`, is a extension of `vec` of type `T` `char`. The implementation extends that of `vec`, and such inherits the functions defined in `vec`, with the key difference being that all instantiations of `vec_char` are replaced with `str`. The implementation in `str.h` is defined as:

```C
#define vec_char str
#define P
#define T char
#include <vec.h>
```

Strings ease the end user complexity of C-style strings (`char*`). All string
functions utilize a C-style string as their second argument for general ease of use.

The `str` type is null terminated under all circumstances, but, like a conventional `vec`,
member `size` can be referenced to determine the number of characters within a string,
excluding the null termination byte.

```C
static inline int
str_empty(str* self);

static inline char*
str_at(str* self, size_t index);

static inline char*
str_front(str* self);

static inline char*
str_back(str* self);

static inline char*
str_begin(str* self);

static inline char*
str_end(str* self);

static inline void
str_set(str* self, size_t index, char value);

static inline void
str_pop_back(str* self);

static inline void
str_wipe(str* self, size_t n);

static inline void
str_clear(str* self);

static inline void
str_free(str* self);

static inline void
str_fit(str* self, size_t capacity);

static inline void
str_reserve(str* self, const size_t capacity);

static inline void
str_push_back(str* self, char value);

static inline void
str_resize(str* self, size_t size, char value);

static inline void
str_assign(str* self, size_t size, char value);

static inline void
str_shrink_to_fit(str* self);

static inline char*
str_data(str* self);

static inline void
str_insert(str* self, size_t index, char value);

static inline void
str_erase(str* self, size_t index);

static inline void
str_sort(str* self, int _compare(char*, char*));

static inline str
str_copy(str* self);

static inline void
str_swap(str* self, str* other);

static inline void
str_it_step(str_it* self);

static inline str_it
str_it_range(char* begin, char* end);

static inline str_it
str_it_each(str* a);

static inline size_t
str_remove_if(str* self, int (*_match)(char*));

static inline str
str_init(const char* c_str);

static inline void
str_append(str* self, const char* s);

static inline void
str_insert_str(str* self, size_t index, const char* s);

static inline void
str_replace(str* self, size_t index, size_t size, const char* s);

static inline char*
str_c_str(str* self);

static inline size_t
str_find(str* self, const char* s);

static inline int
str_count(str* self, char c);

static inline size_t
str_rfind(str* self, const char* s);

static inline size_t
str_find_first_of(str* self, const char* s);

static inline size_t
str_find_last_of(str* self, const char* s);

static inline size_t
str_find_first_not_of(str* self, const char* s);

static inline size_t
str_find_last_not_of(str* self, const char* s);

static inline str
str_substr(str* self, size_t index, size_t size);

static inline int
str_compare(str* self, const char* s);

static inline int
str_key_compare(str* self, str* s);
```

# Example: Appending Strings

The second argument of string functions are of type `char*`, adding an element of flexibility
to various string operations: `str` types can append, or perform any other operation,
by using standard "quoted" strings, by referencing their `value` member directly, or by using
either `str_c_str()` or `str_data()` functions to access said `value` member.

```C
#include <stdio.h>
#include <str.h>

int main(void)
{
    str a = str_init("The");
    str b = str_init("C");
    str c = str_init("Library");
    str_append(&a, " ");
    str_append(&a, b.value); // Uses `char* value` directly.
    str_append(&a, " ");
    str_append(&a, "Template"); // Uses a C-style string directly.
    str_append(&a, " ");
    str_append(&a, str_c_str(&c)); // str_c_str returns `c.value`, same as str_data().
    puts(a.value);
    puts(str_c_str(&a));
    puts(str_data(&a));
    printf("1: using printf: %s\n", a.value);
    printf("2: using printf: %s\n", str_c_str(&a));
    printf("3: using printf: %s\n", str_data(&a));
    str_free(&a);
    str_free(&b);
    str_free(&c);
}
```

Like C++11, the `value` member is returned by both `str_c_str()` and `str_data()`,
and is always terminated with a null byte, regardless of the function called.

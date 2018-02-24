## Returning by const reference for large objects is better than hoping for copy elision:

```cpp
struct LargeStruct {
    int values[20480];
};

struct Container {
    LargeStruct s;

    const LargeStruct& ref() const { return s; }
    LargeStruct val() const { return s; }

};

int byValue(const Container& b, int i) {
    return b.val().values[i];
}

int byRef(const Container& b, int i) {
    return b.ref().values[i];
}
```
https://godbolt.org/g/6dsddx
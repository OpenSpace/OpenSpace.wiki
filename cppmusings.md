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

GCC 6.3 with -O3
```assembly
byValue(Container const&, int):
  push rbx
  mov edx, 81920
  movsx rbx, esi
  mov rsi, rdi
  sub rsp, 81920
  mov rdi, rsp
  call memcpy
  mov eax, DWORD PTR [rsp+rbx*4]
  add rsp, 81920
  pop rbx
  ret
byRef(Container const&, int):
  movsx rsi, esi
  mov eax, DWORD PTR [rdi+rsi*4]
  ret
```

Clang with -O3:
```assembly

```assembly
byValue(Container const&, int):
  push rbx
  mov edx, 81920
  movsx rbx, esi
  mov rsi, rdi
  sub rsp, 81920
  mov rdi, rsp
  call memcpy
  mov eax, DWORD PTR [rsp+rbx*4]
  add rsp, 81920
  pop rbx
  ret
byRef(Container const&, int):
  movsx rsi, esi
  mov eax, DWORD PTR [rdi+rsi*4]
  ret
```


https://godbolt.org/g/iTrsYU



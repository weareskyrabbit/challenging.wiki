# hello.grp
```
int main(void) {
  print "hello world";
  return 0;
}
```
# IR
```
Function{
  name:"main"
  type:INT
  blocks:[
    BasicBlock{
      name:"entry"
      instructions:[
        Print{
          String_{
            offset:0
            value:"hello world"
          }
        }
        Return{
        }
      ]
    }
  ]
}
```

# hello.ir
```
@c0 = "hello world"
@main = int(void) {
  entry:
    print @c0
    return 0
}
```
# hello.wc
```
0xdeadbeef
0x01000000  1
0x00000000  0
0x01000000  1
0x0c000000  12
0x6c6c6568  "hello world"
0x6f77206f
0x00646c72
0x01000000  1
0x02000000  2
0x30000000  print c0
0x02000000  return 0
```
# Memory
```
0x6c6c6568  "hello world"
0x6f77206f
0x00646c72
0x30000000  print c0
0x02000000  return 0
```
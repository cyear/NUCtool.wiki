### 0x0751：风扇模式

Universal Fan Control 要求 bit 6 (0x40) 清零

### 0x07C5 bit 7 = 1
TUXEDO 源码定义：
0x07C5 bit 7 = 使用独立 CPU/GPU 风扇表

### 0x07C6 bit 2 = 1

启用 0x0Fxx 风扇表

```text
┌────────────┬──────────────────────────┐
│ 地址       │ 含义                     │
├────────────┼──────────────────────────┤
│ 0x0F00     │ CPU End Temperature     │
│ 0x0F01     │ CPU End Temperature     │
│ ...        │ ...                      │
│ 0x0F0F     │ CPU End Temperature     │
├────────────┼──────────────────────────┤
│ 0x0F10     │ CPU Start Temperature   │
│ 0x0F11     │ CPU Start Temperature   │
│ ...        │ ...                      │
│ 0x0F1F     │ CPU Start Temperature   │
├────────────┼──────────────────────────┤
│ 0x0F20     │ CPU Fan Speed           │
│ 0x0F21     │ CPU Fan Speed           │
│ ...        │ ...                      │
│ 0x0F2F     │ CPU Fan Speed           │
└────────────┴──────────────────────────┘
```


### 致谢

1. https://github.com/tuxedocomputers/tuxedo-keyboard/blob/master/src/tuxedo_io/tuxedo_io.c
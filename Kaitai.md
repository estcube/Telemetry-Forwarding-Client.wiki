## Kaitai configuration explained

This page explains the main.ksy configuration. Other files use the same rules, but are less difficult!

### Meta

```
meta:
  id: main_kaitai
  endian: le
  imports:
    - common
    - obc
    - aocs
    - pcom
    - scom
    - eps
    - sp
    - st
```

* id is the name of the file once it is compiled
* little endian is used
* other .ksy files can be imported

### Sequence

```
seq:
  - id: dst
    type: u1
  - id: src
    type: u1
  - id: len
    type: u1
  - id: cmd
    type: u1
  - id: uuid
    size: 3
  - id: mode
    type: u1
  - id: common_data
    type: common
  - id: spec_data
    type:
      switch-on: src
      cases:
        0: broad
        1: mcs
        2: com
        3: eps
        4: obcs
        5: st
        6: sp
        7: sp
        8: sp
        9: sp
        10: sp
        11: sp
        12: nodes
        13: invalid_mac
  - id: crc
    type: u2
```

* id is used to give the attribute a name
* type designates the attribute type (custom types can be added)
* size is used when the value is a raw bite array
* common_data uses common.ksy sequence as its value
* spec_data stands for subssystem specific data and its type varies
* switch-on is a simple switch statement (uses attribute src as the value)

### Types

```
types:
 broad:
  seq:
   - id: broad
     type: u1
 mcs:
  seq:
   - id: mcs
     type: u1
 com:
  seq:
   - id: pcom
     type: pcom
   - id: scom
     type: scom
 obcs:
  seq:
   - id: obc
     type: obc
   - id: aocs
     type: aocs
 nodes:
  seq:
   - id: num
     type: u1
 invalid_mac:
  seq:
   - id: error
     type: u1
```

* custom types that are used in the sequence
* com and obcs use 2 other files
* broad, mcs, nodes and invalid_mac are not implemented

### For more information, check out Kaitai [[user guide|https://doc.kaitai.io/user_guide.html]]!


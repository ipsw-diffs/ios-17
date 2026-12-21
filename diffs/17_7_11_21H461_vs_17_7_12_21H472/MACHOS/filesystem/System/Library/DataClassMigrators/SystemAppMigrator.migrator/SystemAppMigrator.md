## SystemAppMigrator

> `/System/Library/DataClassMigrators/SystemAppMigrator.migrator/SystemAppMigrator`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`

```diff

-1270.140.2.0.0
-  __TEXT.__text: 0x8a9c
+1270.140.2.700.1
+  __TEXT.__text: 0x8a90
   __TEXT.__stubs: 0x654
   __TEXT.__objc_stubs: 0x1680
   __TEXT.__objc_methlist: 0x544

   __TEXT.__objc_methtype: 0x526
   __TEXT.__oslogstring: 0x142
   __TEXT.__unwind_info: 0x238
-  __DATA_CONST.__got: 0x4e8
+  __DATA_CONST.__got: 0x4e0
   __DATA_CONST.__const: 0x300
   __DATA_CONST.__cfstring: 0x15e0
   __DATA_CONST.__objc_classlist: 0x18

   - /usr/lib/libmis.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 153
-  Symbols:   228
+  Symbols:   227
   CStrings:  605
 
Symbols:
- _kMISValidationOptionAllowLaunchWarning
Functions:
~ sub_9944 -> sub_9950 : 520 -> 508
```

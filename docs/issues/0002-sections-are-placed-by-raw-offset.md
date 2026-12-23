---
id: 2
title: DescribeLoadedPeImage places sections by raw offset instead of VirtualAddress
status: open
symptom: for Gears 1 the code range is reported as 0x8216B200..0x82AF2C00; the code is at 0x82170000..0x82AF7A00
state_items: S001
tags: image,pe,xex
created: 2026-12-23
updated: 2026-12-23
---

`src/pe_image.cpp`, `DescribeLoadedPeImage`, computes each section's address as image base + the section header's field at
`+20` (`PointerToRawData`). The right field is `+12` (`VirtualAddress`): the image inside a XEX is already laid out by
`VirtualAddress`, which is why the loader copies it flat and moves nothing. `PointerToRawData` describes the linker's file.

## Example

Gears 1's `.text` has `VirtualAddress` `0x170000` and `PointerToRawData` `0x16B200`, `0x4E00` lower, so every section base
from there on is too low by `0x4E00` or more, and so is the code range. The title's `.pdata` lists 25,239 function starts:
23,747 hold a usual prologue at their own address in the flat image, 974 if the bytes are looked up by raw offset. Details:
[gears1-decomp `docs/notes/image.md`](https://github.com/SomeoneIsWorking/gears1-decomp/blob/main/docs/notes/image.md).
Marvel: Ultimate Alliance Gold has the same shape.

The bytes themselves are right, because the image is copied flat. What is wrong is `PeImageLayout::sections` and
`PeImageLayout::code`, and with them:

- `src/runtime.cpp`: the Xenia module's address range and the range watched for writes to code. The last `0x4E00` bytes
  of Gears' code are outside it, and `0x4E00` bytes of data before `.text` are inside.
- `src/xex_helpers.cpp`: it searches the code sections for the save/restore helpers.

No fault seen in a game has been traced to this.

## Fix

- Read `VirtualAddress`, and check the section's `VirtualAddress` + size against the image.
- `tests/contract_tests.cpp` builds a section whose `VirtualAddress` is not where its bytes are, and refuses an entry point
  that is only valid there. No retail image looks like that; the synthetic image must put the bytes at `VirtualAddress`.
- Correct the comment in `include/x360port/pe_image.hpp` and the evidence under S001 in `docs/project-state.md`. The
  earlier `MapPeImage` was wrong because it moved sections of an image that already had them in place.
- Gears 1 expects the wrong base in its tests (its issue 0181) and changes with its pin.

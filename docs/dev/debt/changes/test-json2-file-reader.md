# libSceJson2

## change [sce::Json::Parser file input]

- [sce::Json::Parser file input](../../../core/libs/prx/libSceJson2/Export.cpp) - allocator failures outside the file buffer and callback-read failure combinations remain incomplete. Buffer ownership and the read adapter follow `0x69c0` and `0x6b20`. `guest_json_file` substitutes the kernel file calls to inject failures. `guest_json_reader_equivalence` uses the guest kernel to read relative paths with a seven-byte buffer and checks parsed values and errors for empty, truncated and missing files.

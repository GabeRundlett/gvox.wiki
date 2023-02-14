# Getting Started

The main function that the consumer will be concerned with for now is just `gvox_blit_region(...)`.

## A Simple Example
### Main Function Setup with the Gvox Context
But first, let's write a simple contrived example that the consumer might write. We'll start by including gvox and constructing the context (of course, remembering to destroy it afterward)
```cpp
#include <gvox/gvox.h>

int main(void) {
    GvoxContext *gvox_ctx = gvox_create_context();

    // ...

    gvox_destroy_context(gvox_ctx);
}
```
Gvox has a context in order to provide the user with a handle for the object that contains the state such as emitted errors, and all the information needed to construct adapters.

### Retrieving an Adapter Handle
You can retrieve a handle to an existing (already "registered") adapter by calling `gvox_get_<adapter_type>_adapter(...)`
```cpp
GvoxAdapter *adapter = gvox_get_input_adapter(gvox_ctx, "adapter name");
```

Notice how I used wrote `input` in place of `<adapter_type>`. There are currently four different adapter types:
 * `input`
 * `output`
 * `parse`
 * `serialize`

### Creating a new Adapter Context
I can then use the resulting handle to create a new adapter context from it.
```cpp
GvoxAdapterContext *input_ctx = gvox_create_adapter_context(
    gvox_ctx, gvox_get_input_adapter(gvox_ctx, "adapter name"), &input_configuration);
```
The adapter context has now been initialized and can be used in the blit function.

We'll begin by grabbing some adapters to use, some of which may require a void pointer to a valid configuration struct:
```cpp
GvoxContext *gvox_ctx = gvox_create_context();

GvoxFileInputAdapterConfig i_config = {
    .filepath = "assets/test.vox",
    .byte_offset = 0,
};
GvoxColoredTextSerializeAdapterConfig s_config = {
    .non_color_max_value = 255,
};

GvoxAdapterContext *input_ctx = gvox_create_adapter_context(gvox_ctx, gvox_get_input_adapter(gvox_ctx, "file"), &i_config);
GvoxAdapterContext *output_ctx = gvox_create_adapter_context(gvox_ctx, gvox_get_output_adapter(gvox_ctx, "stdout"), NULL);
GvoxAdapterContext *parse_ctx = gvox_create_adapter_context(gvox_ctx, gvox_get_parse_adapter(gvox_ctx, "magicavoxel"), NULL);
GvoxAdapterContext *serialize_ctx = gvox_create_adapter_context(gvox_ctx, gvox_get_serialize_adapter(gvox_ctx, "colored_text"), &s_config);

// stuff with the contexts...

gvox_destroy_adapter_context(input_ctx);
gvox_destroy_adapter_context(output_ctx);
gvox_destroy_adapter_context(parse_ctx);
gvox_destroy_adapter_context(serialize_ctx);

gvox_destroy_context(gvox_ctx);
```
Of course, we'll destroy them after we're done using them.

### Using the blit function
Now, we do that one special function - `gvox_blit_region(...)` - by providing our contexts, as well as the desired range and channels to convert.
```cpp
GvoxRegionRange region_range = {
    .offset = {+0, +0, +0},
    .extent = {+8, +8, +8},
};

gvox_blit_region(
    input_ctx, output_ctx, parse_ctx, serialize_ctx,
    &region_range,
    GVOX_CHANNEL_BIT_COLOR |
        GVOX_CHANNEL_BIT_MATERIAL_ID |
        GVOX_CHANNEL_BIT_ROUGHNESS |
        GVOX_CHANNEL_BIT_TRANSPARENCY |
        GVOX_CHANNEL_BIT_EMISSIVITY);
```

This will dispatch a conversion of that region from the data provided by the input adapter, via the parse adapter into the format specified with the serialize adapter, out into the output adapter. In this example, it will parse the voxels from the coordinates `{0, 0, 0}` to `{7, 7, 7}` inclusive, and then print it to the console by piping the serialized "colored text" to the "stdout" output adapter.

### Summary

Below is the the full simple example, however, you may want to make your own adapters - in which case you should check out the [Adapter API guide](https://github.com/GabeRundlett/gvox/wiki/Adapter-API)!

Note: in C, we also need to `#include` the respective headers for the configuration structs necessary for the file input adapter, and the colored text serialize adapter.
```cpp
#include <gvox/gvox.h>

#include <gvox/adapters/input/file.h>
#include <gvox/adapters/serialize/colored_text.h>

int main(void) {
    GvoxContext *gvox_ctx = gvox_create_context();

    GvoxFileInputAdapterConfig i_config = {
        .filepath = "assets/test.vox",
        .byte_offset = 0,
    };
    GvoxColoredTextSerializeAdapterConfig s_config = {
        .non_color_max_value = 255,
    };

    GvoxAdapterContext *input_ctx = gvox_create_adapter_context(gvox_ctx, gvox_get_input_adapter(gvox_ctx, "file"), &i_config);
    GvoxAdapterContext *output_ctx = gvox_create_adapter_context(gvox_ctx, gvox_get_output_adapter(gvox_ctx, "stdout"), NULL);
    GvoxAdapterContext *parse_ctx = gvox_create_adapter_context(gvox_ctx, gvox_get_parse_adapter(gvox_ctx, "magicavoxel"), NULL);
    GvoxAdapterContext *serialize_ctx = gvox_create_adapter_context(gvox_ctx, gvox_get_serialize_adapter(gvox_ctx, "colored_text"), &s_config);

    GvoxRegionRange region_range = {
        .offset = {-0, -0, +0},
        .extent = {+8, +8, +8},
    };

    gvox_blit_region(
        input_ctx, output_ctx, parse_ctx, serialize_ctx,
        &region_range,
        GVOX_CHANNEL_BIT_COLOR |
            GVOX_CHANNEL_BIT_MATERIAL_ID |
            GVOX_CHANNEL_BIT_ROUGHNESS |
            GVOX_CHANNEL_BIT_TRANSPARENCY |
            GVOX_CHANNEL_BIT_EMISSIVITY);

    gvox_destroy_adapter_context(input_ctx);
    gvox_destroy_adapter_context(output_ctx);
    gvox_destroy_adapter_context(parse_ctx);
    gvox_destroy_adapter_context(serialize_ctx);

    gvox_destroy_context(gvox_ctx);
}
```
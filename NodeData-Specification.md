The url of this form,

`https://kh.google.com/rt/earth/NodeData/pb=...`

contains protobuf encoded data. Decode it using the `protoc` command-line utility.

## Observations

Some files contain JPEG data. Listed below are some examples.

* `https://kh.google.com/rt/earth/NodeData/pb=!1m2!1s214272425!2u553!2e1!3u612!4b0`

A JPEG file starts with 4 bytes *(the 4 bytes in octal representation are `\377\330\377\340`)*. There also exists the string, `"JFIF"` inside the image. The `protoc` program outputs everything in a string representation of the binary data. Use the script at `bin/reptofile` to convert those strings to an actual binary file.
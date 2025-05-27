# 从拷贝漫画迁移

## 使用

> 使用前请注意备份数据！！！
>
> 请确认已安装好 Python
>
> 仅在 Mihon 上测试过（因为 Tachidesk 兼容了 Mihon），所以理论上适用 Tachidesk
> 
> Mihon 的备份文件使用了 gzip 压缩，使用脚本编辑前请先使用 7zip 等工具解压缩

将下面的代码保存为文件 script.py

```python
import sys

def edit_protobuf(input_file, output_file):
    with open(input_file, 'rb') as f:
        data = f.read()

    modified_data = bytearray()
    pos = 0

    while pos < len(data):
        chunk_start = pos

        try:
            tag, pos = decode_varint(data, pos)
        except IndexError:
            modified_data.extend(data[chunk_start:])
            break

        field_num = tag >> 3
        wire_type = tag & 0x7

        if field_num == 1 and wire_type == 2:
            length, pos = decode_varint(data, pos)
            nested_start = pos
            nested_end = pos + length

            nested_modified = False
            nested_data = bytearray()
            nested_pos = nested_start

            while nested_pos < nested_end:
                nested_chunk_start = nested_pos

                try:
                    nested_tag, nested_pos = decode_varint(data, nested_pos)
                except IndexError:
                    break

                nested_field_num = nested_tag >> 3
                nested_wire_type = nested_tag & 0x7

                if nested_field_num == 1 and nested_wire_type == 0:
                    value, new_pos = decode_varint(data, nested_pos)

                    if value == 6696312508930833206:
                        modified_value = 4455255049118963922
                        nested_data.extend(encode_varint(nested_tag))
                        nested_data.extend(encode_varint(modified_value))
                        nested_pos = new_pos
                        nested_modified = True
                    else:
                        nested_data.extend(data[nested_chunk_start:new_pos])
                        nested_pos = new_pos
                else:
                    value_length = get_value_length(data, nested_pos, nested_wire_type)
                    nested_data.extend(data[nested_chunk_start:nested_pos + value_length])
                    nested_pos += value_length

            if nested_modified:
                modified_data.extend(encode_varint(tag))
                modified_data.extend(encode_varint(len(nested_data)))
                modified_data.extend(nested_data)
                pos = nested_end
            else:
                modified_data.extend(data[chunk_start:nested_end])
                pos = nested_end
        else:
            value_length = get_value_length(data, pos, wire_type)
            modified_data.extend(data[chunk_start:pos + value_length])
            pos += value_length

    with open(output_file, 'wb') as f:
        f.write(modified_data)

def get_value_length(data, pos, wire_type):
    if wire_type == 0:
        _, new_pos = decode_varint(data, pos)
        return new_pos - pos
    elif wire_type == 1:
        return 8
    elif wire_type == 2:
        length, new_pos = decode_varint(data, pos)
        return (new_pos - pos) + length
    elif wire_type == 5:
        return 4
    else:
        return 0

def decode_varint(data, pos):
    result = 0
    shift = 0
    while True:
        if pos >= len(data):
            raise IndexError("Unexpected end of data")
        b = data[pos]
        result |= (b & 0x7f) << shift
        pos += 1
        if not (b & 0x80):
            return result, pos
        shift += 7
        if shift >= 64:
            raise ValueError("Too many bytes when decoding varint")

def encode_varint(value):
    result = bytearray()
    while True:
        b = value & 0x7f
        value >>= 7
        if value:
            result.append(b | 0x80)
        else:
            result.append(b)
            break
    return result

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print("Usage: python script.py <input_file> <output_file>")
        sys.exit(1)

    input_file = sys.argv[1]
    output_file = sys.argv[2]
    edit_protobuf(input_file, output_file)
```

执行
```
python script.py <替换为备份文件的位置> <输出文件的保存位置>
```

将之前的所以漫画删除之后再导入备份即可（如可以的话只恢复漫画）

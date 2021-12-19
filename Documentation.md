## Class BufferWS

---

### Reading

---

#### BufferWS

```ts

new BufferWS(buffer)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| buffer          | *Buffer* or *Uint8Array*        | 

Constructs a new BufferWS.

---

#### BufferWS#readByte

```ts

BufferWS.readByte()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *number*        | 

Reads a byte.

---

#### BufferWS#readBool

```ts

BufferWS.readBool()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *boolean*       | 

Reads a boolean.

---

#### BufferWS#readShort

```ts

BufferWS.readShort()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *number*        | 

Reads a short.

---

#### BufferWS#readInt

```ts

BufferWS.readInt()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *number*        | 

Reads an integer.

---

#### BufferWS#readDouble

```ts

BufferWS.readDouble()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *number*        | 

Reads a double.

---

#### BufferWS#readString

```ts

BufferWS.readString()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *string*        | 

Reads a string.

---

### Writing

---

#### BufferWS#writeByte

```ts

BufferWS.writeByte(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@returns**    | *BufferWS*      | this

Writes a byte.

---

#### BufferWS#writeBool

```ts

BufferWS.writeBool(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *boolean*       |
| **@returns**    | *BufferWS*      | this

Writes a boolean.

---

#### BufferWS#writeShort

```ts

BufferWS.writeShort(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@returns**    | *BufferWS*      | this

Writes a short.

---

#### BufferWS#writeInt

```ts

BufferWS.writeInt(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@returns**    | *BufferWS*      | this

Writes an integer.

---

#### BufferWS#writeDouble

```ts

BufferWS.writeDouble(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@returns**    | *BufferWS*      | this

Writes a double.

---

#### BufferWS#writeString

```ts

BufferWS.writeString(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *string*        |
| **@returns**    | *BufferWS*      | this

Writes a string.

---

### Other

---

#### BufferWS#getByteArray

```ts

BufferWS.getByteArray()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *Uint8Array*    |

Return the bytearray of the BufferWS.

---

#### BufferWS#getBuffer

```ts

BufferWS.getBuffer()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *Buffer*    |

Return the buffer.

---

#### BufferWS#flip

```ts

BufferWS.flip()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *BufferWS*      | this

Make the buffer ready for a new sequence of write or relative read operations.


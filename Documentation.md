## Class BufferWS

---

### Reading

---

#### BufferWS

```js

new BufferWS(buffer)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| buffer          | *Buffer* or *Uint8Array*        | 

Constructs a new BufferWS.

---

#### BufferWS#readByte

```js

BufferWS.readByte()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@return**    | *number*        | 

Reads a byte.

---

#### BufferWS#readBool

```js

BufferWS.readBool()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@return**    | *boolean*       | 

Reads a boolean.

---

#### BufferWS#readShort

```js

BufferWS.readShort()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@return**    | *number*        | 

Reads a short.

---

#### BufferWS#readInt

```js

BufferWS.readInt()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@return**    | *number*        | 

Reads an integer.

---

#### BufferWS#readDouble

```js

BufferWS.readDouble()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@return**    | *number*        | 

Reads a double.

---

#### BufferWS#readString

```js

BufferWS.readString()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@return**    | *string*        | 

Reads a string.

---

### Writing

---

#### BufferWS#writeByte

```js

BufferWS.writeByte(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@return**    | *BufferWS*      | this

Writes a byte.

---

#### BufferWS#writeBool

```js

BufferWS.writeBool(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *boolean*       |
| **@return**    | *BufferWS*      | this

Writes a boolean.

---

#### BufferWS#writeShort

```js

BufferWS.writeShort(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@return**    | *BufferWS*      | this

Writes a short.

---

#### BufferWS#writeInt

```js

BufferWS.writeInt(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@return**    | *BufferWS*      | this

Writes an integer.

---

#### BufferWS#writeDouble

```js

BufferWS.writeDouble(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@return**    | *BufferWS*      | this

Writes a double.

---

#### BufferWS#writeString

```js

BufferWS.writeString(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *string*        |
| **@return**    | *BufferWS*      | this

Writes a string.

---

### Other

---

#### BufferWS#getByteArray

```js

BufferWS.getByteArray()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@return**    | *Uint8Array*    |

Return the bytearray of the BufferWS.

---

#### BufferWS#getBuffer

```js

BufferWS.getBuffer()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@return**    | *Buffer*        |

Return the buffer.

---

#### BufferWS#flip

```js

BufferWS.flip()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@return**    | *BufferWS*      | this

Make the buffer ready for a new sequence of write or relative read operations.


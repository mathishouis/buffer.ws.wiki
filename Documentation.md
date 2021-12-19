## Class BufferWS

---

### Reading

---

```ts

new BufferWS(buffer)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| buffer          | *Buffer* or *Uint8Array*        | 

Constructs a new BufferWS.

---


```ts

BufferWS.readByte()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *number*        | 

Reads a byte.

---


```ts

BufferWS.readBool()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *boolean*       | 

Reads a boolean.

---


```ts

BufferWS.readShort()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *number*        | 

Reads a short.

---


```ts

BufferWS.readInt()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *number*        | 

Reads an integer.

---


```ts

BufferWS.readDouble()

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| **@returns**    | *number*        | 

Reads a double.

---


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

```ts

BufferWS.writeByte(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@returns**    | *BufferWS*      | this

Writes a byte.

---

```ts

BufferWS.writeBool(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *boolean*       |
| **@returns**    | *BufferWS*      | this

Writes a boolean.

---

```ts

BufferWS.writeShort(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@returns**    | *BufferWS*      | this

Writes a short.

---

```ts

BufferWS.writeInt(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@returns**    | *BufferWS*      | this

Writes an integer.

---

```ts

BufferWS.writeDouble(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *number*        |
| **@returns**    | *BufferWS*      | this

Writes a double.

---

```ts

BufferWS.writeString(value)

```

| Parameter       | Type            | Description
|-----------------|-----------------|---------------
| value           | *string*        |
| **@returns**    | *BufferWS*      | this

Writes a string.




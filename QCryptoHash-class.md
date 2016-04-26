The **QCryptoHash** class provides a way to generate cryptographic hashes. 
It can be used to generate cryptographic hashes of binary or text data.

 Currently **Tiger-192**, **RipeMD-160** and **Whirlpool** are supported. 

~~~~{.cpp}
#include "qcryptohash.hpp"
~~~~

## List of all members

### Public Types
| Type | Name |
|-----:|------|
| enum | [Algorithm](#enum-algorithm) { TIGER, RMD160, WHIRLPOOL } |

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [QCryptoHash](#qcryptohash-algorithm-method-)( Algorithm method ) |
|  | [~QCryptoHash](#qcryptohash)() |
| void | [reset](#void-reset)() |
| void | [addData](#void-adddata-const-char-data-int-length-)( const char *data, int length ) |
| void | [addData](#void-adddata-const-qbytearray-data-)( const QByteArray &data ) |
| bool | [addData](#bool-adddata-qiodevice-device-)( QIODevice *device ) |
| QByteArray | [result](#qbytearray-result-const)() const  |

### Static Public Members
| Return type | Name     |
|------------:|----------|
| QByteArray | [hash](#static-qbytearray-hash-const-qbytearray-data-algorithm-method-)( const QByteArray &data, Algorithm method ) |


## Member Type Documentation

#### enum Algorithm

The Algorithm enum specifies the hashing algorithms supported by QCryptoHash.

| Constant | Value | Description |
|----------|-------|-------------|
| QCryptoHash::TIGER | 0 | Generate a Tiger-192 hash sum. |
| QCryptoHash::RMD160 | 1 | Generate a RipeMD-160 hash sum. |
| QCryptoHash::WHIRLPOOL | 2 | Generate a Whirlpool hash sum. |

<br/>

## Member Function Documentation

#### [QCryptoHash](./QCryptoHash)( [Algorithm](./[QCryptoHash](./QCryptoHash)) method )
Constructs an object that can be used to create a cryptographic hash from data using *method*.

<br/>
#### ~[QCryptoHash](./QCryptoHash)()
Destroys the object.

<br/>
#### void reset()
Resets the object.

<br/>
#### void addData( const char *data, int length )
Adds the first *length* chars of *data* to the cryptographic hash.

<br/>
#### void addData( const <a href="https://doc.qt.io/qt-5/qbytearray.html" target="_blank">QByteArray</a> &data )
Adds the byte array of data to the cryptographic hash.

<br/>
#### bool addData( <a href="https://doc.qt.io/qt-5/qiodevice.html" target="_blank">QIODevice</a> *device )
Reads the data from the open QIODevice device until it ends and hashes it.

Returns true if reading was successful. 

<br/>
#### QByteArray result() const 
Returns the final hash value. 

<br/>
#### [static] <a href="https://doc.qt.io/qt-5/qbytearray.html" target="_blank">QByteArray</a> hash( const <a href="https://doc.qt.io/qt-5/qbytearray.html" target="_blank">QByteArray</a> &data, [Algorithm](./[QCryptoHash](./QCryptoHash)) method )
Returns the hash of *data* using *method*. 

<br/>

# QCryptoHash Class

The **QCryptoHash** class provides a way to generate cryptographic hashes. It can be used to generate cryptographic hashes of binary or text data.

Currently **Tiger-192**, **RipeMD-160** and **Whirlpool** are supported.

## List of all members

### Public Types
| Type | Name                                   |
|-----:|----------------------------------------|
| enum | Algorithm { TIGER, RMD160, WHIRLPOOL } |

### Public Members
|Return Type | Name                                     |
|-----------:|------------------------------------------|
|            | QCryptoHash( Algorithm method )          |
|            | ~QCryptoHash()                           |
|void        | addData( const char * data, int length ) |
|void        | addData( const QByteArray & data )       |
|bool        | addData( QIODevice * device )            |
|void        | reset()                                  |
|QByteArray  | result() const                           |

### Static Public Members
|Return Type | Name                                              |
|-----------:|---------------------------------------------------|
| QByteArray | hash( const QByteArray & data, Algorithm method ) |


## Member Type Documentation

#### enum QCryptoHash::Algorithm
| Constant               | Description                         |
|------------------------|-------------------------------------|
| QCryptoHash::TIGER     | Generate a Tiger-192 hash sum       |
| QCryptoHash::RMD160    | Generate a RipeMD-160 hash sum      |
| QCryptoHash::WHIRLPOOL | Generate a Whirlpool hash sum       |

## Member Function Documentation

#### QCryptoHash::QCryptoHash( Algorithm method )

Constructs an object that can be used to create a cryptographic hash from data using method.

#### QCryptoHash::~QCryptoHash()

Destroys the object.

#### void QCryptoHash::addData( const char * data, int length )

Adds the first length chars of data to the cryptographic hash.

#### void QCryptoHash::addData( const QByteArray & data )

This function overloads addData().

#### bool QCryptoHash::addData( QIODevice * device )

Reads the data from the open QIODevice device until it ends and hashes it. Returns true if reading was successful.

#### void QCryptoHash::reset()

Resets the object.

#### QByteArray QCryptoHash::result() const

Returns the final hash value.

#### [static] QByteArray QCryptoHash::hash( const QByteArray & data, Algorithm method )

Returns the hash of data using method.

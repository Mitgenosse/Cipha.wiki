## 4 Explanations and 3 Examples

Cipha already offers some methods to encrypt and decrypt data or files, hash data and overwrite files. Here you will find some examples on how to use this library.

***
### First some information
There is an abstract base class called Cipher. Cipher inherits the classes SymmetricCipher and AsymmetricCipher. Both are generic implementations of the base class, whilst AsymmetricCipher itself is declared as abstract. The different implementations of the asymmetric algorithms are derived from it.  

```c# 
public abstract class Cipher : IDisposable { }

public class SymmetricCipher<T> : Cipher
        where T : SymmetricAlgorithm, new()  { }

public abstract class AsymmetricCipher<T> : Cipher
        where T : AsymmetricAlgorithm, new() { }
```

As you can see Symmetric- and AsymmetricCipher both hold datatype T, where T is some derivation of either an implementation of a symmetric or asymmetric algorithm.  

Some symmetric algorithms are
* AesManaged
* RC2CryptoServiceProvider
* TrippleDESCryptoServiceProvider
* RijndaelManaged  
More can be found on [msdn](https://msdn.microsoft.com/en-us/library/system.security.cryptography.symmetricalgorithm%28v=vs.110%29.aspx)  

Some asymmetric algorithms are
* RSACryptoServiceProvider
* DSACryptoServiceProvider
* ECDiffieHellman  
More can be found on [msdn](https://msdn.microsoft.com/en-us/library/system.security.cryptography.asymmetricalgorithm%28v=vs.110%29.aspx)  

_Note: The only asymmetric algorithm which is capable of encryption and decryption is RSA and derivates._


***

Example usage en- and decryption with Aes and a 256 bit (standard) keysize.
The key and IV is derived from the passwd and salt using the `GetBytes()` method of `new Rfc2898DeriveBytes(password, salt, iterationCount)`.
```c#
string plainText = "Encryption is pretty fun";
string passwd = "mypasswd2";
string salt = "mysalt1337bb44";
byte[] encryptArr;
byte[] decryptArr;
byte[] iv;

using (var cipher = new SymmetricCipher<AesManaged>(passwd, salt, out iv))
{
    encryptArr = cipher.Encrypt(plainText);
    // string encryptedBase64String = cipher.EncryptToString(plainText); // EncryptToString returns the encrypted data as a string
}

using (var cipher = new SymmetricCipher<AesManaged>(passwd, salt, iv))
{
    decryptArr = cipher.Decrypt(encryptArr);
    // string dcryptedBase64String = cipher.DecryptToString(plainText); // DecryptToString returns the decrypted data as a string
}
```

***

Symmetric encryption of a file using Rijndael, the password "farqry", the salt "BloodyHellM8", a key size of 128 bit (256 standard), and 10500 iterations to derive the key and IV of the algorithm (10000 is standard and recommended. Everything above makes it harder to crack). The IV will be generated and provided via >out fun<.
```c#
string password = "farqry";
string salt = "BloodyHellM8";
byte[] iv;
using (var cipher = new SymmetricCipher<RijndaelManaged>(password, salt, out iv, 128, 10500))
{
    // Pass the SymmetricCipher to be used to the constructor
    using (var stream = new CipherStream<RijndaelManaged>(cipher))
    {
        stream.EncryptFile("plainData.rar", "superhiddenData.rar");
        // stream.DecryptFile("superhiddenData.rar", "plainDataAgain.rar");
    }
    // Stream can also be initialized via CreateStream()
    using(var stream = cipher.CreateStream())
    {
        stream.EncryptFile("plainData.rar", "superhiddenData.rar");
        // stream.DecryptFile("superhiddenData.rar", "plainDataAgain.rar");
    }
}
```

***
Asymmetric encryption using RSA. The key size is, by default, set in the constructor to be 2048 bit long.  
The AsymmetricCipher provides a method to export the configuration of this instance as a string. You can export it in plain text or encrypt it using any symmetric algorithm you like with the `cipher.ToEncryptedXmlString<AesManaged(true, passwd, salt)`. **The true indicated that the private key should also be exported. Export only if needed.**
The constructor accepts a plain xml config string, or an encrypted. _To use the encrypted string, you need to specify the password and salt_ (optional keySize and amount of hash iterations to derive the key).
```c#
string plainString = "Encrypt me via RSA";
byte[] salt = {
              1,2,3,4,5,6,7,8,9 // Just example values. At least 8 bytes are needed.
              };
string passwd = "SafeP4ssw0rd;,,:;DWAe";
string encryptedKey = "";
string encryptedString;
string decryptedString;

using (var cipher = new RSACipher<RSACryptoServiceProvider>(new RSACryptoServiceProvider(2048)))
{
    encryptedString = cipher.EncryptToString(plainString);
    encryptedKey = cipher.ToEncryptedXmlString<AesManaged>(true, passwd, salt);
}

using (var cipher = new RSACipher<RSACryptoServiceProvider>(encryptedKey, passwd, salt))
{
    decryptedString = cipher.DecryptToString(encryptedString);
}
```
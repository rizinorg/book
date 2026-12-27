# Encoding with rz-hash

As mentioned before, this tool also provide the tooling needed to encode and decode between different encodings

```
$ rz-hash -L | grep "^..e"
__ed__ base85         LGPL-3     Ahmed Ibrahim                  Base85 encoder/decoder
__ed__ base36         LGPL-3     abcSup                         Base36 encoder/decoder
__ed__ base64         LGPL-3     rakholiyajenish.07             Base64 encoder/decoder
__ed__ punycode       LGPL-3     pancake                        Punycode encoder/decoder
__ed__ base16         LGPL-3     Ahmed Ibrahim                  Base16 encoder/decoder
__ed__ base91         LGPL-3     rakholiyajenish.07             Base91 encoder/decoder
__ed__ base32         LGPL-3     Ahmed Ibrahim                  Base32 encoder/decoder
```

For example, to encode a string into base64 use the following line:

```
$ rz-hash -E base64 -s hello
0x00000000-0x00000005 base64: aGVsbG8=
```

You can decode it by using the -D flag instead of -E.

## Encryption/Decryption

For encrypting data check the crypto hash plugins:

```
$ rz-hash -L | grep "^E\|^_D"
_D____ ror            LGPL-3     pancake                        Rotate Right symmetric-key block cipher
E_____ rol            LGPL-3     pancake                        Rotate Left symmetric-key block cipher
ED____ des-ecb        LGPL-3     deroad                         DES symmetric-key block cipher (ECB block mode)
ED____ sm4-ecb        LGPL-3     0xSh4dy                        ShangMi 4 symmetric-key block cipher (ECB block mode)
ED____ xor            LGPL-3     pancake                        XOR symmetric-key block cipher
ED____ rc4            LGPL-3     pancake                        RC4 symmetric-key block cipher
ED____ blowfish       LGPL3      kishorbhat                     Blowfish symmetric-key block cipher
ED____ aes-cbc        LGPL-3     rakholiyajenish.07             AES symmetric-key block cipher (CBC block mode)
ED____ rc6            LGPL-3     rakholiyajenish.07             RC6 symmetric-key block cipher
ED____ cps2           LGPL-3     pancake,esanfelix,pof          Capcom Play System 2 (CPS-2) symmetric-key block cipher
ED____ rc2            LGPL-3     lionaneesh                     RC2 symmetric-key block cipher
ED____ serpent-ecb    LGPL-3     NicsTr                         Serpent symmetric-key block cipher (ECB block mode)
ED____ aes-ecb        LGPL3      Nettle project,pancake         AES symmetric-key block cipher (ECB block mode)
ED____ rot            LGPL-3     pancake                        Caesar symmetric-key cipher
```

Here's an example usage to encrypt a string using rz-hash:

```
$ rz-hash -qqE xor -K s:password -s hello | hexdump -C
00000000  18 04 1f 1f 18                                    |.....|
00000005
```

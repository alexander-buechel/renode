<!-- Chapter: 15.0 Cryptographic Security Engines | pages 127-138 -->

**ENC424J600/624J600** 

## **15.0 CRYPTOGRAPHIC SECURITY ENGINES** 

To reduce the processing requirements of the host controller, ENC424J600/624J600 devices incorporate three different cryptographic security engines. These security engines perform the types of encryptions, decryptions and mathematical computations that are most commonly used for network security functions. They accelerate the computation of public/private key pair negotiations, message hash authentication and bulk data encryption. 

The engines implemented are: 

- Modular Exponentiation 

- MD5 and SHA-1 Hashing 

- Advanced Encryption Standard (AES) 

Each engine operates from the cryptography data memory area, shown in **Section 3.4 “Cryptographic Data Memory”** . This memory block is not directly accessible through the SPI or PSP interfaces. Instead, data must be copied into this memory area using the DMA, as described in **Section 14.1 “Copying Memory”** . 

The modules are controlled using bits from the ECON2, ECON1 and EIR registers (Registers 8-1, 9-1 and 13-1, respectively). Each of the three modules have separate resources, so they may all be active simultaneously if necessary. Each module also has its own interrupt that can be enabled to signal completion. Refer to **Section 13.0 “Interrupts”** for details on using interrupts. 

All of the cryptographic security engines require that the Ethernet enable bit, ETHEN (ECON2<15>) to be set for operation. However, the PHY, which consumes the majority of the device current, can be put to sleep if the application wishes to perform cryptographic operations without Ethernet connectivity. The PHY sleep function is controlled by the PSLEEP bit (PHCON1<11>). For greater information on power down capabilities, refer to **16.0 “Power-Saving Features”** . As a unit, the Modular Exponentiation and AES engines can be disabled to reduce the device’s power consumption. This feature is controlled by the CRYPTEN bit (EIR<15>). To enable Modular Exponentiation and AES engines, set CRYPTEN. By default, CRYPTEN is cleared and the modules are disabled on device power-up. The MD5/SHA-1 hashing module remains available regardless of the CRYPTEN state. 

### **15.1 Modular Exponentiation** 

Modular Exponentiation is the base function for the RSA and Diffie-Hellman algorithms used in public key cryptography. This module computes the value, _Y = X_<sup>_E_</sup> _mod M_ , where _0_  _X, Y< M_ and _E > 0_ and _2_<sup>_N-1_</sup>  _M < 2_<sup>_N_</sup> . _N_ is the chosen operand size of 512, 768 or 1024. 

The Modular Exponentiation engine is controlled by the MODEXST bit (ECON1<15>). Setting this bit initiates the calculation. The engine automatically clears the bit when the operation is complete. Clearing the bit in software aborts the calculation in progress and leaves the calculated value in an indeterminate state. 

The engine supports operand lengths of 512, 768 or 1024 bits. Operand size is selected with the MODLEN<1:0> bits (ECON2<3:2>). The modulus _M_ and base _X_ can be any value up to the maximum value supported by the chosen operand length. However, if _X_ ≥ _M_ , the result is not ensured to be correct. Additionally, incorrect results will occur if the exponent _E_ is 0 (this would return the same value as _E_ = 1). Shorter exponents may commonly be used when performing RSA encryption, which typically uses a 17-bit exponent length, or Diffie Hellman computations using a 180-bit exponent. 

For the Modular Exponentiation engine to work correctly, the Most Significant (MSb) bit of _M_ must be set. For example, when the MODLEN bits are configured for 1024-bit operation, _M_ must be set such that 2<sup>1023</sup> ≤ _M_ < 2<sup>1024</sup> . In other words, the modulus must exactly match the chosen operand length of 512 bits, 768 bits or 1024 bits. Although it usually is, the modulus does not have to be a prime number. 

All operands must be stored in network (big-endian) byte order. If the base _X_ or exponent _E_ operands are shorter than the selected operand length, they should be right-justified and left-padded with zeros out to the chosen operand length. 

DS39935C-page 125 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

To perform a modular exponentiation: 

1. Copy the values for _X_ , _E_ and _M_ into the 24-Kbyte SRAM. 

2. Set CRYPTEN (EIR<15>) to turn on the Modular Exponentiation module. 

3. Use the DMA to transfer _E_ to addresses, 7800h through 783Fh (512-bit), 785F (768-bit) or 787Fh (1024-bit). If the value is shorter than the chosen operand length, left-pad the value with zeros. 

4. Use the DMA to transfer the value of _X_ to addresses, 7880h through 78BFh (512-bit), 78DF (768-bit) or 78FFh (1024-bit). If the value is shorter than the chosen operand length, left-pad the value with zeros. 

5. Use the DMA to transfer _M_ to addresses, 7900h through 793Fh (512-bit), 795F (768-bit) or 797Fh (1024-bit). The value must not be shorter than the chosen operand length. 

6. Set the value of the MODLEN<1:0> (ECON2<3:2>) bits to indicate the size of the operation to be completed. 

7. Set MODEXST (ECON1<15> = `1` ) to initiate the calculation. 

8. Wait for the hardware to clear MODEXST to indicate that the operation has completed. The hardware will also set MODEXIF (EIR<14>) and generate an interrupt, if enabled. 

9. Use the DMA to transfer the result _Y_ from addresses, 7880h through 78BFh (512-bit), 78DF (768-bit) or 78FFh (1024-bit). Note that this result will be in big-endian format, and if necessary, the result will be left-padded with zeros. 

10. If the AES module is not in use, save power by clearing CRYPTEN. Use a Bit Field Clear SPI instruction or write to the EIRCLR register to clear this bit without corrupting any interrupt flags. 

Assuming the operating length remains constant, the exponent _E_ and modulus _M_ are retained within the Modular Exponentiation engine and can be reused for future operations without being reloaded. 

#### 15.1.1 MODULAR EXPONENTIATION PERFORMANCE 

The time required to compute the Modular Exponentiation result depends on three factors: 

- the “active” length of the exponent _E_ . 

- the density of ‘ `1` ’ bits in the exponent _E_ . 

- the length of the operands 

The time required for typical operations is summarized in Table 15-1. 

#### **TABLE 15-1: TYPICAL MODULAR EXPONENTIATION PERFORMANCE** 

|**Usage**|**Operands**<br>**_(M/E)_**|**Time**|
|---|---|---|
|DH|768/180|50.2 ms|
|DH|1024/180|89.0 ms|
|RSA|512/512|63.7 ms|
|RSA|768/768|214.0 ms|
|RSA|1024/1024|506.2 ms|



### **15.2 MD5 and SHA-1 Hashing** 

The MD5 and SHA-1 hash engines implement one-way message digest functions. These functions take an unlimited amount of data and produce a digest of either 128 or 160 bits (for MD5 and SHA-1, respectively). They are frequently used for verification and integrity purposes. 

Both hashing engines share the same resources, so only one operation may be active at a time. The current operation is selected by the SHA1MD5 (ECON2<12>) bit. This bit should be configured before using the module. Context switching is supported by the engine for applications that require the capability to switch between two or more hashing operations. 

The HASHOP (ECON1<13>) bit configures the initialization values. When starting a new hash calculation, clear this bit to reset the initialization values. Using this bit to load a previously saved context is described in **Section 15.2.3 “Context Switching”** . The value of the HASHOP bit may not be changed once the HASHEN bit is set, so it must be configured first. 

DS39935C-page 126 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

Set the HASHEN (ECON1<14>) bit to enable the module and begin transferring data. Once this bit is set, all data copied to the module through the DMA will be added to the hash calculation. Data should be written beginning at the Hash Data In address, 7A00h. After copying 64 bytes, the application must pause and wait for the HASHIF (EIR<13>) bit to be set by the hardware. This flag indicates that the hardware has completed processing for that block. The application should then clear the HASHIF flag and continue with the next block, beginning transfers again at address 7A00h. 

Before the final DMA transfer is started, the application must set the HASHLST bit (ECON1<12>). When this bit is set, and a DMA transfer is initiated to the hash engine, the engine pads the input appropriately for the selected algorithm and calculates the final result. Once the HASHIF flag is set, the message digest is available in Digest/State Out, beginning at address 7A70h. 

The application must wait for the HASHIF flag after every 64-byte block, but all 64 bytes need not be transferred in one operation. For example, it is possible to transfer 16 bytes in one operation and the remaining 48 in a second. However, it is required that the DMA stop copying data once a full 64-byte block is created. For example, if 16 bytes are transferred in one operation, and 52 in the next (for a total of 68 bytes), then the final four bytes will be lost and the output will be incorrect. 

Note that the Hash Data In memory is not physically implemented, nor is it accessible for reading. Transfers to any address in the range of 7A00h to 7A3Fh instruct the DMA to write directly to the hash engine. Therefore, if 32 bytes are copied, beginning at 7A00h, a subsequent write of 32 bytes to the same address will not overwrite the previously written data. Instead, the two 32-byte writes are appended to form a single 64-byte block and the hashing process begins. When making multiple transfers as part of a single 64-byte block, the second and subsequent transfers may begin, either at their sequential location, or they may all use the same destination address of 7A00h. 

With the exception of the final transfer, all data transfers to the hash engine must be of an integral length of 4 bytes. For example, chunks of 4, 8, 12, 16, etc. are legal, while DMA transfers of length 1, 2, 3, 5, 6, 7, 9, 10, 11, etc. are illegal. Optimal DMA copy performance is also achieved when the source address is word or even aligned. To allow for hashes to be computed over any length of data, the integral length of 4 restriction does not apply to the last transfer (when HASHLST is set). 

#### 15.2.1 MD5 HASHING 

The module implements the MD5 function, as described in the Internet Engineering Task Force RFC 1321, _“The MD5 Message Digest Algorithm”_ . The resulting digest is 128 bits (16 bytes) in length and is left-justified in the result space. 

To calculate an MD5 digest: 

1. Clear SHA1MD5 (ECON2<12>), HASHOP (ECON1<13>) and HASHLST (ECON1<12>). 

2. Set HASHEN (ECON1<14>). 

3. Clear HASHIF (EIR<13>). 

4. Use the DMA to transfer exactly 64 bytes to address 7A00h. This transfer may be split into multiple transactions if each copy operation is an integral length of 4 and the net of all transfers is 64 bytes. 

5. Wait for HASHIF to be set. 

6. Repeat steps 3 through 5 until fewer than 64 bytes remain. 

7. Clear HASHIF. 

8. Set HASHLST (ECON1<12>). 

9. Use the DMA to transfer the remaining bytes to address 7A00h. 

10. Wait for HASHIF to be set. 

11. Use the DMA to transfer the resulting 16-byte hash from address 7A70h. This 128-bit hash will be in big-endian byte order. 

12. Clear HASHEN. 

Step 5 will take 500 ns from the time the DMA completes the transfer. Under worst case conditions, the DMA will take 3.94 s to copy a block of 64 bytes after the DMAST bit is set. Therefore, for maximum performance, applications may choose to omit step 3 and replace step 5 with a processor enforced wait of at least 4.5 s between the start of a DMA copy operation and the start of the next DMA copy operation of 64 bytes. 

Steps 7 and 10 may also be optimized. However, the wait period should be extended to no less than 5.6 s as the hardware requires extra time to perform an extra padding step as required by the MD5 algorithm. 

Step 9 can be split into multiple DMA copy transactions if step 8 is held off until immediately before the very last DMA copy operation is performed. 

DS39935C-page 127 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### 15.2.2 SHA-1 HASHING 

The module implements the SHA-1 function as described in the NIST Federal Information Processing Standard (FIPS) Publication 180-1 _._ The resulting digest is 160 bits (20 bytes) in length. 

To calculate a SHA-1 digest: 

1. Set SHA1MD5 (ECON2<12>). Clear HASHOP and HASHLST (ECON1<13:12>). 

2. Set HASHEN (ECON1<14>). 

3. Clear HASHIF (EIR<13>). 

4. Use the DMA to transfer exactly 64 bytes to address 7A00h. This transfer may be split into multiple transactions if each copy operation is an integral length of 4 and the net of all transfers is 64 bytes. 

5. Wait for HASHIF to be set. 

6. Repeat steps 3 through 5 until fewer than 64 bytes remain. 

7. Clear HASHIF. 

8. Set HASHLST (ECON1<12>). 

9. Use the DMA to transfer the remaining bytes to address 7A00h. 

10. Wait for HASHIF to be set. 

11. Use the DMA to transfer the resulting 20-byte hash from address 7A70h. This 160-bit hash will be in big-endian byte order. 

12. Clear HASHEN. 

Like the MD5 hashing case, steps 3, 5, 7 and 10 can be optimized by replacing them with enforced wait periods. However, SHA-1 is slightly slower than MD5 so a wait period of at least 4.7 s should be used in place of step 5 and at least 5.8 s for step 10. 

#### 15.2.3 CONTEXT SWITCHING 

At each 64-byte boundary, the current output state can be read from the module. This output state can be stored in memory elsewhere, then loaded back into the module at a later time to continue the hash. Using this feature allows the engine to alternate between calculating two or more digests simultaneously. 

To make use of the context switching capability: 

1. Initiate a hash calculation. 

2. After hashing an integral number of 64-byte blocks, wait for the HASHIF flag to be set. 

3. Read the current context from the module and store it elsewhere in memory. The context includes the Digest/State Out and Length State Out values, which comprise the 28 bytes starting at address 7A70h. 

4. Once the context has been saved, clear the HASHEN (ECON1<14>) bit to disable the module. The module is now available to be used by other operations. 

When the application is ready to resume the previous calculation, restore the context to the Initialization Vector/State In and Length State In values, beginning at 7A40h. Then, set the HASHOP (ECON1<13>) bit to indicate that a previous state is to be loaded from memory rather than initializing a new calculation. Once this bit is set, setting the HASHEN bit allows the hash operation to proceed as usual. 

After the context has been saved, the module may be used for a different type of hash (MD5 instead of SHA-1, or vice versa). When loading a context back into the module, verify that SHA1MD5 (ECON2<12>) selects the correct hash operation. 

Also, like the MD5 case, step 9 can be split into multiple DMA copy transactions if step 8 is held off until immediately before the very last DMA copy operation is performed. 

DS39935C-page 128 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

To switch the context during a calculation: 

1. Configure SHA1MD5 (ECON2<12>) to select the correct operation. 

2. Clear HASHOP (ECON1<13>) to begin a new hash. 

3. Set HASHEN (ECON1<14>). 

4. Clear HASHIF (EIR<13>). 

5. Use the DMA to transfer exactly 64 bytes to address 7A00h. This transfer may be split into multiple transactions if each copy operation is an integral length of 4 and the net of all transfers is 64 bytes. 

6. Wait for HASHIF to be set. 

7. Repeat steps 4 through 6 for as many complete 64-byte blocks as are ready to be hashed. 

8. Use the DMA to transfer the resulting 28 bytes of context data, beginning at address 7A70h, to another location in memory. 

9. Clear HASHEN. 

10. Use the module for other operations as necessary. 

11. Configure SHA1MD5 as in step 1. 

12. Use the DMA to transfer the 28 bytes of stored context to address 7A40h. 

13. Set HASHOP and HASHEN to resume a previous calculation. 

14. Continue using the module as previously described by hashing more data, then either saving the state or completing the calculation. 

It is important to note that the Digest/State Out only contains either a Digest or a State Out initialization vector, but not both. If the HASHLST bit is set before the final DMA transfer, the value will indicate the final digest of all data processed so far. This digest is not a valid initialization vector and cannot be used to resume the hash. This is true even if the final transfer filled the buffer to a 64-byte boundary. Likewise, if HASHLST is clear before the final DMA transfer, the value can only be used as an initialization vector. It will not be a valid hash of the message so far. Therefore, applications that require the capability to calculate a hash, add more data and continue, should buffer up to 64 bytes in memory. Only perform the hash operation on a block once the 65<sup>th</sup> byte is ready to be hashed. This allows the application to select whether a Digest or a State Out initialization vector is desired before hashing a block. Provided the context is stored, the application could request a digest, then reload the context and retransfer the data (beginning at the most recent 64-byte boundary) to continue the hashing operation where it was last stopped. 

#### 15.2.4 MD5/SHA-1 HASH PERFORMANCE 

The implications noted in **Section 15.2.1 “MD5 Hashing”** and **Section 15.2.2 “SHA-1 Hashing”** are that the hashing engine is extremely fast and net throughput is primarily limited by the DMA. Using an open-loop method of skipping DMA and hash status checking, it is possible to attain a net hashing throughput of 13.6 Mbytes/second (108 Mbits/second). Practical considerations, such as the time it takes to send and receive the data between the Ethernet and host microcontroller, will generally play a bigger roll in the total application performance. 

### **15.3 Advanced Encryption Standard (AES)** 

The AES engine implements the Advanced Encryption Standard (originally known as Rijndael), as described in the NIST Federal Information Processing Standard Publication 197. This module can be used to encrypt or decrypt data using a known secret key. Context switching is supported for applications that require the capability to alternate between two or more operations or keys. 

AES is a block cipher that must operate over 128-bit (16-byte) blocks. The application must apply any necessary padding, or strip any extraneous output bytes, as dictated by the desired padding scheme. No support for padding is included in the engine. 

#### 15.3.1 KEY SUPPORT 

The AES engine supports 128, 192 and 256-bit key sizes. Keys for AES are symmetric, meaning both parties must agree on a shared secret before the algorithm can be used. This is typically accomplished using an asymmetric algorithm, such as RSA, and/or is handled by a higher level protocol, such as Secure Socket Layer (SSL) or Transport Layer Security (TLS). 

To load an encryption key: 

1. Verify that AESST (ECON1<11>) is clear, indicating that the engine is Idle. 

2. Configure AESLEN<1:0> (ECON2<1:0>) to select the correct key size. 

3. Use the DMA to transfer the key data to address 7C00h. Keys shorter than 256 bits should be left-aligned. 

AES generates a series of roundkeys from the encryption key using an expansion function. While encryption begins at the first of these keys, decryption must start from the last one. The AES module includes a key expander, which calculates the roundkeys as needed by the encryption engine. To calculate the last roundkey before beginning decryption, the engine must first be operated in Encryption mode for one block. 

DS39935C-page 129 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

To initialize decryption using a known encryption key: 

1. Verify that AESST is clear, indicating that the engine is Idle. 

2. Configure AESLEN<1:0> to select the correct key size. 

3. Use the DMA to transfer the encryption key to address 7C00h. Keys shorter than 256 bits should be left-aligned. 

4. Configure AESOP<1:0> (ECON1<10:9>) to ‘ `00` ’. 

5. Set AESST to initiate the key expansion. 

6. Wait until the hardware clears the AESST flag. 

#### 15.3.2 CONTEXT SWITCHING 

After each block is complete, the internal state may be saved in order to switch encryption keys or operations. Context switching may only be performed when AESST (ECON2<11>) is clear, indicating that the engine is Idle. The values comprising the context varies depending on the mode selected. The sections describing each mode details which values must be saved. 

#### 15.3.3 BLOCK MODES 

Block ciphers are commonly used in one of five modes as described by the NIST Special Publication 800-38A, “ _Recommendations for Block Cipher Modes of Operation: Methods and Techniques”_ . The use of the AES engine in each of these modes is described in the following sections. 

Four modes are natively supported in hardware: 

- Electronic Code Book (ECB) 

- Cipher Block Chaining (CBC) 

- Cipher Feedback (CFB) 

- Output Feedback (OFB) 

The fifth mode, Counter (CTR), can be used with the addition of software support for the counter. 

#### 15.3.3.1 Electronic Code Book Mode (ECB) 

The Electronic Code Book mode applies the AES encryption function directly to each plaintext block. No feedback is included, so the encryption of each block is completely independent of any previous block. Assuming a given session key, any plaintext block will always yield to the same ciphertext block (and vice versa). If this is an undesirable property, a different block mode should be selected. Figure 15-1 shows the use of ECB mode for encryption and decryption. 

#### **FIGURE 15-1: ECB ENCRYPTION AND DECRYPTION** 

#### **DECRYPTION** 



<!-- Start of picture text -->
ENCRYPTION DECRYPTION<br>Plaintext0 Plaintext1 Ciphertext0 Ciphertext1<br>Key Key Key Key<br>DATA KEY DATA KEY DATA KEY DATA KEY<br>ENCRYPTER ENCRYPTER DECRYPTER DECRYPTER<br>Ciphertext0 Ciphertext1 Plaintext0 Plaintext1<br><!-- End of picture text -->

DS39935C-page 130 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

To encrypt a block using ECB mode: 

1. Load the encryption key as described in **Section 15.3.1 “Key Support”** . 

2. Set AESOP<1:0> (ECON1<10:9>) to ‘ `00` ’. 

3. Copy the plaintext message to TEXTA at 7C20h. 

4. Set AESST (ECON1<11>) to initiate the encryption. 

5. Wait for the hardware to clear AESST. 

6. Read the ciphertext message from TEXTA at 7C20h. 

7. Repeat steps 3 through 6 for subsequent blocks. 

To decrypt a block using ECB mode: 

1. Initialize the decryption key as described in **Section 15.3.1 “Key Support”** . 

2. Set AESOP<1:0> to ‘ `10` ’. 

3. Copy the ciphertext message to TEXTA at 7C20h. 

4. Set AESST to initiate the decryption. 

5. Wait for the hardware to clear AESST. 

6. Read the plaintext message from TEXTA at 7C20h. 

7. Repeat steps 3 through 6 for subsequent blocks. 

- The context for ECB mode includes only the encryption key. No additional context data needs to be saved. 

#### 15.3.3.2 Cipher Block Chaining Mode (CBC) 

The Cipher Block Chaining mode uses feedback from the encryption output to further obscure the ciphertext data. During encryption, the first block uses an Initialization Vector (IV) which is XORed with the plaintext data. The output of this XOR function is then encrypted using the AES key and this ciphertext becomes the IV for the next block. Under CBC mode, each subsequent block depends on the previous block. Therefore, identical subsequent plaintext blocks use a different IV, and therefore, yield different ciphertext blocks. Figure 15-2 shows the use of CBC mode for encryption and decryption. 

#### **FIGURE 15-2: CBC ENCRYPTION AND DECRYPTION** 



<!-- Start of picture text -->
ENCRYPTION DECRYPTION<br>Plaintext0 Plaintext0 Ciphertext0 Ciphertext1<br>Key Key<br>IV<br>Key Key KEY DATA KEY DATA<br>DECRYPTER DECRYPTER<br>DATA KEY DATA KEY<br>ENCRYPTER ENCRYPTER<br>IV<br>Ciphertext0 Ciphertext1 Plaintext0 Plaintext1<br><!-- End of picture text -->

DS39935C-page 131 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

To encrypt a block using CBC mode: 

1. Load the encryption key as described in **Section 15.3.1 “Key Support”** . 

2. Set AESOP<1:0> (ECON1<10:9>) to ‘ `01` ’. 

3. Copy the Initialization Value (IV) to TEXTA at 7C20h. 

4. Copy the plaintext message to TEXTB at 7C30h. 

5. Set AESST (ECON1<11>) to initiate the encryption. 

6. Wait for the hardware to clear AESST. 

7. Read the ciphertext message from TEXTA at 7C20h. 

8. Repeat steps 4-7 for subsequent blocks. The ciphertext from the previous block automatically becomes the IV for the following block. 

To decrypt a block using CBC mode: 

1. Initialize the decryption key as described in **Section 15.3.1 “Key Support”** . 

2. Set AESOP<1:0> to ‘ `10` ’. 

3. Copy the Initialization Value (IV) to TEXTB at 7C30h. 

4. Copy the ciphertext message to TEXTA at 7C20h. 

5. Set AESST to initiate the decyption. 

6. Wait for the hardware to clear AESST. 

7. Read the plaintext message from XOROUT at 7C40h. 

8. If another block is to be decrypted, copy the ciphertext message from this block to TEXTB at 7C30h. The ciphertext from this block becomes the IV for the following one. 

9. Repeat steps 4-8 for subsequent blocks. 

The context for CBC mode consists of both the AES encryption key and the ciphertext from the most recent block. Save the ciphertext from the previous block to be used as the IV when resuming the operation for additional blocks. 

#### 15.3.3.3 Cipher Feedback Mode (CFB) 

Cipher Feedback mode is similar to CBC in that the ciphertext becomes the Initialization Vector (IV) for the subsequent block. However, in CFB mode, only the IV is encrypted, then XORed with the plaintext to form the ciphertext. For the second and subsequent blocks, the ciphertext is passed through the encryption function again, then XORed with the next plaintext block to become the ciphertext. Like CBC mode, each subsequent block depends on the previous block. Therefore, identical subsequent plaintext blocks will use a different IV, and therefore, yield different ciphertext blocks. Figure 15-3 shows the use of CFB mode for encryption and decryption. 

**Note:** Only 128-bit CFB mode is natively supported. Other less common implementations, including 1-bit and 8-bit CFB modes, could be accomplished with support software, but are not detailed here. 

#### **FIGURE 15-3: CFB ENCRYPTION AND DECRYPTION** 



<!-- Start of picture text -->
ENCRYPTION<br>IV Key Key<br>DATA KEY DATA KEY<br>ENCRYPTER ENCRYPTER<br>Plaintext0 Plaintext1<br>Ciphertext0 Ciphertext1<br><!-- End of picture text -->



<!-- Start of picture text -->
DECRYPTION<br>IV Key Key<br>DATA KEY DATA KEY<br>ENCRYPTER ENCRYPTER<br>Ciphertext0 Ciphertext1<br>Plaintext0 Plaintext1<br><!-- End of picture text -->

DS39935C-page 132 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

To encrypt a block using CFB mode: 

1. Load the encryption key as described in **Section 15.3.1 “Key Support”** . 

2. Set AESOP<1:0> (ECON1<10:9>) to ‘ `00` ’. 

3. Copy the Initialization Value (IV) to TEXTA at 7C20h. 

4. Set AESST (ECON1<11>) to initiate the encryption. 

5. Copy the plaintext message to TEXTB at 7C30h. 

6. Wait for the hardware to clear AESST. 

7. Read the ciphertext message from XOROUT at 7C40h. 

8. If more blocks need to be encrypted, set AESOP<1:0> to ‘ `01` ’. This causes the engine to read from XOROUT rather than TEXTA. 

9. Set AESST to initiate the encryption. 

10. Copy the plaintext message to TEXTB at 7C30h. 

11. Wait for the hardware to clear AESST. 

12. Read the ciphertext message from XOROUT at 7C40h. 

13. Repeat steps 9 through 12 for subsequent blocks. The ciphertext from the previous block automatically becomes the IV for the following block. 

To decrypt a single block using CFB mode: 

1. Load the encryption key as described in **Section 15.3.1 “Key Support”** . 

2. Set AESOP<1:0> to ‘ `00` ’. 

3. Copy the Initialization Value (IV) to TEXTA at 7C20h. 

4. Set AESST to initiate the encryption. 

5. Copy the ciphertext message to TEXTB at 7C30h. 

6. Wait for the hardware to clear AESST. 

7. Read the plaintext message from XOROUT at 7C40h. 

8. To decipher additional blocks, copy the previous block’s ciphertext to TEXTA, then repeat steps 4 through 7. 

The context for CFB mode consists of both the AES encryption key and the ciphertext from the most recent block. Save the ciphertext from the previous block to be used as the IV when resuming the operation for additional blocks. 

#### 15.3.3.4 Output Feedback Mode (OFB) 

Output Feedback mode is nearly identical to CFB mode, except that in OFB mode, the Initialization Value (IV) for subsequent blocks is the output of the AES operation, not the ciphertext. The IV is encrypted using the AES engine, then XORed with the plaintext to form the ciphertext. Like CBC and CFB modes, identical subsequent plaintext blocks will use a different IV, and therefore, yield different ciphertext blocks. However, unlike CBC and CFB modes, this IV does not depend on the plaintext. Figure 15-4 depicts the use of OFB mode for encryption and decryption. 

#### **FIGURE 15-4: OFB ENCRYPTION AND DECRYPTION** 



<!-- Start of picture text -->
ENCRYPTION DECRYPTION<br>IV Key Key IV Key Key<br>DATA KEY DATA KEY DATA KEY DATA KEY<br>ENCRYPTER ENCRYPTER ENCRYPTER ENCRYPTER<br>Plaintext0 Plaintext1 Ciphertext0 Ciphertext1<br>Ciphertext0 Ciphertext1 Plaintext0 Plaintext1<br><!-- End of picture text -->

DS39935C-page 133 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

To encrypt a block using OFB mode: 

1. Load the encryption key as described in **Section 15.3.1 “Key Support”** . 

2. Set AESOP<1:0> (ECON1<10:9>) to ‘ `00` ’. 

3. Copy the Initialization Value (IV) to TEXTA at 7C20h. 

4. Set AESST (ECON1<11>) to initiate the encryption. 

5. Copy the plaintext message to TEXTB at 7C30h. 

6. Wait for the hardware to clear AESST. 

7. Read the ciphertext message from XOROUT at 7C40h. 

8. Repeat steps 4 through 7 for subsequent blocks. The encryption output from the previous block automatically becomes the IV for the following block. 

To decrypt a block using OFB mode: 

1. Load the encryption key as described in **Section 15.3.1 “Key Support”** . Note that this mode does not make use of a decryption key. 

2. Set AESOP<1:0> to ‘ `00` ’. 

3. Copy the Initialization Value (IV) to TEXTA at 7C20h. 

4. Set AESST to initiate the encryption. 

6. Wait for the hardware to clear AESST. 

7. Read the plaintext message from XOROUT at 7C40h. 

8. Repeat steps 4 through 7 for subsequent blocks. The context for OFB mode consists of both the AES encryption key and the encryption output from the most recent block. Save the encryption block output from TEXTA at 7C20h to be used as the IV when resuming the operation for additional blocks. 

#### 15.3.3.5 Counter Mode (CTR) 

Counter mode is not directly supported by hardware, but can be implemented with software assistance. In CTR mode, a counter is used as the input to the encryption block. The encrypted output is then XORed with the plaintext to yield the ciphertext, or vice versa. The counter does not necessarily need to be a true counter; any practically non-repeating function will suffice. When using CTR mode, the application must load the counter value before each block. 

Since each block depends on the counter value, identical subsequent plaintext blocks will yield different ciphertext blocks. Whether or not these blocks are independent will depend on the selected counter function. Figure 15-5 shows the use of CTR mode for encryption and decryption. 

5. Copy the ciphertext message to TEXTB at 7C30h. 

#### **FIGURE 15-5: CTR ENCRYPTION AND DECRYPTION** 



<!-- Start of picture text -->
ENCRYPTION DECRYPTION<br>CTR0 Key CTR1 Key CTR0 Key CTR1 Key<br>DATA KEY DATA KEY DATA KEY DATA KEY<br>ENCRYPTER ENCRYPTER ENCRYPTER ENCRYPTER<br>Plaintext0 Plaintext1 Ciphertext0 Ciphertext1<br>Ciphertext0 Ciphertext1 Plaintext0 Plaintext1<br><!-- End of picture text -->

DS39935C-page 134 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

To encrypt a block using CTR mode: 

1. Load the encryption key as described in **Section 15.3.1 “Key Support”** . 

2. Set AESOP<1:0> (ECON1<10:9>) to ‘ `00` ’. 

3. Copy the counter value to TEXTA at 7C20h. 

4. Set AESST (ECON1<11>) to initiate the encryption. 

5. Copy the plaintext message to TEXTB at 7C30h. 

6. Wait for the hardware to clear AESST. 

7. Read the ciphertext message from XOROUT at 7C40h. 

8. Repeat steps 3 through 7 for subsequent blocks. 

To decrypt a block using CTR mode: 

1. Load the encryption key as described in **Section 15.3.1 “Key Support”** . Note that this mode does not make use of a decryption key. 

2. Set AESOP<1:0> to ‘ `00` ’. 

3. Copy the counter value to TEXTA at 7C20h. 

4. Set AESST to initiate the encryption. 

5. Copy the ciphertext message to TEXTB at 7C30h. 

6. Wait for the hardware to clear AESST. 

7. Read the plaintext message from XOROUT at 7C40h. 

8. Repeat steps 3 through 7 for subsequent blocks. 

The context for CTR mode consists of the AES encryption key and the counter value. It is up to the application to determine what needs to be saved for the counter value context. 

DS39935C-page 135 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **NOTES:** 

DS39935C-page 136 

 2010 Microchip Technology Inc. 


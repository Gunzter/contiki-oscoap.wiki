### This page aims at explaining the source code of er-oscoap, the intended audience is anyone interested in developing or evaluating OSCOAP
This introduction assumes a basic understanding of the OSCOAP draft.

For those unfamiliar with Contiki-OS "libraries" are placed in the IMHO misnamed folder "apps". The app we are interested in here is of course er-oscoap. er-oscoap is an extended version of er-coap, it provides all coap functionality and also lets a developer send and receive OSCOAP messages.

The files unique to er-oscoap is er-oscoap-int.h, er-oscoap.c&h, opt-cbor.c&h, opt-cose.c&h and cose-aes-ccm.c&h.

### er-oscoap-int.h
Defines the OSCOAP security context.

### opt-cbor and opt-cose 
Implements CBOR (Compact Binary Object Representation) and COSE (CBOR Object Signing and Encryption). This is minimal implementations that incude the bare minimum needed to send and receive OSCOAP messages. 

### cose-aes-ccm
Is a modified version of ccm-star from the Contiki-OS, This is a AEAD (Authenticated Encryption with Additional Data) that is used to encrypt the COSE objects in the OSCOAP protocol. The AES-128 implementation used is the default implementation from Contiki-OS, Hardware support will hopefully be implemented.

### er-oscoap
This file contains the main logic of the OSCOAP protocol. The main points of notice here is the functions **oscoap_prepare_message** and **oscoap_decode_packet**. 
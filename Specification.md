## Magic Number

There are decimals from the ASCII set: https://en.wikipedia.org/wiki/ASCII

**MAIN:**   
0x67  // C  
0x84  // T  
0x89  // Y  
0x23  // ETB (End of Transmission Block)  

Value: 0x23898467

**TEST:**   
0x67  // C  
0x84  // T  
0x89  // Y  
0x26  // SUB (Substitute)  

Value: 0x26898467

**REG-TEST:**   
0x67  // C  
0x84  // T  
0x89  // Y  
0x21  // NAK (Negative Acknowledgement)  

Value: 0x21898467

## Network Ports

**MAIN:**   
4333 (P2P)   
4334 (RCP)   
4335 (API)   
4336 (WS)   

**REGTEST:**   
14333 (P2P)   
14334 (RCP)   
14335 (API)   
14336 (WS)   

**TEST:**   
24333 (P2P)   
24334 (RCP)   
24335 (API)   
24336 (WS)   

## Coin Type

4200 or 4535 - https://github.com/satoshilabs/slips/blob/master/slip-0044.md

## Address

PUBKEY_ADDRESS: 28 gives us C for P2PKH (Pay-To-Public-Key-Hash)   
SCRIPT_ADDRESS: 88 gives us c for P2SH (Pay-To-Script-Hash)   
SECRET_KEY: 237 gives us c for compressed WIF and 8 for uncompressed   

list: https://en.bitcoin.it/wiki/List_of_address_prefixes   

## Genesis

Timestamp: https://morgenbladet.no/aktuelt/2017/08/privatlivets-fred-i-liberstad

## Client

Agent: CityChain


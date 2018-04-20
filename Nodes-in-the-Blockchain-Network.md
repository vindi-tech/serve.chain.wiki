# Network Nodes
Nodes are points in the network which store the blockchain and send to other nodes for verification and synchronization. When using serve.coin, each user should create a node upon registration and this node should be unique. For the unique address each user should run the application on a unique port.

![](https://cdn.dribbble.com/users/1484654/screenshots/4292957/attachments/979278/crypto_payments_2.png)

## Example

**Alice :** http://localhost:3000/blocks

**Bob :** http://localhost:3002/blocks

This allows each user to maintain its own "node" and copy of the blockchain
Users receive data when another peer performs a post request to their address. Upon the post request the receiving peer attempts to validate the block and then adds it to the entire blockchain then shares the new block between all peers.

Example
In the example lets say Bob send alice 1 token

**Alice :** [{index: 0, hash :'000030w0w0'}]
**Bob :** [{index: 0, hash: 000030w0w0}]

**Bob** = send(Alice, Alice, 1)

**Bob** would generate a new block 
**NewBlock** : `{index: 1, hash:'0x0c0ek'},`

![](https://image.slidesharecdn.com/coqbzj2yqqwbi7l00aso-signature-8e37ebc6495c7d6063b42449e4cd455a3188d45846f27819820d9a9e52f6e6b3-poli-150514060710-lva1-app6892/95/bitcoin-cryptocurrency-19-638.jpg?cb=1431583748)

## Send
The function **send()** creates the **next block** and performs a post request which is handled inside the application by Express.js

When Bob performs the send function he also performs a post request to his own node so...

send('localhost:3000', 'Alice', 1)
send('localhost:3002', 'Alice', 1)

Which in more step by step detail would look like this :

**Bob** 
`NewBlock :{index: 1, hash:'0x0c0ek'},`


### 1ST SEND 
this is where bob sends alice the coins and a copy of the block

send('localhost:3000', 'Alice', 1)

### 2ND SEND
this is where Bob sends Alice the coins and sends himself a copy of the block

send('localhost:3000', 'Alice', 1)

The result would be

**ALICE'S COPY**

  **Previous Blockchain**
`[`

  `{ index: 0, hash :'000030w0w0'}, `

`]`

  **New Blockchain**

`[`

  `{ index: 0, hash :'000030w0w0'}, `

  `{ index: 1, hash:'0x0c0ek' },`

`]`

**BOB'S COPY**

**Previous Blockchain**
`[
  { index: 0, hash :'000030w0w0'}, 
 ]`

  **New Blockchain**
`[
  { index: 0, hash :'000030w0w0'}, 
  { index: 1, hash:'0x0c0ek' },
 ]`

Compare to get the full blockchain

***

**BLOCKCHAIN**

                      **BOB'S**                                                             **ALIC**                                                                                                                                      

               [                                                                         [
                { index: 0, hash :'000030w0w0'},                                           { index: 0, hash:'000030w0w0'},           
                { index: 1, hash:'0x0c0ek' },                                              { index: 1, hash:'0x0c0ek' },
               ]                                                                         ]

Total Users : 2

Block[a].hash === Block[b].hash 

***

**MAIN BLOCKCHAIN**

// there were 2 votes for yes and 2 users so the voting poll is 100%

`[`
  `{ index: 0, hash :'000030w0w0', votes: 2, totalUsers:2, poll: 100}, `

  `{ index: 1, hash:'0x0c0ek', , votes: 2, totalUsers:2, poll: 100},`
`]`

***
***

**EXAMPLE INVALID BLOCKCHAIN**

**ALICE'S COPY**

`[`

  `{ index: 0, hash :'000030w0w0'}, `

  `{ index: 1, hash:'0x0c0ek' },`

`]`

**BOB'S COPY**


`[`

  `{ index: 0, hash :'000030w0w0'}, `

  `{ index: 1, hash:'0x0c0ek' },`

`]`

**CROOK'S COPY**


`[`

  `{ index: 0, hash :'000030w0w0'}, `

  `{ index: 1, hash:'0V9W' },`

`]`

Block[a].hash === Block[b].hash  && Block[c].hash === Block[b].hash && Block[c].hash === Block[a].hash
if true return true
else return Block.hash thats invalid // Block[1]

***

In our example with a bad actor the above would return the invalid block which would be Crook.Block[1]

**UNVERIFIED BLOCKCHAIN**

`[`

  `{ index: 0, hash :'000030w0w0', votes: 3, totalUsers:3, poll: 100}, `

  `{ index: 1, hash:'0x0c0ek', , votes: 3, totalUsers:3, poll: 100},`

  `{ index: 1, hash:'0V9W', , votes: 3, totalUsers:1, poll: 33.3}, `

`]`

***

**BLOCKS INTERFERING**

 V { index: 1, hash:'0x0c0ek', , votes: 3, totalUsers:3, poll: 100}
                            Compare   
 X { index: 1, hash:'0V9W', , votes: 3, totalUsers:1, poll: 33.3},



Since Block V has more votes it goes into the main blockchain while Block X gets dropped and the node that created it Syncs the whole blockchain. Resulting in...


|                              **Bob's**                         |                  Crook                            | 
| -------------------------------------------------------------- |----------------------------------------           |
| V { index: 1, hash:'0x0c0ek', , votes: 3, poll: 100}        | ~~V { index: 1, hash:'0x0c0ek',votes: 3, poll:33.3~~ |


**Verified and Voted Blockchain**


`[`

  `{ index: 0, hash :'000030w0w0', votes: 3, totalUsers: 3, poll: 100}, `

  `{ index: 1, hash:'0x0c0ek', votes: 2, totalUsers: 3, poll: 66.67},`

 `]`
***

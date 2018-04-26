# Decentralized Internet with Apps 💻 💎 
The internet is already decentralized but the way we store data is centralized. This allows those central entities to have control over the data that they store and in exchange give you their service. Those entities can share, delete, sell, or do what you have them but they have control. Blockchain tech has brought hope back to users when it comes to storing data and you can tell by the uprising of the cryptocurrencies Bitcoin and Ethereum. Both have digital assets stored on a blockchain and Ethereum has smart contracts which allow applications to run on the Ethereum blockchain. Platforms like this are important mile markers along our path of decentralization. They will offer inspiration to the next generation of platforms which hopefully bring the decentralized app structure that we want. What that is of course is the question we are still answering. The idea of running apps on a blockchain while still allowing users to control data is what we want to discuss here.

## The internet on the Ethereum Blockchain
Allows us to run smart contracts and create currencies but in terms of storing and sharing data the only data being stored here is that of transactions. When it comes to holstering data transfer between users and applications for the purpose of sharing while keeping unshared data private is still something yet to be done as far as I can tell. That is something i have a view on how to solve that also allows for a few other features like allowing users to sell their data or share their data with specific apps or users on the blockchain while keeping other data private from other apps or users. 

## Blocks are truly the Foundation
When discussing blocks I am referring to a record that contains data as well as a hash to identify it uniquely. Currently blocks only hold information on transactions but I believe they can be the key to so much more.

### Strengthening the Foundation
We should use blocks to hold all kinds of data instead of adding a new element to the existing architecture of blockchain because blocks work and allowing them to hold more weight in data only strengthens the foundation of blockchain. It will be similar to Ethereum or Bitcoin blocks but these will be the places users store data, send data, share data, sell data, buy data, and sign up for applications. 

#### Blocks allow users to :
- store
- send
- share
- sell
- sign up
- buy

### The Changes are Simple
Instead of a block only storing data of a transaction it can store data on anything. Let's take the existing block structure ...

![](https://a.c-dn.net/c/content/igcom/en_GB/ig-financial-markets/market-news-and-analysis/view-ig/2018/03/12/what-is-blockchain-technology/jcr%3Acontent/newspar3/textimage_719546050/image.webimg.png/1520871257381.png)

**Existing block structure**

      `Index: 1,`

      `Time: 4/25/18 12:02pm,`

      `previousHash: 0000,`

      `data:{ j sends 5 to b },`

      `hash: 6u92,`

The blocks data would hold transaction information to be executed. 

Instead what if we store the users legal name? Well, here is how that would work.

**New block structure**

     `Index: 1,`

      `Time: 4/25/18 12:02pm,`

      `previousHash: 6u92,`

       `data : {`
        
           `from: jx930,`

           `legalName: 'Jordan Wilson',`

      `}`

      `hash: 8y5c9,`

### The Results are Endless
Allowing users to store any kind of data already puts us on the stage to allow exchange of this data between peers but imagine applications which can now access this data. User control and privacy aside for the moment. User jx930 can now use this block to sign up or share data with applications. We will get more into permissions and all that shortly.

## A New Block Structure : Morph Blocks
This block structure allowing users to add any data will be called, "**Morph Blocks**," due to their ability to contain any data. I coined this phrase, in lack of a better. They can be used to store verifiable user data that remains in the users control by using linking them in a blockchain. The data can be sold or transferred to peers or applications like Facebook.

## Implementing Morph Blocks : For the User 🤵 
We will discuss implementing the use of morph block's as well as provide some examples and use cases. In a lot of instances they're are multiple ways these blocks can be implemented and we will try to discuss them in detail.

### Storing Data 
When implementing blocks to 'store'


 - _Terminal 1: Geth Node_
 - _Terminal 2: Geth Console_
 - **_Terminal 3: Truffle Project Directory_**

For greater reference, read the [truffle docs](http://truffleframework.com/docs/getting_started/installation) 

## 3.0.) Install Truffle

### Command

_In a new terminal window_

**Install truffle**

`npm install -g truffle`


## 3.1) Create a Project skeleton

### Commands

_In your project directory:_

**Create Project Directory and Unbox Truffle MetaCoin** 
```
mkdir <project name>
cd <project name>
truffle unbox metacoin
```

**Remove unnecessary files from MetaCoin**
```
rm contracts/ConvertLib.sol;
rm contracts/MetaCoin.sol;
rm test/metacoin.js;
rm test/testmetacoin.sol;
```
**ALT. Setup a barebones truffle project** 

```
mkdir <project name>
cd <project name>
truffle init
```

### Explanation

We can finally setup our project in truffle. 
Truffle has many boilerplates  available through _truffle boxes_. We will use the _MetaCoin_ box to initialize our project. 

Let's **Create Project Directory and Unbox Truffle MetaCoin** .

```
mkdir <project name>
cd <project name>
truffle unbox metacoin
```

The MetaCoin boilerplate sets a few files up which will ease explanation for the sake of this tutorial (such as deployment scripts and truffle.js), but we don't actually care about the MetaCoin-related code. We can delete all contract and tests associated with MetaCoin. 

Go ahead and **Remove unnecessary files from MetaCoin**.

```
rm contracts/ConvertLib.sol;
rm contracts/MetaCoin.sol;
rm test/metacoin.js;
rm test/testmetacoin.sol;
```

Now we’re good to go. 


## 3.2) Set up truffle.js 

### Code

_In project directory:_


_In text editor:_

**truffle.js**

```
//truffle.js
const Web3 = require("web3");
const web3 = new Web3();

module.exports = {
  networks: {
    development: {
      host: "localhost",
      port: 8545,
      network_id: "*" // Match any network id
    },
    ropsten: {
      host: "localhost",
      port: 8545,
      network_id: 3,
      gas: 4600000,
      gasPrice: web3.toWei("21", "gwei")
    },
  }
};

```

### Explanation

We will set up truffle config to connect to our running geth client.
We need to connect to our personal geth client to be able to deploy contracts.

There is a method to set this up using Infura but we can [talk about that later.](http://truffleframework.com/tutorials/using-infura-custom-provider)

## 3.3) Write Your Contracts

### Commands

_In project directory:_

**Contract Code**

`personal.newAccount()` -> Enter password at prompt. 

**Query Accounts**


### Explanation



## 3.4) Modify Your Deploy Script.

### Commands

**Check Account Balance** 

 - `web3.eth.getBalance(web3.eth.accounts[0])` - returns balance in wei

 - `web3.fromWei(eth.getBalance(eth.accounts[0]))` - returns balance in ETH

### Explanation


## 3.5) Compile Your Contracts

## 3.6) Get Ready to Deploy Your Contracts

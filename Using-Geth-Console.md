**_Window 2: Geth Console_**

## 0.) Attach a new shell to a geth console session.

### Command

_In a new terminal window:_

`geth attach ~/Library/Ethereum/testnet/geth.ipc`

### Explanation 

This uses the ipcpath you set with `--ipcpath` when starting your geth node. 

This command uses the specified IPC endpoint to open a geth console session in a separate terminal window.

`geth attach ~/Library/Ethereum/testnet/geth.ipc`


## 1.) Check sync status

### Command

_In geth console:_

`web3.eth.syncing`

### Explanation

Before we can use our node for anything, we have to make sure it is fully synced. 

Check the sync status with:

`web3.eth.syncing`

If your node is finished syncing, `eth.syncing` will return `false`.

If your node is not finished syncing, you will see a JSON output with the parameters of the sync status:

```
//Fully synced
> eth.syncing
false

//Not fully synced
> eth.syncing
{
  currentBlock: 2847905,
  highestBlock: 2848197,
  knownStates: 35829,
  pulledStates: 25807,
  startingBlock: 2847842
}
```
**_Wait for a full sync before you continue._** 

## 2.) Check network-status

### Command 

_In geth console:_

`web3.version.network`

### Explanation

This will return the networkID of the network your node is connected to.

We are connected to the Ropsten testnet so we are expecting a networkId of `3`

```
> web3.version.network
"3"
```

For a list of all available networkIDs on Ethereum [click here](https://ethereum.stackexchange.com/questions/17051/how-to-select-a-network-id-or-is-there-a-list-of-network-ids)



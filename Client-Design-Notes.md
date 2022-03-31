# Client Design Notes

## Flows

### Join Room

After received the contract address, the client generate local VRF keypair and a random number, call on-chain contract's `join` method to join the room.

### Happy Flow

1. Keep polling the on-chain contract's status, wait for it to become `WAIT_FOR_RANDOM_SEED`, then restore the local contract instance using the on-chain contract state, join the relayer room and start subscribing messages.

2. When receiving a message from the relayer, feed it to the local contract's `process_message` method.

3. Keep polling local contract state and monitor logs:

   1. When `roomStatus == WAIT_FOR_RANDOM_SEED`:

      1. Check if the user hasn't revealed the secret number, prepare the `REVEAL_SEED` message, and wait for the user to sign.

   2. When `roomStatus == WAIT_FOR_BET`:

      1. If no checkpoint, notice the user sign a `checkpoint` and wait for the signatures of other players.
      2. If the user hasn't put bet, notice the user to `PUT_BET` (make a choice and sign the message).

   3. When `roomStatus == WAIT_FOR_OPEN_CARD`:

      1. If no checkpoint, notice the user sign a `checkpoint` and wait for the signatures of other players.
      2. If the user hasn't revealed the VRF number, prepare the `OPEN_CARD` message and wait for the user to sign.

   4. When seeing the event `RoundFinish(cardsOpened)`, show the open card result to the user.

      *For the web frontend, steps 2 and 4 should not run asynchronously, how to handle that?*

   5. When `roomStatus == ENDED`:

      1. If no checkpoint, wait for the user to sign a `checkpoint` and wait for the signatures of other players.
      2. Submit the checkpoint to on-chain contract, contract will checkout and destroy the room, client quit.

## Local EVM

- Sync contract state from on-chain contract when game started by enumerating storage slot.

- Call EVM contract like a local object.
- Restore local contract state by enumerating storage slots.

## Chat Room Subscriber

Subscribe to all the messages broadcasted in the chat room.

## Message And Transaction Signer

Call external wallet to sign messages and transactions, and broadcast transactions.

## Persistent Storage

Must:

- The VRF private key
- The partial seed number

Maybe:

- The contract state, we can restore by replaying the messages stored by the relayer server.
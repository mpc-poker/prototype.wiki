# Client Design Notes

## Flows

### Happy Flow

1. When on-chain contract's status > 0, reset local contract using on-chain contract state, start subscribing messages from relayer (relayer retains and resend old messages when clients connects).

2. When received message from relayer, feed the message to local contract's `process_message` method.

3. Keep polling local contract state and monitor on-chain logs:

   1. When `roomStatus == WAIT_FOR_RANDOM_SEED`:

      1. Check if user haven't revealed the secret number, prepare the `REVEAL_SEED` message and notice user to sign.

   2. When `roomStatus == WAIT_FOR_BET`:

      1. If no checkpoint, notice user to sign a `checkpoint` and wait for signatures of other players.
      2. If user haven't put bet, notice user to `PUT_BET` (make a choice and sign the message).

   3. When `roomStatus == WAIT_FOR_OPEN_CARD`:

      1. If no checkpoint, notice user to sign a `checkpoint` and wait for signatures of other players.
      2. If user haven't revealed the VRF number, prepare the `OPEN_CARD` message and notice user to sign.

   4. When received the event `RoundFinish(cardsOpened)`, show the open card result to user.

      *For web frontend, step 2 and 4 should not run asynchronously, how to handle that?*

   5. When `roomStatus == ENDED`:

      1. If no checkpoint, notice user to sign a `checkpoint` and wait for signatures of other players.
      2. Submit the checkpoint to on-chain contract, contract will checkout and destroy the room, client quit.

## Local EVM

- Sync contract state from on-chain contract when game started by enumerating storage slot.

- Call EVM contract like a local object.
- Restore local contract state by enumerating storage slots.

## Chat Room Subscriber

Subscribe to all the messages broadcasted in the chat room.

## Message And Transaction Signer

Call external wallet to sign messages and transactions, and broadcast transactions.

## Persistent Database

Must:

- The VRF private key
- The partial seed number

Maybe:

- The contract state, we can restore by replaying the messages stored by relayer server.
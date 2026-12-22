# honeyamp-media

These GIFs show how [honeyamp](https://github.com/archhaze24/honeyamp) responds to input and playback events.
[Browse the recordings](clips/) or follow a [journey](https://github.com/archhaze24/honeyamp/tree/main/journeys)
to see the starting state, shortcut and expected result.

The recordings use sample libraries and simulated services. A sign-in demo does not connect to a real account.
The [motion index](https://github.com/archhaze24/honeyamp/blob/main/journeys/motion.md) labels examples recorded before a fix.

## Updating a recording

1. Quit honeyamp and run `honeyamp --demo` for a made-up library. For features the demo lacks, use a separate
   OS user account with your own sample files. Keep personal paths, notifications, credentials and real sign-in codes
   out of every frame. Skip account screens unless you have a simulated service.
2. Record the initial state, the action and the result. Include the return or cancellation when it matters.
   Check the entire loop for private data and unintended flashes. Remove metadata before sharing.
3. Replace the GIF in `clips/` or add a new one with a short lowercase name such as `grid-filter.gif`.
   Open a pull request here and include the player pull request URL.
4. After the merge, copy the full ID of the commit that added the GIF to `main`. In the player checkout, follow the
   [recording instructions](https://github.com/archhaze24/honeyamp/tree/main/journeys#recordings)
   to link the GIF to its event and check the file against that commit.

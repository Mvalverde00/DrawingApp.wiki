# Persisting Data

### CacheManager
Rather than directly committing a command to the database every time a request is made (which would be impossible, or at least very laggy for any non-trivial amount of requests), commands are temporarily stored in memory.  The CacheManager stores these commands in a list, `completed_data_structures`.  These commands can be accessed by a new client connecting to the room, in conjunction with commands already in the database, to sync the client with the room's current state.

The CacheManager is also responsible for commands that are currently in progress.  These commands are temporarily stored in the `in_progress_data_structures` array, and can be used to sync a newly connected client with any commands that are still in progress.  Once the command is completed, it is moved to the `completed_data_structures` array.

### PersistenceController
The PersistenceController is responsible for periodically committing and deleting all cached commands.  Thus, it handles all interactions with the database related to creating, editing, or deleting a command.  Clearing a room is the only command that is *not* cached first and bulk-executed later.  Clearing a room will directly trigger a delete query in the database, since it cannot be spammed like adding or editing a command.

### Limitations
Almost everything a user does can be stored and reliably sent to others, with the exception of the redo history.  Redo history is only cached in-browser, and thus will be lost on page refresh.  Also, it is worth noting that undo and redo histories are global, meaning you can undo and redo commands submitted by other people.
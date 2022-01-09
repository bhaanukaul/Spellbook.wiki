Welcome to the Spellbook wiki!


Ideas/Notes
---
* Syncing remote and local spellbooks:
 1) Could have a config file with nicknamed sections for each spellbook you want to search.
    ```
    [dockerbook]
    location="/home/user/.config/Spellbook/spellbooks/dockerbook.db

    [keightsbook]
    location="/home/user/.config/Spellbook/spellbooks/keightsbook.db
    ```
    add a command to search a specific book 
    ```shell
    $ spellbook find "ps" --book keightsbook
    ```
    This would allow having multiple spellbook references without having to merge the existing databases into one large sqlite file. This would also be a local cache for a remote spellbook. Only thing to program would be adding changes to the local cache of the remote spellbook, and syncing those changes. Could initially require a connection to the remote spellbook to update it, and not allow write access to the local cache. 
    
2) Server syncing has modes for anonymous read, authenticated read, and authenticated write. For publicly available Spellbook instances, let the admin allow unauthenticated/anonymous users to clone the spellbook, but not write to the spellbook. 

3) use Github or any remote json file as "hosting" for the Spellbook(s). The spells would be stored in a json file in a repo. The spellbook cli would download the json and load it into a local sqlite db file. The API server could also have this functionality. 
   ```shell
   $ # A remote server could be a conglomeration of multiple spellbooks
   $ spellbook-server add remote <alias> github.com/user/repo/folder/spellbook.json
   $ spellbook-server sync <alias> //this just appends the spells from the spellbook.json into the local db. by default would by sqlite. 
   $ ls spellbook/server/directory/
   remotes/ spellbook.db
   $ ls spellbook/server/directory/remotes/
   alias1/ alias2/ alias3/
   $ ls spellbook/server/directory/remotes/alias1/
   spellbook.json
   ```

   ```shell
   $ # A local spellbook-cli would not be a conglomeration, but keep each individual alias in its own sqlite db file.
   $ spellbook add remote alias github.com/user/repo/folder/spellbook.com
   $ spellbook sync alias
   $ ls spellbook/server/directory/remotes/alias1/
   spellbook.json spellbook.db
   $ spellbook find tag kubectl --alias alias1
   ```

   ```shell
   $ # A local spellbook could also search the remote server
   $ spellbook find tag kubectl --server server-alias
   $ cat ~/.config/Spellbook/Spellbook.ini
   [server-alias]
   url=http(s)://my.spellbook.server/
   ```

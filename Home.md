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
    
2) Server syncing has anonymous READ variable, authenticated read, and authenticated write modes. For publicly available Spellbook instances, let the admin allow unauthenticated/anonymous users to clone the spellbook, but not write to the spellbook. 
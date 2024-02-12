## How to get the ID of a role/channel/category?
Navigate to the `User Settings` in your discord client then click on `Advanced` and enable `Developer Mode`.  

![Developer Mode Setting](https://imgur.com/3FATEFC.png)  
After enabling Developer Mode, you can now right click a role, category or channel then click `Copy ID`.

## How to properly add role IDs in the config file?
Some default options that use role IDs have an empty array `[]`, which indicates that no role IDs are specified in that case. To properly add role IDs to it, you would have to use the following format: `support_role_ids: ["ID", "ID", "ID"]`   
Example: `support_role_ids: ["000000000000000000", "111111111111111111"]`
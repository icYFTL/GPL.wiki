Welcome to the GPL wiki!

***

Here I'll try to explain how to use GPL.

1. Download python 3.x.x from https://www.python.org/ (and install).
2. Download or clone script. (and unzip it, if downloaded).
3. Configure **Config.py**:
   *  Get your **[VK User Access Token](https://oauth.vk.com/authorize?client_id=6949573&scope=offline,friends&redirect_uri=https://oauth.vk.com/blank.html&display=page&response_type=token&revoke=1 "Get user's access token VK")** and paste it between '' near **user_vk_access_token**. Like **user_vk_access_token = 'xxx'**
   *  If you don't want to save results of script into txt files -> set **save_results = False**
   *  If you want to use this script like module for your own project -> set **module_mod = False**
4. Open **cmd** (if _windows_) or terminal (_OSX, linux_) and change directory into script's location directory.
5. Write `python3 GPL.py` .
6. Follow instructions.

By the way, you can use it from terminal.
For example: `python3 GPL.py -access=xxx -user_id=123`

***

VK User Access Token is string which length is 85 symbols.  
It begins from `"access_token="` ***(without '=')*** to `&`
    


If you wish to log in without sending your password, either because you log in using Google/Facebook/Apple, or you simply don't want to risk it, you can login with your cookies instead, as that's all the bot needs to fetch your daily shop.  

Cookies also use an alternate auth flow, so if /login doesn't work for some reason, try see if /cookies works instead.

That being said, your cookies can still be used to log into your account just like your password, both in-game and on the website, and in some ways they are less secure because they bypass [2FA](https://www.riotgames.com/en/news/multi-factor-authentication-has-arrived).  

Overall, be careful what you do with them.

## How to get your Riot cookies

This guide uses Chrome, but should also work Edge/Opera. Firefox doesn't work, because it doesn't show your whole cookies if they are too long.

First, go to [account.riotgames.com](https://account.riotgames.com/) and make sure you are logged in. Also make sure you ticked _Remember me_ when you logged in, otherwise it will log you out of the bot after 24h!

Then:

1. Open a new tab and press `F12` (or `Ctrl+Shift+I`/`⌥⌘I`) to open the devtools, and head to the `Network` tab on the top right.
2. With the Network tab open, open the following link on that tab: `https://auth.riotgames.com/`  
**Note:** You will see a page saying *An error occured!* That is completely normal, ignore it.
3. A new network request should appear called `auth.riotgames.com` in the Network tab, click on it.

<img src="https://user-images.githubusercontent.com/20621396/134549149-058975d4-5680-42ff-b282-fe6c0f349c5c.png" alt="valorant demo" width="700"/>

<br></br>

4. In the new window that appeared, scroll all the way down to the paragraph called `Request Headers` and look for the `cookie` header.

<img src="https://user-images.githubusercontent.com/20621396/134550706-76d1b5a0-ed45-454f-9f4c-e0740a4c6a27.png" alt="valorant demo" width="1000"/>

<br></br>

Those are your cookies, you can use them with the `/cookies` command.

## Common errors when logging in via cookies *(thanks neqless!)*

### `An error occurred! Please try again later.` on auth.riotgames.com
This error is normal and does not pose a problem.  
You can simply continue following the steps.

### You can't find the cookie inside DevTools (F12):
Make sure you are logged in on account.riotgames.com, press F12 on that page, and change the page to auth.riotgames.com without opening a new tab.

### Pasting the cookie inside `/cookie ___` doesn’t work:
This happens because the cookie is too long. Simply copy the cookie in halves. Paste the first half into `/cookie ___` (don’t press Enter yet), then copy the second half and paste it directly after the first half (without spaces, etc.).  
Then press Enter.

### `There was an error trying to do that! I blame Riot. undefined`
Reload the auth.riotgames.com page and copy the cookie again.  
Sometimes the cookie is either longer or shorter than it’s supposed to be.

### `Invalid username or password!`
Make sure you are copying the cookies from <ins>auth</ins>.riotgames.com, not <ins>account</ins>.riotgames.com! Take a look at step 2 above.
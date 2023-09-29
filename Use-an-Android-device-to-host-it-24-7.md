This is a guide to host the bot on an Android device.

If you have an old Android phone lying around, you can use it as a free 24/7 server (without paying for a VPS).

Unless your phone is from 2010, you should have no trouble with performance as the bot is quite optimised. The only problem might be the amount of RAM, but as long as the bot is in less than 100 servers, it won't use more than 100MB (most phones have at least 2GB).

_This guide was written by the incredible [Zoldrine97](https://github.com/ZOLDRINE97)! Huge thanks for figuring all this out and writing the guide, much love! ❤️❤️_

---

1. Create a Discord bot: https://discord.com/developers/applications
2. Invite the bot to your Discord server:

Go to the **OAuth2 tab**, then click on **URL Generator**. You'll see a page like this one:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/22733bb9-a8e4-4fbc-8904-d8e67a97dbf0)

3. In the `Scopes` panel, select `applications.commands` and `bot`.  
Then in the `Bot permissions` panel, select the following:
- Read Messages/View Channels
- Send Messages
- Embed Links
- Use External Emojis

4. Download the bot files on GitHub: Go to the bot's [homepage](https://github.com/giorgi-o/SkinPeek) and click on `Download` in the `Installation` section:   

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/961ca45b-a45e-4fc3-b4be-e22589775871)

5. Install the RAR app:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/ea69e4d5-77c5-4c0c-b359-b603d4e3845f)

6. Open the Bot files with the RAR application
7. Extract the files by clicking on the file and selecting `Extract files...`:  

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/b407a67c-883b-48dd-bbe3-e5bd2bab6d1f)

Then select `Browse`:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/580d1dfe-b150-4001-b643-c385172a5f29)

Put it in your main folder and press `OK`:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/017fbb9d-dd98-4a0a-b255-cc6f9fb6ab6e)

And press `OK` again:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/fa1f1e99-3f61-45ec-b690-8cf52457f9b3)

8. [Optional] Rename the `SknPeek-Master` folder to `ValorantShop` or similar, so that it will be easier to write later on:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/424692a9-4a0c-4593-8d36-5a4f1ce4e1b9)

9. Open the ValorantShop folder and rename the `config.json.example` file to `config.json`
10. Install the Acode app:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/97362e50-68c5-4702-92e3-053f5d38f305)

11. Open the Acode app and click on the 3 dots on the top-right hand corner:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/bf09453a-6932-4be8-957d-24e260473af3)

12. Press `Files`, and go to your internal storage where the ValorantShop folder is:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/8cba135f-6a12-41ce-97d0-e092736b83ba)

Open `ValorantShop` then `config.json`:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/b31e7498-6533-4abf-8a1e-5351f8baed90)

You will the see something like this:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/166e51dd-98be-4bd1-b092-02fe2752b41a)

We now need to put your bot token in this file.

13. Go back to the Discord Developer portal and open the `Bot` tab:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/e01648df-a3dd-49a3-ab83-287569d2d95d)

Press `Reset Token` and copy the token.

> WARNING:  
> Never share your token! Anyone with the token can do bad things using your bot. Treat it like your password, and be careful what you do with it.

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/89469fb2-3f57-4994-ac7a-82f55ae70d4a)

14. Go back to Acode and paste the bot token where it says `token goes here`:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/dccf1c40-5fd1-432a-802a-6a79fcd411e2)
![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/7c598edd-1481-490f-bfbf-fda25fe8a727)

Click on the 3 dots on the top right, and click Save.

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/fc8a4f51-b3a9-4856-8c9c-1b29d4b13ed0)

15 Now install Temux. Make sure to install it from GitHub and not Google Play Store, because that one is outdated.

Here is the link: https://github.com/termux/termux-app/releases

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/184e94e0-f94b-4850-82a1-c957b58e5f1c)

16. Open Temux and write these commands to update Linux as well as other stuff:

- `uname -a` (to check if Linux is installed)

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/6a5ab317-8d9a-4bb2-bbf2-1155c4134c2a)

- `apt update`

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/979e53f6-b86a-4602-ae4f-2f3eed9b629d)

- `apt upgrade`  
When asked, press `Y` and Enter to continue:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/8850472e-85df-406d-918b-0879cca29b14)
![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/2cb86990-d6ad-442f-ab8f-afde5f1c6d36)

17. Now we'll install nodejs in our Linux.  
Use the command `pkg install nodejs`. When it asks, type `Y` and press Enter.

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/3b6858d3-7f31-4315-a0dd-b8a10ce1d6d7)

Now, type the command `termux-setup-storage`.  
A popup will appear to allow termux to access your files:

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/fbcbc242-9836-49e0-abc3-7dc5220dcdd0)

18. Now use the commands:
- `cd ../../../../../sdcard/ValorantShop`
- `npm i` (to install dependencies)

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/2211d60c-a635-4803-9c3f-5d5ae3da2942)

19. Now to turn on the bot. Whenever you want to start it, type the following commands:

- `cd ../../../../../sdcard/ValorantShop` (this command opens the ValorantShop folder)
- `node SkinPeek.js` (this command starts the bot)

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/8c7fb4af-99b2-4b7a-9bb8-235a62d320d3)

And if all works, you should see the bot online in Discord!

![image](https://github.com/giorgi-o/SkinPeek/assets/20621396/bf8a89ed-8958-4c5e-9abe-2ea3b833a2d8)

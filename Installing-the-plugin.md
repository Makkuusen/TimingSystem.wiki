To use my plugin you need to be able to create and use a MYSQL/MariaDB database. This is a service that is easily provided by most server hosts today. **However if you are running a local server**, you would have to find out a way to run your database on your own, which is not included in this guide.

## Adding database to a server host
Most minecraft server hosts enables you to create a database for use on your server. The graphical design might be a bit different on your host, but the steps are normally the same.

0. Make sure you are running a [Paper](https://papermc.io) server. Vanilla spigot server is not supported by the plugin.

1. Find the [latest release](https://github.com/Makkuusen/TimingSystem/releases) and add the .jar file it to your /plugins folder.

2. Make sure you have either WorldEdit or FastAsyncWorldEdit running on your server.

3. Create a database. In most server hosts there will be a database tab where you can create a new database.
![BBbx6wa](https://user-images.githubusercontent.com/45494209/197335550-aec85c3a-89f3-488f-98d1-948104a9412c.png)
![QLXVRSU](https://user-images.githubusercontent.com/45494209/197335576-ee19ec82-019c-4ef8-ad64-78beb5968574.png)

4. With the .jar file in /plugins. Start and stop your server to create the /plugins/TimingSystem folder. When this is created go and find the config.yml file. Here you want to fill out the host, port, database, username and password according to the information provided by your server host. Here is an example of how the information looks on my server host, your might look a bit different, but the information should still exist.

![LyvLYee](https://user-images.githubusercontent.com/45494209/197335833-65ff25b5-6fa8-41bf-bab9-7660e01e6d23.png)
![uWJwAfg](https://user-images.githubusercontent.com/45494209/197335809-31d616fe-2e98-4f7e-af5f-4470f51cdf8c.png)


5. Now start the server again and check if the plugin is working properly. If you have any issues, make sure to contact [support](https://discord.boatlabs.net) on our discord.

6. [OPTIONAL] If you want the leaderboards to work in game, you need to download [Holographic Displays 3.0.0](https://dev.bukkit.org/projects/holographic-displays/files/4056176/download) and add it to your /plugins folder.









Welcome to discord-paginator!

### Quick Start
install this module!


    pip install -U discord-paginator


### How to create Paginator
first, you have to put


    from discord_paginator import Page


Second, write your code!
ex)


    import discord
    from discord_slash import SlashCommand
    from discord_paginator import Page
    from discord.ext import commands
    intents = discord.Intents.default()
    intents.members = True
    client= commands.Bot("!", intents=intents)
    slash = SlashCommand(client, sync_commands=True)
    
    
    @client.event
    async def on_ready():
        print("logged into")
        print(client.user.name)
        print(client.user.id)
        print("================")
        await client.change_presence(status=discord.Status.online)
    
    @client.event
    async def on_message(message):
        if message.content=="paginator":
            await Page(bot=client,sendable=message,content=["hi","lol"],embeds=[discord.Embed(title="wow")],timeout=30).send()
    client.run("TOKEN")
And it's done!

### Help
If you still need help, join discord server for support!

https://discord.gg/E6uHCgXh54


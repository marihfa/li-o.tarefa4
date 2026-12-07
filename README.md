# lição tarefa 4

import discord
import random
from discord.ext import commands

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix='$', intents=intents)

@bot.event
async def on_ready():
    print(f'Estamos logados como {bot.user}')

@bot.command()
async def hello(ctx):
    await ctx.send(f'Olá! eu sou um bot {bot.user}!')

@bot.command()
async def heh(ctx, count_heh = 5):
    await ctx.send("he" * count_heh)

@bot.command()
async def meme(ctx):
    imagem = random.choice(['image.png', 'image1.png', 'image2.png'])

    with open('images/' + imagem, 'rb') as f:
        picture = discord.File(f)
        await ctx.send(file=picture)

bot.run("seu codigo aqui")

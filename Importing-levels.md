# Introduction

To be able to play your favorite tracks in AstroDX, you need to know how to import these levels properly.

> Things have changed in 2.x in terms of importing, so keep an eye out for some differences!


***


# Finding a source

There are a few methods to find levels.

1. [Create the level yourself](#create-the-level-yourself).
2. [Use an online chart database](#use-an-online-chart-database).
3. [Join our official Discord server for level sharing](##join-our-official-discord-server-for-level-sharing).

## Create the level yourself

There are a couple of viable charting options on the web today to choose from.
However, none of these are visually interactable editors, so you have to know some syntax to start.

The most popular charting language is **3simai**, which is also the only language AstroDX supports at the moment.

We recommend reading [The official 3simai documentation](https://w.atwiki.jp/simai/pages/25.html) before jumping into the deep waters of charting!

After you've familiarized yourself with the syntax, it's time to start charting, here are some charting tools:

1. [3simai](https://ux.getuploader.com/simai/)
2. [MajDataView / MajDataEdit](https://github.com/LingFeng-bbben/MajdataView)

It's normal for a charter to spend a good few hours on a single track, 
so take breaks once in a while and revise your charts often before releasing them.

Have fun charting!

## Use an online chart database

If you don't want to bother charting yourself, you also have the choice to find other people's charts on a database.

We've planned an official chart database for AstroDX v2.0, but it's not been published (yet).

On 3simai's official website, there's [a section for sharing custom fanmade charts](https://w.atwiki.jp/simai/pages/163.html).
They require a bit of converting to be able to work with AstroDX, 
but generally, you should be able to find the corresponding songs and patch everything together.

> We'll discuss how to make charts compatible with AstroDX in a later chapter.

## Join our official Discord server for level sharing

We have a Discord server! 
Players, charters, and developers can join the server and talk about AstroDX, share levels, discuss issues, etc.

If you feel like interacting with people or just want to watch us talk about the latest changes in AstroDX, feel free to join us!

Invite link: <https://discord.gg/6fpETgpvjZ>


***


# Level import overview

Now that you've got your levels to import, it's time to put them into the game.

To be able to import the files, you need access to `Internal Storage/Android/data`. 
We recommend using a file explorer that allows you to do so, like **MT管理器**.

After you've gained access, navigate to `Internal Storage/Android/data`, and we'll start from there.

> The file system has undergone major changes in 2.x. you can skip to the 2.x section directly.

## 1.x

Go to `./com.Reflektone.MaipadDX/`, and observe the file structure.

### File structure

```
com.Reflektone.MaipadDX
│   [0] chart-meta.fufu
│   [1] settings.json
├───[2] il2cpp
└───[3] local
    └───[4] default
        └───[5] tutorial
            │    [6] bg.jpg
            │    [7] maidata.txt
            ╵    [8] music.ogg
```

0. This file enables AstroDX to store local scores and offsets. **These data directly correspond to the folder name. If you rename the folders, your achievement will be erased**.
1. This file stores configuration files related to the game. It's directly editable in-game through **settings**, but you can also edit it manually.
2. IL2CPP enables Unity to pre-compile code for specific platforms. AOT compilation does increase build time, but it also improves compatibility with the target platform and can improve performance. [Read more...](https://docs.unity3d.com/Manual/IL2CPP.html)
3. The local level storage directory. All levels and categories should be managed in this folder.
4. The default category created at launch. You can also create categories under the same parent folder **`levels`**.
5. The built-in level imported at launch. You can import levels of the same structure under any category manually.
6. The background illustration for the level
7. **Required** - The core file containing chart data. **The game won't mark this as a valid import without this file.**
8. **Required** - The music file associated with the level. **The game won't mark this as a valid import without this file.**

`1.x` supports grouping by folders out of the box.
Because of this, you have to always group levels by folder, even though all you have is 1 level in some cases.


***


## 2.x

### 1.x to 2.x migration guide

Since 1.x, we've changed the package name from `MaipadDX` to `AstroDX` to clarify that AstroDX is not part of the Maipad series, and we've also made some changes to the way levels are stored. Because of this, you'll have to manually migrate the levels.

Here are the steps to migrate your levels:

> **WARNING**: Scores and level-specific data are not transferrable.

1. Ensure both AstroDX and MaipadDX are installed and launched at least once.
2. Navigate to `./com.Reflektone.MaipadDX/local/<any category folder>/`.
3. Select all level folders, and compress them into a `.zip` file.
4. On the compressed file, change the `.zip` extension to `.axco`.
5. Tap on the `.axco` file. In the `Open with...` pop-up, select `AstroDX`. AstroDX will import your levels automatically.
6. Import is complete. Delete `./com.Reflektone.MaipadDX/local/<any category folder>/` to get rid of leftover data.
7. Repeat steps 2 - 6 until all categories are migrated.

### File structure

Navigate to `./com.Reflektone.AstroDX/`, and observe the file structure.

Here's a brief dissection:

```
com.Reflektone.MaipadDX
│   [0] level-index.nya
│   [1] settings.json
├───[2] il2cpp
└───[3] levels
    └───[4] tutorial
            │    [5] bg.jpg
            │    [6] maidata.txt
            ╵    [7] music.ogg
```

0. This file enables AstroDX to store local scores, offsets, as well as collection data. **These data directly correspond to the folder name. If you rename the folders, your achievement will be erased**.
1. This file stores configuration files related to the game. It's directly editable in-game through **settings**, but you can also edit it manually.
2. IL2CPP enables Unity to pre-compile code for specific platforms. AOT compilation does increase build time, but it also improves compatibility with the target platform and can improve performance. [Read more...](https://docs.unity3d.com/Manual/IL2CPP.html)
3. The default category created at launch. You can also create categories under the same parent folder **`levels`**.
4. The built-in level imported at launch. You can import levels of the same structure under any category manually.
5. The background illustration for the level
6. **Required** - The core file containing chart data. **The game won't mark this as a valid import without this file.**
7. **Required** - The music file associated with the level. **The game won't mark this as a valid import without this file.**

## Automatic import methods

Starting from 2.0.dev-10, there are two automatic import methods. Level import, and collection import. 
To use them, simply tap on these files and select `AstroDX` in the `Open with...` pop-up.

Essentially, these are just `.zip` files with a modified extension name so that AstroDX recognizes these files.

### Level import

This allows you to import one level at a time. The creation process is as follows:

1. Navigate inside any level folder.
2. Select all files, and compress them into a `.zip` file.
3. On the compressed file, change the `.zip` extension to `.axlv`.

### Collection import

This allows you to import multiple levels at a time, as well as create an internal collection relationship. The creation process is as follows:

1. Select all level folders you wish to add and compress them into a `.zip` file.
2. On the compressed file, change the `.zip` extension to `.axco`.

# That's all!

Hopefully, you've learned a bit about how importing works in AstroDX, and have fun playing!

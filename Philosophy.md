# Introduction

DiscordPyCLI is meant to create easy-to-navigate and modify bot structures and boilerplates that can be used for any small or larger Python Discord bot projects. As it is an opinionated structure inspired by Node.js NPX and Vue CLI tools the goal is to create bots that are easy to monitor using the web UI, launch with simple commands as well as add boilerplates for extensions such as Banhammer.py, cogs and service classes. All in an effort to enforce the reusability of written code and decouple user interface logic from business logic.

# Main Bot File

The main bot file is where the bot variable or class resides, and in most cases will not even require a change when migrating to DiscordPyCLI besides the addition of a very simple `get_bot()` function in order to retrieve the bot that will be launched by the runner.

DiscordPyCLI will use this function to launch bots and monitor the newly instantiated process. It will also automatically ensure imports have been added to the system path and enable the GUI to suspend the process running process later on. As it uses `asyncio` to start these processes, the console will not be blocked and can be used the spin-up the embedded webserver.

**Note:** Extensions should not be loaded by this file anymore, as the CLI will handle this for you.

# Package File

The `bot.yaml` package file is another component inspired by Node.js `package.json` and will contain information such as the path to the main bot file, as well as extensions that need to be loaded, see more below. As it contains all the necessary meta-information about the bot and its folder structure it will allow the CLI to launch the process as well as setup additional boilerplate using the commands baked within.

# Extensions

Discord.py already offers a very clean solution for this purpose in the form of `load_extension()` which is why DiscordPyCLI will be enforcing that method for all sorts of features added to bots such as the aforementioned cogs and services. Templates for such extensions will be loaded from GitHub in the future which should avoid the need to modify the main bot file at all when adding extensions.
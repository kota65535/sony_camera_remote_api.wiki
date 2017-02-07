**Sony Camera Remote CLI** is a command line interface to perform remote shooting using Sony cameras.
It is bundled with `sony_camera_remote_api` gem, and can be invoked by **`sonycam`** command.
It has following subcommands.

|  Subcommand  | Description                 |
|--------------|-----------------------------|
| `still`      | Shoot a single still image  |
| `rapid`      | Do continuous shooting      |
| `intstill`   | Do interval still recording |
| `movie`      | Record a movie              |
| `looprec`    | Do loop recording           |
| `liveview`   | Start liveview              |
| `contents`   | Transfer contents           |
| `shelf`      | Manage camera connections   |

Each shooting command supports rich options to change almost parameters.
You can see the current/available/supported values of multiple parameters at once by `--setting` option.

For more detail, see the help of each command by `sonycam help <COMMAND>`.
# pawabot

pawabot package.

My personal Telegram bot: aria2 management, torrent sites crawling, media organization with mvodb and Plex, etc.

Functions:

- **`get_parser`** –

  Return the CLI argument parser.
- **`main`** –

  Run the main program.

## get\_parser

```
get_parser() -> ArgumentParser
```

Return the CLI argument parser.

Returns:

- `ArgumentParser` –

  An argparse parser.

## main

```
main(cmd_args: list[str] | None = None) -> int
```

Run the main program.

This function is executed when you type `pawabot` or `python -m pawabot`.

Parameters:

- ### **`cmd_args`**

  (`list[str] | None`, default: `None` ) –

  Arguments passed from the command line.

Returns:

- `int` –

  An exit code.

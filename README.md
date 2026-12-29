# reelweave-pokemon

[日本語](README.ja.md)

The part for Pokémon. It gives the shared features the knowledge that belongs to videos of Pokémon.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** our own
- **Use on its own:** to work with recordings of Pokémon battles or commentary.

## Data passed on

- **Takes:** the list of footage, and signals
- **Gives:** breaks between scenes, weights of events, readings of names, areas to keep visible, and rules for cuts

## Required (rough draft)

1. In recordings of battles, find the breaks between turns.
2. Give the HP and the moves on the screen as areas to keep visible.
3. Give the names and the readings of Pokémon, moves, and items.

## Not in scope

- Processing that other subjects can use too. That goes into the shared features.
- Putting recordings or images of games into the repository.

## Not decided yet

| To decide | How to decide it |
|---|---|
| Which to make: battles, explanations, or ordinary commentary | The research "Audience of Pokémon videos" |
| The recordings to use | The owner of the repository decides |

## Rules to keep

- Depend only on `reelweave-core`. Do not load other features or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The rights to the name Pokémon, and to its games, music, and images, belong to their respective owners. Recordings, music, and images of games are not put into this repository.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.

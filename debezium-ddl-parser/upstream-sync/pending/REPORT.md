## MySQL grammar sync with upstream

| | |
|---|---|
| Upstream | [`https://github.com/antlr/grammars-v4.git`](https://github.com/antlr/grammars-v4) (`master`, `sql/mysql/Oracle`) |
| Previous upstream commit | [`d5c5a88e8a4da2ae256798d20a418712b8ed95d2`](https://github.com/antlr/grammars-v4/commit/d5c5a88e8a4da2ae256798d20a418712b8ed95d2) |
| New upstream commit | [`fae369a80a21c5b8aad4736d676e10192b1a8e50`](https://github.com/antlr/grammars-v4/commit/fae369a80a21c5b8aad4736d676e10192b1a8e50) |
| Compare | https://github.com/antlr/grammars-v4/compare/d5c5a88e8a4da2ae256798d20a418712b8ed95d2...fae369a80a21c5b8aad4736d676e10192b1a8e50 |
| Three-way merge | completed, no conflicts |

### Grammar files

- `debezium-ddl-parser/src/main/antlr4/io/debezium/ddl/parser/mysql/generated/MySqlLexer.g4`: merged cleanly
- `debezium-ddl-parser/src/main/antlr4/io/debezium/ddl/parser/mysql/generated/MySqlParser.g4`: merged cleanly

### Upstream commits since the previous baseline

- [`fae369a8`](https://github.com/antlr/grammars-v4/commit/fae369a80a21c5b8aad4736d676e10192b1a8e50) [mysql/Oracle] Parse double-quoted strings in expressions when ANSI_QUOTES is off (#5215) (Artem Avetian, 2026-12-02)
- [`abd483b3`](https://github.com/antlr/grammars-v4/commit/abd483b361051ae05478651ad55c4262921768aa) [mysql/Oracle] Allow AUTO and ENGINE_ATTRIBUTE as identifiers; Go: initialise the lexer's server version (#5214) (Artem Avetian, 2026-12-02)
- [`0f7b066d`](https://github.com/antlr/grammars-v4/commit/0f7b066d213bdff88f87c7dc561955ed19b62b5e) [mysql/Oracle] Accept upper-case X'..' and B'..' literals and an empty B''; reject malformed quoted hex and bit literals (#5213) (Artem Avetian, 2026-12-02)
- [`d32d12da`](https://github.com/antlr/grammars-v4/commit/d32d12da7c52ac4a32332d8b26a4d41649d67cc6) [mysql/Oracle] Accept non-string literals after DEFAULT in ON EMPTY / ON ERROR, and no sign before a hex literal in a column DEFAULT (#5212) (Artem Avetian, 2026-12-02)
- [`9365ada9`](https://github.com/antlr/grammars-v4/commit/9365ada92681d9c304078bb68b49c5594ef189b8) [mysql/Oracle] Make RETURN_SYMBOL match RETURN only, not RETUR (#5240) (Artem Avetian, 2026-12-02)
- [`fe3253b0`](https://github.com/antlr/grammars-v4/commit/fe3253b0e2cbafc77f5d36fbdc6356899d2fb8e4) [mysql/Oracle] Allow ONLINE, OFFLINE, JSON_ARRAYAGG and JSON_OBJECTAGG as identifiers (#5241) (Artem Avetian, 2026-12-02)

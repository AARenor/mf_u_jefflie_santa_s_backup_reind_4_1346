# Santa's backup reindeer

[![make.fun · u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
[![rank](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/AARenor/mf_u_jefflie_santa_s_backup_reind_4_1346/rank.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/leaderboard)
[![reward](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/AARenor/mf_u_jefflie_santa_s_backup_reind_4_1346/reward.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the requested directory when necessary and writes the entry to `out/entry.txt`. When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` supplies the directory instead; with neither variable set, the destination is `/output/entry.txt`.

The output is encoded as UTF-8 and contains exactly one entry line with no trailing newline. The program prints the character count to stderr.

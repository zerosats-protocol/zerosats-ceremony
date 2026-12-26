# Zerosats mainnet trusted setup

This repository holds the public record of the ceremony that makes the proving and verification keys for Zerosats
mainnet: the rules, every round's files, the record (`transcript.json`) and the final keys.

- [Rules](RULES.md)
- [Participant guide](PARTICIPANT-GUIDE.md)

**Status:** the rules are published; the first round has not started.

## Source code

Every participant and every reader uses the same source:

- Repository: https://github.com/zerosats-protocol/zerosats-validator
- Tag: `ceremony-mainnet-1`
- Commit: `6a47c4090115783ffa38e57e4eba3888a20075f2`

The same commit is named in the post on the project's X account that announces these rules. Check both.

## Participants

| Round | Public nickname | Relationship to the project | Deadline (UTC) | Result | Computer used | Statement |
|---|---|---|---|---|---|---|
| 0001 | project | project | | | | |

"Result" says whether the round was accepted or skipped. "Computer used" is what the participant told us: a virtual
machine, a dedicated computer or an everyday one. The coordinator keeps this table by hand. The relationship, the
deadline, a skipped round and the computer used are not in `transcript.json`, and the record hashes do not cover them.

## Record hashes

Each hash covers everything before it.

| Step | Record hash | Published (UTC) |
|---|---|---|

---

# Zerosats 主网可信设置

这个仓库是仪式的公开记录。仪式为 Zerosats 主网生成证明密钥和验证密钥。这里有规则、每一轮的文件、记录（`transcript.json`）和最终密钥。

- [规则](RULES.md#规则中文)
- [参与者指南](PARTICIPANT-GUIDE.md#参与者指南中文)

**状态：** 规则已公布，第一轮还没有开始。

参与者表（Participants）由协调人手工维护，写明每一轮的昵称、关系、截止时间、结果（被接受还是被跳过）、参与者自己说的电脑类型和声明。其中关系、截止时间、被跳过的情况和电脑类型不在 `transcript.json` 里，记录哈希也不包含它们。

所有参与者和读者都用同一份源码，仓库、标签和提交哈希见上面的 Source code 一节。项目 X 账号上公布规则的那条帖子也写了同一个提交哈希，请两处都核对。

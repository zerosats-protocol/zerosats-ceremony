# Zerosats mainnet trusted setup

This repository holds the public record of the ceremony that makes the proving and verification keys for Zerosats
mainnet: the rules, every round's files, the record (`transcript.json`) and the final keys.

- [Rules](RULES.md)
- [Participant guide](PARTICIPANT-GUIDE.md)

**Status:** the rules and the participants are published; the first round has not started.

## Source code

Every participant and every reader uses the same source:

- Repository: https://github.com/zerosats-protocol/zerosats-validator
- Tag: `ceremony-mainnet-1`
- Commit: `6a47c4090115783ffa38e57e4eba3888a20075f2`

The same commit is named in the post on the project's X account that announces these rules. Check both.

## Participants

| Round | Public nickname | Relationship to the project | Deadline (UTC) | Result | Computer used | Statement |
|---|---|---|---|---|---|---|
| 0001 | project | project | 2026-12-31 18:00 | | | |
| 0002 | tide | none | 2027-01-01 12:00 | | | |
| 0003 | ember | none | 2027-01-02 00:00 | | | |
| 0004 | quartz | none | 2027-01-02 12:00 | | | |
| 0005 | north | none | 2027-01-03 00:00 | | | |

The four participants of rounds 0002–0005 were invited by the project's founder and are people the founder knows. They
do not know each other, receive nothing from the project and do no work for it. This is the project's own statement;
readers cannot check it independently. A round may start as soon as the round before it has been accepted.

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

**状态：** 规则和参与者名单已公布，第一轮还没有开始。

第 0002–0005 轮的四位由项目创始人邀请，是创始人认识的人；四位彼此不认识，没有从项目得到报酬，也没有参与项目的工作。以上是项目方的说法，读者无法独立核实。上一轮被接受后，下一轮就可以开始，不必等到截止时间。

参与者表（Participants）由协调人手工维护，写明每一轮的昵称、关系、截止时间、结果（被接受还是被跳过）、参与者自己说的电脑类型和声明。其中关系、截止时间、被跳过的情况和电脑类型不在 `transcript.json` 里，记录哈希也不包含它们。

所有参与者和读者都用同一份源码，仓库、标签和提交哈希见上面的 Source code 一节。项目 X 账号上公布规则的那条帖子也写了同一个提交哈希，请两处都核对。

# Zerosats mainnet trusted setup

This repository holds the public record of the ceremony that makes the proving and verification keys for Zerosats
mainnet: the rules, every round's files, the record (`transcript.json`) and the final keys.

- [Rules](RULES.md)
- [Participant guide](PARTICIPANT-GUIDE.md)

**Status:** round 0000 (the starting keys, no contribution yet) is published in `rounds/0000/`, with `transcript.json` and `build-manifest.json`. Round 0001 (the project's own contribution) is accepted and published in `rounds/0001/`. Round 0002 (tide) is accepted and published in `rounds/0002/`, with the participant's public statement recorded. Round 0003 (ember) is accepted and published in `rounds/0003/`, with the participant's public statement recorded. Round 0004 (quartz) is accepted and published in `rounds/0004/`, with the participant's public statement recorded. Round 0005 is next; its input is `rounds/0004/`.

## Source code

Every participant and every reader uses the same source:

- Repository: https://github.com/zerosats-protocol/zerosats-validator
- Tag: `ceremony-mainnet-1`
- Commit: `6a47c4090115783ffa38e57e4eba3888a20075f2`

The same commit is named in the post on the project's X account that announces these rules. Check both.

## Participants

| Round | Public nickname | Relationship to the project | Deadline (UTC) | Result | Computer used | Statement |
|---|---|---|---|---|---|---|
| 0001 | project | project | 2026-12-31 18:00 | accepted 2026-12-30 | everyday computer, online | this repository: `rounds/0001/attestation.txt` |
| 0002 | tide | none | 2027-01-01 12:00 | accepted 2027-01-01 | everyday computer (Mac mini, Apple M4), shut down and restarted afterwards | https://gist.github.com/a07464218477-bit/d5f43e8f3a6c9cf153facefbd7971e7e |
| 0003 | ember | none | 2027-01-02 00:00 | accepted 2027-01-01 | everyday computer (Mac Pro), shut down and restarted afterwards | https://github.com/kingkaid/zerosats-0003-ember/commit/a1f7533206299f610f2d878922ce0df3b7ad5886 |
| 0004 | quartz | none | 2027-01-02 12:00 | accepted 2027-01-02 | everyday computer (MacBook Air, Apple M1), shut down and restarted afterwards | https://x.com/Mandy03777/status/2139208910997512426 |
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
| Start (entry 0) | `3a15905926ad413be02f0c22621189eebc55dc2bebebd4568600c642920ef2cb` | 2026-12-30 |
| Round 0000 verified (entry 1) | `9d44d7231d9da2a95cfd20293647ce903290629392d651bb9d7748bde21419b0` | 2026-12-30 |
| Round 0001 accepted (entry 2) | `edadc09a372423e61b2c9cbb1f3b87d7e47c849c373e2eb6b993706d0614bad4` | 2026-12-30 |
| Round 0002 accepted (entry 3) | `fcac068356617b7fe954c67b8de8e2f8f752219f43c399ff8821b8545d9b9343` | 2027-01-01 |
| Round 0002 statement recorded (entry 4) | `15264ad17348df6330cd9b66a90c20d2b52a1e99a5c9b2bb95d1f664a8634de9` | 2027-01-01 |
| Round 0003 accepted (entry 5) | `868bdeb53f71b24992a495cdc09b0a4583e0b9a8fcd53031df64a8d2523a3b74` | 2027-01-01 |
| Round 0003 statement recorded (entry 6) | `9ae128c285b5c4223fe19751673c8dd3f3e0617ff0fd1bbca28249e07bdf8ad6` | 2027-01-01 |
| Round 0004 accepted (entry 7) | `faa9a558d7f3aa3c7164b663bfa4e4f542f50170164182505c42a38b99d9c76c` | 2027-01-02 |
| Round 0004 statement recorded (entry 8) | `7a8643518510b2d07a9539ac6746a7a537e28e838e57f11f03438eed53012891` | 2027-01-02 |

---

# Zerosats 主网可信设置

这个仓库是仪式的公开记录。仪式为 Zerosats 主网生成证明密钥和验证密钥。这里有规则、每一轮的文件、记录（`transcript.json`）和最终密钥。

- [规则](RULES.md#规则中文)
- [参与者指南](PARTICIPANT-GUIDE.md#参与者指南中文)

**状态：** 第 0000 轮（起始密钥，还没有任何贡献）已公布在 `rounds/0000/`，同时公布了 `transcript.json` 和 `build-manifest.json`。第 0001 轮（项目方自己的贡献）已接受，公布在 `rounds/0001/`。第 0002 轮（tide）已接受，公布在 `rounds/0002/`，参与者的公开声明已记录。第 0003 轮（ember）已接受，公布在 `rounds/0003/`，参与者的公开声明已记录。第 0004 轮（quartz）已接受，公布在 `rounds/0004/`，参与者的公开声明已记录。下一轮是第 0005 轮，输入是 `rounds/0004/`。

第 0002–0005 轮的四位由项目创始人邀请，是创始人认识的人；四位彼此不认识，没有从项目得到报酬，也没有参与项目的工作。以上是项目方的说法，读者无法独立核实。上一轮被接受后，下一轮就可以开始，不必等到截止时间。

参与者表（Participants）由协调人手工维护，写明每一轮的昵称、关系、截止时间、结果（被接受还是被跳过）、参与者自己说的电脑类型和声明。其中关系、截止时间、被跳过的情况和电脑类型不在 `transcript.json` 里，记录哈希也不包含它们。

所有参与者和读者都用同一份源码，仓库、标签和提交哈希见上面的 Source code 一节。项目 X 账号上公布规则的那条帖子也写了同一个提交哈希，请两处都核对。

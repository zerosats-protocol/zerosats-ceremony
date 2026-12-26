# Zerosats trusted setup: ceremony rules

[中文](#规则中文)

If the two versions differ, the English text applies.

These rules cover the ceremony that makes the proving and verification keys for Zerosats mainnet. It covers two
circuits, `claim-owner` and `transfer2x2-referral`. The coordinator is the Zerosats project.

1. **Invitation only.** Before the first round we publish each participant's public nickname, the order, each deadline,
   and each participant's relationship to the project: *project*, *paid or cooperating*, or *none*. Real names are not
   required. The order, the deadlines and the relationships are in the participants table of this repository's README;
   `transcript.json` and its hashes do not cover them.
2. **The project goes first.** Round 1 is the project's own contribution. It does not count as an outside contribution.
3. **One round each, in order.** A contribution that has not arrived and passed verification by its deadline is skipped,
   not rescheduled. The participants table in the README says so; `transcript.json` holds accepted rounds only.
4. **At least three outside contributions.** We seal the keys only if at least three outside contributions passed
   verification and each of those participants publicly stated the hashes of their own contribution, either signed with
   an SSH key they had already published or posted from their own public account. A contribution without a statement
   stays in the keys but does not count towards the three.
5. **Sealing with a Bitcoin block.** The last step uses the hash of one Bitcoin mainnet block. We announce its height
   only after rule 4 is met, at least 432 blocks (about three days) ahead, together with the chain height at that time.
6. **The announcement closes the contributions.** After the height is announced no further round is accepted, and the
   height does not change except under rule 8.
7. **Reading the block hash.** When that block has at least 6 confirmations, its hash is read from at least two
   independent sources, which we name in the announcement. It is hashed 1,024 times with SHA-256, and the result seals
   the keys. The tools record neither the confirmations nor the sources: the coordinator states them when publishing,
   and readers check the hash of that block on the chain themselves. If the keys were sealed with a wrong hash, or a
   deep reorganisation replaces that block before the release commit fixes the keys, the ceremony is void: a sealed
   record cannot be changed, and the height cannot be replaced while three contributions still count. We then publish
   the reason and do not use the keys.
8. **If fewer than three remain.** If, after the announcement and before sealing, fewer than three outside contributions
   still count, the height is void and we do not seal. We invite more participants and announce a new height. The
   record states the reason, the chain height at that time, and whether the block already existed.
9. **Everything is public.** All round files, the record and the final keys are published in this repository, with the
   hash of the record after every step. Each hash covers everything before it. At three points the hash is also posted
   on the project's X account: after the last round, when we announce the block height, and after sealing. The final
   record must match all published hashes. Anyone can check the whole ceremony from source with the public scripts. The
   full check needs the release commit, which contains the hashes of the final keys and is announced after sealing.
10. **Who is outside the project** is shown by the participants' own statements, not by our record. The tools cannot tell
    whether one person took part under two names. Readers have to judge whether the accounts are independent.
11. **What we ask participants for:** the output folder, the signature file or the link to the statement, and nothing
    else. We never ask for the random data, a wallet, a private key or money.

---

# 规则（中文）

两种文字有出入时，以英文为准。

这份规则适用于生成 Zerosats 主网证明密钥和验证密钥的仪式，包含两个电路：`claim-owner` 和 `transfer2x2-referral`。协调人是 Zerosats 项目方。

1. **邀请制。** 第一轮开始前，公布每位参与者的公开昵称、顺序、各自的截止时间，以及和项目方的关系：*项目方*、*有合作或报酬*、*无关系*。不要求实名。顺序、截止时间和关系写在本仓库 README 的参与者表里，`transcript.json` 和它的哈希不包含这些。
2. **项目方先做。** 第一轮由项目方贡献，不算外部贡献。
3. **每人一轮，依次进行。** 到截止时间还没有交回并通过验证的，跳过，不改期，在 README 的参与者表里写明；`transcript.json` 里只有被接受的轮次。
4. **外部贡献至少 3 份。** 至少 3 份外部贡献通过验证，并且这几位都公开声明了自己那一份的哈希，才封印密钥。声明有两种方式：用早已公开的 SSH 密钥签名，或在自己的公开账号发布。没有声明的贡献仍留在密钥里，但不计入这 3 份。
5. **用比特币区块封印。** 最后一步使用比特币主网某一个区块的哈希。满足第 4 条之后才公布这个区块的高度，至少提前 432 个区块（约三天），同时写明当时的链高。
6. **公布高度就是贡献截止。** 高度公布后不再接受任何一轮。除第 8 条的情形外，高度不更改。
7. **读取区块哈希。** 这个区块至少有 6 个确认后，从至少两个互相独立的来源读取它的哈希，来源在公布高度时写明。对它做 1,024 次 SHA-256，用结果封印密钥。工具不记录确认数和来源：由协调人在公布时说明，读者自己在链上核对这个区块的哈希。如果封印时用错了哈希，或者在发布提交固定密钥之前，深度重组换掉了这个区块，这场仪式作废：已封印的记录不能更改，仍有 3 份贡献计入时高度也不能更换。这时我们公布原因，不使用这些密钥。
8. **如果不足 3 份。** 公布高度之后、封印之前，仍计入的外部贡献少于 3 份时，这个高度作废，不封印；补邀参与者后公布新的高度。记录写明原因、当时的链高，以及那个区块当时是否已经出现。
9. **全部公开。** 每一轮的文件、记录和最终密钥都公布在这个仓库，每一步之后都附上记录的哈希，每个哈希都包含它前面的全部内容。有三个时刻还要把哈希发到项目的 X 账号：最后一轮之后、公布区块高度时、封印之后。最终记录必须和所有公布过的哈希对得上。任何人都可以用公开的脚本从源码复查整场仪式。完整复查需要发布提交，里面写着最终密钥的哈希，封印之后公布。
10. **谁是外部的人**，由参与者自己的声明说明，不由我们的记录证明。同一个人用两个名字参加，工具发现不了，要由读者判断这些账号是否互相独立。
11. **我们只向参与者要这些：** 输出文件夹，以及签名文件或声明链接。我们不会索要随机数、钱包、私钥或钱。

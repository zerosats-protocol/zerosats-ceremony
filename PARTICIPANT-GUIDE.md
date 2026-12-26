# Zerosats trusted setup: participant guide

[中文](#参与者指南中文)

If the two versions differ, the English text applies. The full rules are in [RULES.md](RULES.md). Times are from an Apple M4 computer; on a computer several times slower it still takes minutes.


## What you do, in one sentence

You run one command on your own computer that mixes a random number only your computer knows into two key files, you send the output folder back to the coordinator, and you make sure that random number is gone for good.

## Why you are needed

Zerosats private transactions use zero-knowledge proofs. These proofs need a set of public parameters that is generated once. During generation every participant mixes in a random number of their own. **If just one participant's random number was really destroyed, nobody can use these parameters to forge proofs.** This assumes that the circuits are correct and that the public phase-1 file this ceremony starts from is sound (it rests on the same kind of assumption). The project's risk disclosure, "Zerosats mainnet: read this before you mint", states these limits. If one party got hold of every participant's random number, that party could create coins out of nothing.

So your job is not to compute something correctly. It is to make sure your random number disappears after use and that nobody, the coordinator included, ever gets it.

This ceremony is by invitation and has few participants. That makes your part matter more.

You contribute once to each of two key files. They come into use at different times:

- `claim-owner`: used from the first block of the mainnet mint. Registering a referral payout address needs a proof made with it.
- `transfer2x2-referral`: not used during the mint. It comes into use when the project releases a version that opens transfers and trading. If the transfer circuit has to change before then, this key is void, and the project will run a separate ceremony for it and say so publicly.

## What you need

- A computer you control, running macOS or Linux (on Windows, use WSL2). An ordinary laptop is enough: about 2 GB of free memory and 1 GB of free disk.
- Basic comfort with a terminal.
- About 30 to 60 minutes. The computation itself takes under a minute; the rest is setup and checking.
- Safer, and recommended though not required: a fresh virtual machine, or an old computer you can wipe afterwards. Delete or wipe it when you are done. `npm ci` in Step 1 installs the packages of the whole project, many more than the contribution script needs; that is one more reason to use a machine you can throw away.

## Order and deadlines

- Before the ceremony starts, the coordinator publishes the order of all participants and each one's deadline. The first round is contributed by the project itself; `transcript.json` says so, and it does not count as an outside participant.
- You contribute only when it is your turn. Please finish Step 1 (setup) before your turn, so that only Steps 2 to 5 are left for your time window.
- **If you have not returned your files by your deadline, your round is skipped. Deadlines are not extended.** The participants table on the front page of this repository will say that you did not return in time and were skipped (`transcript.json` holds accepted rounds only), and the next participant continues from the same previous round. Being skipped does not harm the ceremony, but your contribution will not be in the final keys.
- The last step of the ceremony is sealed with the hash of a Bitcoin block whose height is announced about three days ahead. **Once the height is announced, no further contribution is accepted**, so the coordinator announces it only after the last participant has finished.
- If you see that you cannot make it, tell the coordinator as early as you can.

## Step 1: set up (this step needs the network)

1. Install git and Node.js **22.23.5** (exactly this version). The version that `apt` or another system package manager installs is normally a different one, and `npm ci` below then refuses to run. Use one of these two ways.

   **From nodejs.org.** `<platform>` is `darwin-arm64` (Mac with Apple silicon), `darwin-x64` (Mac with Intel), `linux-x64` or `linux-arm64`:

```bash
curl -O https://nodejs.org/dist/v22.23.5/node-v22.23.5-<platform>.tar.gz
curl -O https://nodejs.org/dist/v22.23.5/SHASUMS256.txt
grep node-v22.23.5-<platform>.tar.gz SHASUMS256.txt | shasum -a 256 -c
```

   The last command must print `OK` (on Linux without `shasum`, use `sha256sum -c`). If it does not, delete the file and stop. Then unpack it and use it in this terminal; repeat the `export` line, with the same folder, in every new terminal window:

```bash
tar -xzf node-v22.23.5-<platform>.tar.gz
export PATH="$PWD/node-v22.23.5-<platform>/bin:$PATH"
```

   **Or with [nvm](https://github.com/nvm-sh/nvm)**, if you already use it: `nvm install 22.23.5`, and `nvm use 22.23.5` in every new terminal window.

   Check the version:

```bash
node --version
```

It should print `v22.23.5`.

2. Get the source and switch to the ceremony commit the coordinator announced:

```bash
git clone https://github.com/zerosats-protocol/zerosats-validator zerosats-validator
```

```bash
cd zerosats-validator && git checkout <ceremony commit hash>
```

3. Check that you really have that commit:

```bash
git rev-parse HEAD
```

The output must equal the announced `<ceremony commit hash>` exactly. **Read that hash from at least two independent places**: the front page of this repository, and the post on the project's X account that announced the rules. If they differ, stop and tell the coordinator.

4. Install the dependencies:

```bash
npm ci
```

After this, contributing (Step 3) does not need the network.

## Step 2: receive the previous round and check it

The coordinator gives you a folder named after the previous round, for example `0002`. It holds four files:

| File | Size (about) |
|---|---|
| `claim-owner.zkey` | 115 KB |
| `transfer2x2-referral.zkey` | 15.1 MB |
| `manifest.json` | under 1 KB |
| `attestation.txt` | under 1 KB; left by the previous participant, you do not need it |

Put it somewhere convenient. Below it is called `<previous round folder>`. **In every command of this guide, write files and folders as absolute paths**, starting with `/` (for example `/home/me/0002`), without `~`, and keep the quotation marks: the commands run in different directories.

Check the hashes of the two key files:

```bash
shasum -a 256 "<previous round folder>/claim-owner.zkey" "<previous round folder>/transfer2x2-referral.zkey"
```

(On Linux without `shasum`, use `sha256sum`.)

Compare the two hashes, character by character, with the two `zkeys` values for this round (under `entries`, the item whose `type` is `round` and whose `round` is the previous number) in the `transcript.json` **that the coordinator published publicly**, at `transcript.json in this repository`.

Note: the `manifest.json` inside the folder lists the same two hashes, and the contribution script checks against it automatically. But that file travelled with the keys, so it only catches transfer errors, not a swapped package. **The publicly published copy is the one that counts.** If they differ, stop.

(An optional deeper check is described at the end, under "Verifying the whole chain yourself".)

## Step 3: go offline, then contribute

1. Disconnect from the network: turn off Wi-Fi and unplug the cable. In a virtual machine, disconnect the virtual network adapter.

2. In the `zerosats-validator` directory, go to `e2e1` and run the command below. Replace the alias with a name you are happy to make public; printable ASCII only, at most 64 characters.

```bash
cd e2e1
```

```bash
node ceremony/contribute.mjs --in="<previous round folder>" --out="<new round folder>" --name="<your public alias>" --extra
```

Name `<new round folder>` with the next number: if the previous round is `/home/me/0002`, yours is `/home/me/0003`.

3. The script asks you to type some random text. Mash the keyboard for a good while, then press Enter. **Do not type anything meaningful, do not use a password you use anywhere else, and do not write it down.** This text is only an extra ingredient: the script always takes 64 random bytes from the operating system, and what you type is mixed in on top.

4. Wait. In the rehearsal this step took about 3 seconds (not counting the time you spend typing); a slower computer may need tens of seconds. At the end the script prints a block starting with `ZSAT ceremony contribution`; the same text is saved as `<new round folder>/attestation.txt`.

If the script reports that an input file does not match the manifest, the files were damaged or replaced in transit. Do not continue; contact the coordinator.

## Step 4: destroy the random number (still offline)

The script never writes the random number to disk and never prints it. It exists only in that process's memory and is released when the process ends. But an operating system can write memory to disk without telling you (swap, hibernation files), and your terminal's scrollback still holds the text you typed. So do the following **in this order, before you reconnect**:

1. Close the terminal window the script ran in (this clears the typed text from its scrollback).
2. `<new round folder>` now holds three files: two new `.zkey` files (the same sizes as the inputs) and `attestation.txt`. All three are public material and contain no secret. If you used a virtual machine or a dedicated computer, copy this folder out now, with a shared folder or a USB stick. Copy nothing else.
3. Then, depending on what you used:
   - **A virtual machine:** delete the whole virtual machine, including its disk file and every snapshot.
   - **A dedicated old computer:** shut it down completely, then reinstall the system or wipe the disk.
   - **Your everyday computer:** **shut it down completely and start it again.** Do not use sleep or hibernate. In this case the security rests on nobody else having controlled your computer while the script ran.

Do not screen-record the run, do not take screenshots that show the text you typed, and do not snapshot the virtual machine while contributing.

## Step 5: reconnect and send the files back

1. Reconnect to the network. **Send the whole `<new round folder>` to the coordinator** by putting it anywhere the coordinator can download it from (cloud storage, a repository of yours, a file transfer service), and send the link to the person who invited you. A cloud storage link may show your account name to whoever opens it; if you do not want that, use a service that does not.
2. Tell the coordinator honestly which of the three setups in Step 4 you used. It goes into the participants table on the front page of this repository; it is not part of `transcript.json`.
3. **Keep your own copy of `attestation.txt`**, unchanged. You need it for "Your public statement" below.

## Your public statement: letting others confirm this contribution is yours

`attestation.txt` has two `contribution hash` lines. The coordinator publishing them is not enough: a coordinator could replace your contribution with someone else's and put your alias on it. Only you can rule that out, by saying from a public identity of your own, "these two hashes are mine".

**You do not need to use your real name.** What is needed is a public identifier that lasts and that others can recognise as the same person: a social account, a code hosting account, or a key you have published. Preferably use the name of that identifier as your alias. Your alias must differ from every other participant's: the scripts count people by alias, and two contributions under one alias count as one person.

There are two ways. Pick one; doing both is better. **Do them after Step 5, on your usual computer.** `attestation.txt` contains no secret.

**Way 1: sign with the key that belongs to your public identifier.** For example with an SSH key already published on your code hosting account (needs OpenSSH 8.1 or later):

```bash
ssh-keygen -Y sign -f "<your SSH private key file>" -n zsat-ceremony "<new round folder>/attestation.txt"
```

Copy `-n zsat-ceremony` exactly; with anything else the coordinator's script rejects the signature. Do not change a byte of `attestation.txt`: the script accepts only the exact text that the contribution script wrote. The command writes `attestation.txt.sig` beside it. Send three things to the coordinator: `attestation.txt.sig`, your public key (the content of the `.pub` file), and **a public web address where that key can be seen** (starting with https, for example the keys page of your code hosting account). The coordinator's script checks the signature and writes all three into the public record. Anyone who confirms at that address that the key is yours can verify it themselves:

```bash
ssh-keygen -Y verify -f "<file with one line: identifier public-key>" -I <identifier> -n zsat-ceremony -s "<folder>/attestation.txt.sig" < "<folder>/attestation.txt"
```

The coordinator's script checks SSH signatures only; if you have never published an SSH key, use way 2. Do not put the signing key on the machine you contribute on, and never send it to anyone. One public key can be used for one round only. **Do not sign with the private key of any wallet**; this procedure needs no wallet.

**Way 2: publish the contribution hashes from your public account.** Make a public post or commit that contains the two `contribution hash` lines of `attestation.txt` (posting the whole file is fine), and send its web address (starting with https) to the coordinator. The script never uses the network, so people have to look at the post. Use a post address that contains your account name (for example `https://<site>/<your account>/...`): the script takes "site + first part of the address" as the account, and one account can be used for one round only. On some sites the first part is not an account name; there only the first participant can use a post, and later ones should sign instead.

Either way the coordinator records the link or the signature files in the public record. If you do neither, your contribution stays in the keys and still does its work, but it **does not count towards the 3 outside contributions needed to seal**: the rules require at least 3 outside participants who each published their contribution hashes. Others also have one less check that does not depend on the coordinator, and the participants table will say "not published".

## What you must never send to the coordinator or anyone else

- The text you typed at the `--extra` prompt.
- A screen recording of the run, a screenshot showing that text, or a full copy of the terminal log.
- A virtual machine snapshot, memory dump, hibernation file or swap contents taken during the contribution.
- An image of the whole virtual machine.

The coordinator needs only the three files in `<new round folder>`, plus the signature file or the link to your post if you choose to give one. **If anyone asks you for any of the items above, for any reason, including someone who says they are the coordinator, refuse and say so publicly.** The normal procedure never needs them.

Also, this procedure never needs any wallet, private key, seed phrase or password of yours, and never needs you to install software that is not in this guide. Anyone asking for those is running a scam.

## How to confirm your contribution was included

**After your round is accepted** (the coordinator publishes a new `transcript.json` once verification passes):

1. Open the published `transcript.json` and, under `entries`, find the item whose `type` is `round` and whose `round` is your number. Its `participant` should be your alias.
2. The two hashes under that round's `zkeys` should equal the two `output zkey sha256` lines in your `attestation.txt`.

**After the whole ceremony is sealed** (everyone has contributed, and the coordinator has applied the final step using the hash of a Bitcoin block whose height was announced in advance):

3. In the final `transcript.json` the last item has the `type` `seal`. Under its `final`, each circuit has a `contributions` list. The two `contribution hash` lines in your `attestation.txt` should each appear in the list of the matching circuit, under your alias, at the position of your round.
4. To verify everything from scratch yourself, see the next section.

If your contribution is missing or a hash does not match, say so publicly. The coordinator cannot quietly drop or replace someone's contribution without it showing, as long as someone looks.

## Verifying the whole chain yourself (optional)

You also need the public phase-1 file `powersOfTau28_hez_final_17.ptau` (151,078,040 bytes, about 151 MB). It is the output of the public Hermez / PSE ceremony, not something Zerosats generated. Download it from `https://circom.info/powersOfTau28_hez_final_17.ptau` (the address listed in the snarkjs README). Check that its SHA-256 equals the value the coordinator announced:

```
6b662a324867139fb1a20a324d90b6ff61856dfb23f59326909f14b0e2483ae0
```

After the ceremony, once the keys are fixed in a release, the coordinator announces the hash of a **release commit**. Switch the source to it and install the dependencies again:

```bash
git fetch && git checkout <release commit hash> && npm ci
```

**Run the check on the release commit, not on the ceremony commit you contributed from.** The circuit source is the same in both, but only the release commit contains the hashes of the final keys; on the ceremony commit the last check always fails.

Then download the whole published ceremony directory and run, inside `e2e1`:

```bash
node ceremony/verify-all.mjs --ceremony="<ceremony directory>" --ptau="<ptau file>" --published="<file with the published record hashes, oldest first, one per line>" --participant-hash=<either of your contribution hashes>
```

It recompiles both circuits from source, checks the circuit file hashes, verifies both key chains from the start, checks that the keys were sealed with the block hash written in the record, and checks the verification key hashes fixed in the code. In the rehearsal it took about 40 seconds. **It is not connected to the Bitcoin network and cannot tell whether that hash really is the hash of the block at that height:** look the height up yourself on any block explorer or your own node. The full steps for anyone will be published in this repository after sealing.

## Questions

**Can I break the ceremony by making a mistake?** No. The coordinator verifies every round. A bad contribution is rejected and you simply do it again.

**Can I contribute twice?** One round per person. If your first attempt fails, the coordinator will ask you to redo it from the same previous round, still before your deadline.

**Can the coordinator see my random number?** No. The files you return contain only values computed from it, and recovering the random number from them is computationally infeasible.

**Do I have to keep my participation secret?** No. Your alias, your contribution hashes, your relationship to the project, the kind of computer you used, and your statement link or public key are public. Whether you use your real identity is up to you.

---

# 参与者指南（中文）

两种文字有出入时，以英文为准。完整规则在 [RULES.md](RULES.md)。文中的耗时来自一台 Apple M4 电脑，你的电脑慢几倍也只要几分钟。


## 你要做的事，一句话

在自己的电脑上运行一条命令，给两个密钥文件各加入一份只有你的电脑知道的随机数，把输出文件夹交回协调人，然后让那份随机数彻底消失。

## 为什么需要你

零聪的隐私交易用零知识证明。这种证明需要一套一次性生成的公共参数。生成过程中每位参与者都混入一份自己的随机数。**只要有一位参与者的随机数真的销毁了，就没有人能靠这套参数伪造证明。** 前提是电路本身正确，而且这次仪式所用的公开 phase-1 文件可信（它也依赖同样的假设）。项目的风险披露《Zerosats 主网：铸造前请先读》写明了这些限制。反过来，如果所有参与者的随机数都被同一方拿到，这一方就能凭空造币。

所以你的任务不是算对什么，而是确保你那份随机数用完就没了，并且不让任何人（包括协调人）拿到它。

这次仪式是邀请制，参与者人数不多。这让你这一份更重要。

你会给两个密钥文件各贡献一次。它们启用的时间不同：

- `claim-owner`（认领电路）：主网铸造一开始就用，登记引荐收款地址时要用它的证明。
- `transfer2x2-referral`（转账电路）：铸造期间不用，要到项目方发新版本开放转账和交易之后才用。如果在那之前转账电路需要修改，这个密钥会作废，项目方会为它另办一次仪式并公开说明。

## 你需要准备

- 一台你自己控制的电脑，macOS 或 Linux（Windows 请用 WSL2）。普通笔记本就够，约 2 GB 空闲内存、1 GB 空闲磁盘。
- 会用终端。
- 大约 30 到 60 分钟，其中真正的计算不到 1 分钟，其余是装环境和核对。
- 更安全的做法（推荐，不强制）：用一台全新的虚拟机，或者一台用完可以重装的旧电脑。做完后把它删掉或重装。第一步的 `npm ci` 会安装整个项目的依赖包，比贡献脚本需要的多得多，这也是建议用一次性机器的原因。

## 顺序和截止时间

- 仪式开始前，协调人会公布所有参与者的顺序和每个人的截止时间。第一轮由项目方自己贡献，`transcript.json` 里会写明，它不算在外部参与者里。
- 你只在轮到你的时候贡献。请在轮到你之前就把第一步（装环境）做完，这样你的时间窗里只需要做第二到第五步。
- **过了截止时间没有交回，这一轮会被跳过，不改期。** 本仓库首页的参与者表里会写明你未在期限内交回、已跳过（`transcript.json` 里只有被接受的轮次），然后由下一位基于同一个上一轮继续。被跳过不会损害仪式，但你的贡献不会在最终密钥里。
- 仪式最后一步用一个比特币区块的哈希封印，这个区块的高度会提前约三天公布。**高度一公布，就不再收任何贡献**，所以协调人会等最后一位参与者做完再公布。
- 如果你发现自己赶不上，请尽早告诉协调人。

## 第一步：装环境（这一步需要联网）

1. 安装 git 和 Node.js **22.23.5**（必须是这个版本）。用 `apt` 等系统包管理器装到的通常是别的版本，下面的 `npm ci` 会拒绝运行。请用下面两种办法之一。

   **从 nodejs.org 下载。** `<平台>` 是 `darwin-arm64`（Apple 芯片的 Mac）、`darwin-x64`（Intel 芯片的 Mac）、`linux-x64` 或 `linux-arm64`：

```bash
curl -O https://nodejs.org/dist/v22.23.5/node-v22.23.5-<平台>.tar.gz
curl -O https://nodejs.org/dist/v22.23.5/SHASUMS256.txt
grep node-v22.23.5-<平台>.tar.gz SHASUMS256.txt | shasum -a 256 -c
```

   最后一条必须显示 `OK`（Linux 上没有 `shasum` 就用 `sha256sum -c`）。不是的话，删掉文件，停下来。然后解压，并在这个终端里启用；以后每开一个新的终端窗口，都要用同一个文件夹再运行一次 `export` 那行：

```bash
tar -xzf node-v22.23.5-<平台>.tar.gz
export PATH="$PWD/node-v22.23.5-<平台>/bin:$PATH"
```

   **或者用 [nvm](https://github.com/nvm-sh/nvm)**（如果你本来就在用）：`nvm install 22.23.5`，以后每开一个新的终端窗口先运行 `nvm use 22.23.5`。

   确认版本：

```bash
node --version
```

应显示 `v22.23.5`。

2. 取得源码，并切到协调人公布的仪式提交：

```bash
git clone https://github.com/zerosats-protocol/zerosats-validator zerosats-validator
```

```bash
cd zerosats-validator && git checkout <仪式提交哈希>
```

3. 核对你拿到的确实是那个提交：

```bash
git rev-parse HEAD
```

输出必须和协调人公布的 `<仪式提交哈希>` 完全一致。**请从至少两个互相独立的地方看这个哈希**：本仓库的首页，和项目 X 账号上公布规则的那条帖子。如果不一致，停下来，告诉协调人。

4. 安装依赖：

```bash
npm ci
```

装完之后，贡献（第三步）不再需要网络。

## 第二步：拿到上一轮的文件并核对

协调人会给你一个文件夹，名字是上一轮的编号，例如 `0002`。里面有四个文件：

| 文件 | 大小（约） |
|---|---|
| `claim-owner.zkey` | 115 KB |
| `transfer2x2-referral.zkey` | 15.1 MB |
| `manifest.json` | 不到 1 KB |
| `attestation.txt` | 不到 1 KB，是上一位参与者留下的，你不用动它 |

把它放到你方便的位置，下面用 `<上一轮文件夹>` 指代。**本指南所有命令里的文件和文件夹都请写绝对路径**，以 `/` 开头（例如 `/home/me/0002`），不要用 `~`，并保留引号：这些命令不在同一个目录里运行。

核对这两个密钥文件的哈希：

```bash
shasum -a 256 "<上一轮文件夹>/claim-owner.zkey" "<上一轮文件夹>/transfer2x2-referral.zkey"
```

（Linux 上没有 `shasum` 就用 `sha256sum`。）

把输出的两个哈希和**协调人公开公布的** `transcript.json` 里这一轮的 `zkeys` 两项逐字符对比（在 `entries` 里找 `type` 是 `round`、`round` 是上一轮编号的那一项）。公布位置：`本仓库的 transcript.json`。

注意：文件夹里自带的 `manifest.json` 也写着这两个哈希，贡献脚本会自动拿它核对。但那份文件是和密钥一起发给你的，所以只能防传输出错，防不了有人整包替换。**以公开公布的那份为准。** 不一致就停下来。

（可选的深入核对见文末"想自己验证整条链"。）

## 第三步：断网，然后贡献

1. 断开网络：关掉 Wi-Fi，拔掉网线。虚拟机就把虚拟网卡断开。

2. 在 `zerosats-validator` 目录里进入 `e2e1`，运行（把昵称换成你愿意公开的名字，只能用英文字母、数字和常见符号，最多 64 个字符）：

```bash
cd e2e1
```

```bash
node ceremony/contribute.mjs --in="<上一轮文件夹>" --out="<新一轮文件夹>" --name="<你的公开昵称>" --extra
```

`<新一轮文件夹>` 的名字用下一个编号，例如上一轮是 `/home/me/0002`，你的就是 `/home/me/0003`。

3. 脚本会提示你输入一段随机文字。随便乱敲一长串，然后回车。**不要用有意义的话，不要用你在别处用过的任何密码，敲完不要记下来。** 这段文字只是额外加料：脚本无论如何都会从操作系统取 64 字节随机数，你敲的内容是在它之上再混一层。

4. 等待。彩排里这一步用时约 3 秒（不含你敲随机文字的时间）；慢一些的电脑可能要几十秒。结束时屏幕上会打印一段 `ZSAT ceremony contribution` 开头的文字，同样的内容保存在 `<新一轮文件夹>/attestation.txt`。

如果脚本报错说输入文件和 manifest 不一致，说明文件在传输中损坏或被换过。不要继续，联系协调人。

## 第四步：销毁随机数（仍然断网）

脚本从不把随机数写进磁盘，也不打印它，它只存在于那个进程的内存里，进程结束就释放了。但操作系统可能在你不知道的情况下把内存写到磁盘上（交换分区、休眠文件），终端的回滚缓冲区里也留着你手敲的那段文字。所以请**按下面的顺序做完，再联网**：

1. 关闭运行过脚本的终端窗口（这会清掉回滚缓冲区里你敲的那段文字）。
2. `<新一轮文件夹>` 里现在有三个文件：两个新的 `.zkey`（大小和输入的一样）和 `attestation.txt`。这三个文件都是可以公开的，不含秘密。如果你用的是虚拟机或专门的电脑，现在用共享文件夹或 U 盘把这个文件夹拷出来，别的都不要拷。
3. 然后按你用的电脑：
   - **虚拟机：** 删除整个虚拟机，包括它的磁盘文件和所有快照。
   - **专门的旧电脑：** 完全关机，然后重装系统或擦除磁盘。
   - **日常电脑：** **完全关机再开机**，不要用睡眠或休眠。这种情况下安全性依赖于你的电脑在运行脚本的那段时间里没有被别人控制。

不要对运行过程录屏，不要截带有你手敲内容的图，不要在贡献期间做虚拟机快照。

## 第五步：联网，交回文件

1. 恢复网络。**把整个 `<新一轮文件夹>` 交给协调人**，放到任何一个协调人能下载的地方（网盘、你自己的仓库、文件传输服务都可以），把下载地址发给邀请你的人。网盘链接可能会向打开它的人显示你的账号名；不想这样，就换一个不显示账号名的服务。
2. 如实告诉协调人你用的是第四步三种电脑里的哪一种。它会写进本仓库首页的参与者表，不在 `transcript.json` 里。
3. **自己留一份 `attestation.txt`**，不要改动。下面的"公开声明"要用它。

## 公开声明：让别人能确认这一份是你的

`attestation.txt` 里有两行 `contribution hash`。只有协调人公布它们是不够的：协调人可以把你的贡献换成别人的，再写上你的昵称。能防住这一点的只有你自己从一个公开身份说一句"这两个哈希是我的"。

**不需要实名。** 需要的只是一个长期存在、别人认得出是同一个人的公开标识：一个社交账号、一个代码托管账号、一个你公开过的密钥都可以。昵称最好就用这个标识的名字。昵称必须和其他参与者的不同：脚本按昵称数人，同名的两份只算一位。

两种做法，任选一种，两种都做更好。**都在做完第五步之后，用你平常的电脑做。** `attestation.txt` 不含秘密。

**做法一：用你公开标识对应的密钥签名。** 以代码托管账号上已公开的 SSH 密钥为例（需要 OpenSSH 8.1 以上）：

```bash
ssh-keygen -Y sign -f "<你的 SSH 私钥文件>" -n zsat-ceremony "<新一轮文件夹>/attestation.txt"
```

`-n zsat-ceremony` 必须照抄，换成别的，协调人的脚本验不过。`attestation.txt` 一个字节都不要改：脚本只接受贡献脚本写出的原文。命令会在它旁边生成 `attestation.txt.sig`。把三样东西发给协调人：`attestation.txt.sig`、你的公钥（`.pub` 文件的内容）、**能看到这把公钥的公开网址**（https 开头，例如你代码托管账号的公钥页）。协调人的脚本会验签，并把它们写进公开记录。别人到那个网址确认公钥是你的，就能自己验证：

```bash
ssh-keygen -Y verify -f "<内容为一行“标识 公钥”的文件>" -I <标识> -n zsat-ceremony -s "<文件夹>/attestation.txt.sig" < "<文件夹>/attestation.txt"
```

协调人的脚本只验 SSH 签名；没有公开过 SSH 密钥的，用做法二。签名用的私钥不要放进贡献用的虚拟机，更不要发给任何人。同一把公钥只能用于一轮。**不要用任何钱包的私钥签名**；这个流程不需要钱包。

**做法二：在你的公开账号上发布贡献哈希。** 发一条公开的帖子或提交，内容包含 `attestation.txt` 里的两行 `contribution hash`（整份贴出来也可以），把帖子的网址（https 开头）发给协调人。脚本不联网，帖子要靠人去看。请用带你账号名的帖子地址（例如 `https://<网站>/<你的账号>/…`）：脚本按"网站 + 地址里的第一段"认账号，同一个账号只能用于一轮。有些网站的地址第一段不是账号名，那里只有第一位参与者能用，后来的人请改用签名。

两种做法协调人都会把链接或签名文件记进公开记录。你什么都不做，贡献照样留在密钥里、照样起作用，但**不计入封印所需的 3 份外部贡献**：规则要求至少 3 位外部参与者各自公开声明了贡献哈希。别人也少了一个独立于协调人的核对依据；参与者表里会如实写"未公开"。

## 绝对不能发给协调人或任何人的东西

- 你在 `--extra` 提示后敲的那段文字。
- 运行过程的录屏、带有那段文字的截图、终端日志的完整拷贝。
- 贡献期间的虚拟机快照、内存转储、休眠文件、交换分区内容。
- 整台虚拟机的镜像。

协调人只需要 `<新一轮文件夹>` 里的三个文件，以及你自愿提供的签名文件或帖子链接。**如果有人以任何理由向你要上面这些东西，包括自称协调人的人，拒绝，并把这件事公开说出来。** 正常的流程永远不需要它们。

另外，这个流程不需要你的任何钱包、私钥、助记词或密码，也不需要你安装指南之外的任何软件。有人要这些就是骗局。

## 怎么确认你的贡献被收录

**你这一轮被接受之后**（协调人验证通过会公布新的 `transcript.json`）：

1. 打开公布的 `transcript.json`，在 `entries` 里找到 `type` 是 `round`、`round` 是你那一轮编号的一项，`participant` 应该是你的昵称。
2. 该轮的 `zkeys` 里两个哈希，应该等于你的 `attestation.txt` 里两行 `output zkey sha256`。

**整个仪式封印之后**（所有人贡献完，协调人用一个事先公布高度的比特币区块哈希做最后一步）：

3. 在最终的 `transcript.json` 里，最后一项的 `type` 是 `seal`。在它的 `final` 里，每个电路都有一个 `contributions` 列表。你的 `attestation.txt` 里两行 `contribution hash`，应该分别出现在对应电路的列表里，名字是你的昵称，位置是你那一轮的序号。
4. 想从头自己验证的话，见下一节。

如果你的贡献没有出现，或者哈希对不上，请公开说出来。协调人不能悄悄丢掉或替换某个人的贡献而不被发现，前提是有人去看。

## 想自己验证整条链（可选）

需要另外下载公开的 phase-1 文件 `powersOfTau28_hez_final_17.ptau`（151,078,040 字节，约 151 MB）。它是 Hermez / PSE 公开仪式的产物，不是零聪生成的；下载来源：`https://circom.info/powersOfTau28_hez_final_17.ptau`（snarkjs 项目自述文件列出的地址）。核对它的 SHA-256 等于协调人公布的值：

```
6b662a324867139fb1a20a324d90b6ff61856dfb23f59326909f14b0e2483ae0
```

仪式结束、密钥固定进发布版之后，协调人会公布一个**发布提交**的哈希。先把源码切到那个提交并重新装依赖：

```bash
git fetch && git checkout <发布提交哈希> && npm ci
```

**必须在发布提交上运行，不是你贡献时用的仪式提交。** 两者的电路源码相同，但只有发布提交里写着最终密钥的哈希；在仪式提交上运行，最后一步一定报错。

然后下载公布的整个仪式目录，在 `e2e1` 下运行：

```bash
node ceremony/verify-all.mjs --ceremony="<仪式目录>" --ptau="<ptau 文件>" --published="<写有已公布记录哈希的文件，按时间先后，每行一个>" --participant-hash=<你的任意一个 contribution hash>
```

它会从源码重新编译两个电路、核对电路文件哈希、从头验证两条密钥链、核对密钥确实是用记录里写的那个区块哈希封印的，并核对代码里固定的验证密钥哈希。彩排里用时约 40 秒。**它不连比特币网络，判断不了那个哈希是不是真的属于那个高度的区块：** 请自己到任意区块浏览器或自己的节点上按高度核对。面向所有人的完整复查步骤会在封印后公布在本仓库。

## 常见问题

**我会不会因为操作失误弄坏仪式？** 不会。协调人会验证每一轮；有问题的贡献会被拒收，你重做一次即可。

**能不能做两次？** 每人一轮。如果第一次失败了，协调人会让你基于同一个上一轮重做，但仍要在你的截止时间之前交回。

**协调人能看到我的随机数吗？** 不能。交回的文件里只有用随机数算出来的结果，从结果反推随机数在计算上不可行。

**我需要保密我参加过吗？** 不需要。昵称、贡献哈希、你和项目方的关系、你用的电脑类型，以及你的声明链接或公钥都会公开。是否用真实身份由你决定。

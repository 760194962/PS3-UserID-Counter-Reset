# PS3 User ID Counter Reset (`lastCreatedUserId`)

Every local user on a PS3 gets a folder `/dev_hdd0/home/XXXXXXXX`. The number comes from a counter in the system registry (`/dev_flash2/etc/xRegistry.sys`, key `/setting/user/lastCreatedUserId`) that only ever goes up. On NAND consoles (CECHA/B/C/E) the registry lives in the internal flash, so formatting the HDD or doing *Restore PS3 System* does not reset the counter.

This repo documents how the counter actually works and how to reset it. It also includes a small tool that patches the counter and fixes the checksum.

**Tested on:** two NAND consoles with CECHA00 motherboards, both over webMAN MOD FTP. Most of the experiments were done on the first one, on Evilnat 4.93 with Cobra 8.5 (October 2026). The second one was on CFW 4.93, the latest version at the time (December 2026). There I repeated procedure A and then procedure B.

> ⚠️ **You are editing the system registry on your console's internal flash.** The PS3 cannot boot without a valid registry. Back up `/dev_flash2/etc` first, keep the backup, and only continue if you can recover from a mistake. This was tested on only two consoles. Use at your own risk.

## Key findings

1. **The 2-byte field before each value is a CRC-16 (poly `0x1021`).** psdevwiki lists it as `unk_value_2` ("entry ID or 16-bit checksum?").
   - The byte after each value is **not** a fixed `00` terminator. It is part of the checksummed data.
   - The exact covered range and init value are still unknown. But the CRC is affine, so after changing a value the new checksum can be computed exactly without knowing them:
     `new_u2 = old_u2 XOR crc16_raw((old_bytes ⊕ new_bytes) + (old_tail ⊕ new_tail))`
   - The model matched all 7 entries the OS rewrote in the dumps I compared. Two of those were the OS's own counter writes, and they were predicted **before** they happened.
2. **No other checksum covers the whole file.** When a user is created, only the new entries get appended and the counter entry gets rewritten in place.
3. **Writing via FTP works.** You can upload directly to `/dev_flash2/etc/xRegistry.sys` and `/dev_flash2/etc/backup/xRegistry.sys`. The two copies are usually byte-identical, but not always ([findings §3](docs/findings.md#3-no-file-level-integrity-check)). I always upload the same patched file to both. A patched file survives a reboot and the OS uses the patched value.
4. **Next user ID = max(counter, highest registered user ID) + 1.** Lowering the counter does nothing while a higher-numbered user still exists.
5. **`/dev_flash2/etc/savedLastCreatedUserId`** (4 bytes, big-endian) carries the counter across *Restore PS3 System*. It is not updated when a user is created.
6. **Attaching an HDD that already has `home/XXXXXXXX` folders re-imports those users on boot** and raises the counter to the highest imported ID. A blank HDD does not touch the counter, and the old users stay listed until you do the Restore.

Details, raw observations and the evidence for each point: [docs/findings.md](docs/findings.md).

## Requirements

- A PS3 on CFW that exposes `/dev_flash2` over FTP with write access. Here that was webMAN MOD on Evilnat 4.93.
- Python 3.8+ on a PC. The tool uses the standard library only.
- A copy of your CFW PUP and webMAN MOD pkg on a USB stick, if you plan to do a Restore (procedure A).
- [Apollo Save Tool](https://github.com/bucanero/apollo-ps3) (pkg on the same USB stick), if you want to keep your game saves. See [Saves after a reset](#saves-after-a-reset).

## Procedure A: back to `00000001` (needs Restore PS3 System)

The last remaining user can't be deleted, so the only way back to `00000001` is a Restore. **The Restore formats the HDD.**

0. Export every save you want to keep to USB first (e.g. with Apollo). The HDD is encrypted per console and can't be read on a PC, and putting the old HDD back later re-imports its users (finding 6). With a spare HDD you can do the Restore on that one and keep the original untouched as a fallback.
1. Download the whole `/dev_flash2/etc` folder and keep it as a backup.
2. Patch the counter to 0:
   ```
   python xreg_usercounter.py info xRegistry.sys
   python xreg_usercounter.py set  xRegistry.sys 0 -o patched/xRegistry.sys
   python xreg_usercounter.py saved 0 -o patched/savedLastCreatedUserId
   ```
3. Upload `patched/xRegistry.sys` to **both** `/dev_flash2/etc/xRegistry.sys` and `/dev_flash2/etc/backup/xRegistry.sys`. Upload `savedLastCreatedUserId` to `/dev_flash2/etc/`.
4. Reboot right away. Don't change any settings or create users first.
5. Download the files again and check with `info` that the counter is still 0. The MD5 may differ from what `set` printed, because the OS can rewrite unrelated entries such as `autoPowerOff` during the reboot.
6. Boot the Recovery Menu: from standby, hold power until the second beep and then the quick double beep. Choose **5. Restore PS3 System** (PS3™の初期化). Don't choose *Restore Default Settings*; it doesn't remove users.
7. Finish the initial setup. The first user is `00000001`.
8. Reinstall webMAN MOD (or your FTP plugin) from USB. It lived on the HDD that was just formatted.
9. Reinstall Apollo and bring your saves back with a resign. See below.

**If you want to go back to the original HDD afterwards**, don't create a second user yet. Swap the drive, delete the re-imported users in the XMB, then follow procedure B from step 2. This worked on both consoles.

## Procedure B: continue from N+1 without a Restore

Use this when you're keeping a low-numbered user (e.g. `00000001`) and want the next one to be `00000002`.

1. **Delete the higher-numbered users in the XMB.** Don't rely on deleting their `home/` folders over FTP; I haven't tested that on its own. See [findings §7](docs/findings.md#7-deleting-users).
2. Download `xRegistry.sys` and run `info`. Only the users you want to keep should be listed.
3. Check that `/dev_hdd0/home` only has the folders of the users you keep, because leftover folders may be re-imported on the next boot.
4. `set` the counter to the highest remaining ID, e.g. `1`. Upload the result to both locations and reboot.
5. Create a user. With `00000001` left and the counter set to 1, it becomes `00000002`.

## Saves after a reset

A save is tied to the local user number, so after a reset your old saves may not be accepted until they are resigned.

- A PS3 save's `PARAM.SFO` has a binary `PARAMS` field. It holds the local user ID twice (`user_id_1`, `user_id_2`), the console's PSID and the PSN account ID; the top-level `ACCOUNT_ID` field holds the account ID again. This layout is from Apollo's source, quoted in its [development thread](https://www.psx-place.com/threads/apollo-save-tool-development-thread.27964/page-2).
- The user ID there is the `home/XXXXXXXX` number. A save made by user `00000004` still says 4 after you move it to the new user `00000001`.
- In my case, saves copied back to the new user after the Restore were not accepted until I resigned them with **Apollo Save Tool**, which rewrites these fields to the current user's values. sandungas lists the same fields as the ones to change when moving saves between users or consoles ([PSX-Place](https://www.psx-place.com/threads/copy-saves-from-ofw-to-another-ofw-console.19309/)).
- Whether a mismatch matters depends on the game. I didn't test which games check which field.

If you copy saves over FTP into `home/XXXXXXXX/savedata/`, leave out `NP0APOLLO-OPTIONS`. It is Apollo's own settings save. According to the development thread, Apollo reads the current user's IDs from it, so an old copy could make it resign to the old user. This is a precaution; I haven't tested what happens if you do copy it.

Trophies are also tied to the user. They were not part of these tests.

## Tool

```
python xreg_usercounter.py info   FILE               # counter, users, expected next ID
python xreg_usercounter.py set    FILE VALUE -o OUT  # patched copy, u2 recalculated
python xreg_usercounter.py verify OLD NEW            # test the CRC model on two dumps
python xreg_usercounter.py saved  VALUE -o OUT       # 4-byte savedLastCreatedUserId
```

- The tool finds entries by key name, not by fixed offset. In my file the counter entry sat at `0x11ACE` in one dump and `0x11B64` in another.
- It never modifies the input file.
- It only reads up to the first end marker of each table, so leftovers from deleted users are ignored.
- `set` warns you if a higher-numbered user is still registered.

**Never publish your `xRegistry.sys`.** Besides settings, it contains your PSN sign-in fields, Wi-Fi passphrase and HDD serial.

## Open questions

- Which byte range does the CRC cover, and with what init value? Only the linear part is pinned down, but that is enough to patch values.
- What sets the tail byte? It changes on some rewrites even when the value doesn't.
- When *Restore PS3 System* rebuilds the counter, does it read `savedLastCreatedUserId` or the old registry? I set both to 0 on both consoles, so I can't tell. Also, the file was gone after each of my Restores, but both consoles had one left over from before.
- Does the "next ID" rule look at registry entries or at `home/` folders on the HDD?
- NOR consoles (registry in VFLASH on the HDD) haven't been tested.

## References

- psdevwiki: [XRegistry.sys](https://www.psdevwiki.com/ps3/XRegistry.sys) (file structure, settings list, NAND/NOR notes) and [Talk:VSH](https://www.psdevwiki.com/ps3/Talk:VSH) (`xsetting` / `xUser` interfaces)
- PSX-Place: [Clean install from CFW](https://www.psx-place.com/threads/clean-install-from-cfw.22408/). sandungas on the counter surviving Restore; return42's report of it resetting.
- Save data: [psdevwiki PS3 Savedata](https://www.psdevwiki.com/ps3/index.php?title=PS3_Savedata) and [PARAM.SFO](https://www.psdevwiki.com/ps3/PARAM.SFO); [Apollo Save Tool](https://github.com/bucanero/apollo-ps3)
- Registry parsers: [ManaGunZ `xreg.c`](https://github.com/Zarh/ManaGunZ/blob/master/MGZ/source/xreg.c), [IRISMAN `sysregistry.c`](https://github.com/Estwald/irismanager-4-x/blob/master/source/sysregistry.c)

---

### 中文简介

PS3 本地用户文件夹 `dev_hdd0/home/XXXXXXXX` 的编号来自 xRegistry.sys 里的 `lastCreatedUserId`，这个计数器只增不减。NAND 机型的 registry 在机内闪存里，格式化硬盘或"PS3 初始化"都清不掉它。

本仓库记录了以下发现：

- 值条目前的 2 字节是 CRC-16（多项式 0x1021）。利用 CRC 的线性，改值后能直接算出新的校验值。
- 用 FTP 可以直接写 `dev_flash2`，主文件和 `backup` 两份要一起改。
- 新用户编号 = max(计数器, 现有最大用户编号) + 1。
- `savedLastCreatedUserId` 负责在"PS3 初始化"时把计数器带过去。
- 接回旧硬盘时，系统会把硬盘上已有的用户重新导入 registry。换上空硬盘则不会改动计数器。
- 删除用户后的残留数据在表的结束标记之后，不影响使用。主文件和 `backup` 可能因此不完全一致。
- 以上流程在两台 CECHA00 主板的 NAND 机上都成功过。
- 存档的 PARAM.SFO（PARAMS 字段）里记录着本地用户编号，重置后存档要用 Apollo 重签名到新用户才会被识别。所以重置前要先把存档导出到 U 盘。

操作方法见上方的 Procedure A（回到 00000001，需要初始化）和 Procedure B（不初始化，从 N+1 继续）。

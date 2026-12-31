<p align="center"><img src="images/banner.png" alt="MCC：用純 C 和 Direct3D 12 重做的方塊世界"></p>

**MCC** 是用純 C 和 Direct3D 12 從頭寫的 Minecraft Java 版復刻，再加上光影、光線追蹤、VR、3D 模型玩家，還有手機跟鏡子這些原版沒有的東西。

> [!IMPORTANT]
> NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
>
> 這是非官方的粉絲作品，與 Mojang Studios、Microsoft 無關，也沒有得到他們的認可。
> MCC 不附任何原版的貼圖、聲音或程式，**你需要有正版的 Minecraft Java 版**。

## 下載

到這個頁面的 **[Releases](../../releases/latest)** 下載最新的 Setup，執行後選好位置就會裝好遊戲和啟動器 MCCL。之後的更新在 MCCL 裡按一下就好。

第一次執行時，Windows 可能會說「不明的發行者」，因為安裝檔沒有數位簽章。確定是從這裡下載的，再按「其他資訊」→「仍要執行」。

<p align="center"><img src="images/mccl_home.png" width="80%" alt="MCCL 啟動器的首頁"></p>

## 需要什麼

| | |
|---|---|
| 系統 | Windows 10 / 11（64 位元） |
| 顯示卡 | 支援 Direct3D 12 |
| 遊戲 | 正版 Minecraft Java 版，先用官方啟動器跑過一次 **26.3** |
| 光線追蹤 | NVIDIA RTX 顯示卡（沒有也能玩，用一般的光影） |
| VR | 支援 OpenXR 的頭盔，例如用 SteamVR |

## 有什麼

- **原版的內容**：生存和創造模式、合成、紅石、村民、地獄、終界、指令
- **光影**：陰影、體積雲、水面反射，RTX 顯示卡可以開光線追蹤
- **你自己的角色**：把 `.vrm` 或 `.glb` 模型放進 `player_model` 就能用
- **手機**：自拍、錄影、相簿、表情、腳架，還能看監視器
- **手鏡、畫板、監視器**：真的會反射、真的能畫、真的看得到另一邊
- **VR 模式**
- **多人遊戲**：同一個網路最多 8 人（還在測試）
- **模組**：一個模組一個 `.mcm` 檔，可以加方塊、物品、礦物和 Lua 腳本

<p align="center">
<img src="images/selfie.jpg" width="38%" alt="用遊戲裡的手機自拍">
<img src="images/donkey.jpg" width="38%" alt="用遊戲裡的手機拍的驢子">
</p>
<p align="center">
<img src="images/monument.jpg" width="48%" alt="海底神殿">
<img src="images/ship.jpg" width="48%" alt="沉船">
</p>

## 說明文件

- [操作說明](docs/操作說明.md)：手機、鏡子、畫板、VR、多人遊戲怎麼用
- [自己做模組](docs/模組說明.txt)：方塊、物品、礦物、Lua 腳本的寫法，做好在 MCCL 裡打包
- [更新紀錄](CHANGELOG.md)

<p align="center"><img src="images/mccl_pack.png" width="70%" alt="MCCL 的模組打包"></p>

## 常見問題

**Forge / Fabric 模組可以用嗎？**
不行，那些是用 Java 寫的。MCC 有自己的模組格式 `.mcm`。

**可以連原版的伺服器嗎？**
不行，只能跟其他 MCC 玩家一起玩，而且兩邊要同一個版本。

**會動到我原本的 Minecraft 嗎？**
不會，MCC 只讀取檔案，不會修改。

**怎麼移除？**
到 Windows 的「設定 → 應用程式」移除 MCC。存檔、你裝的模組、模型、照片和設定會留在原本的資料夾。

**遇到問題怎麼辦？**
開一個 [Issue](../../issues)，說明你做了什麼、發生什麼事，並附上 MCCL「設定 → 匯出紀錄」的 zip。

## 製作

- 企劃、測試、指揮：Cynothia - 辛諾西亞
- 程式：跟 Claude 一起寫的

MCC 免費，不營利。用到的開源程式庫列在 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
Minecraft 是 Mojang Synergies AB 的商標，原版的貼圖、聲音、音樂和模型都屬於 Mojang Studios / Microsoft。

---

### English

MCC is an unofficial fan recreation of Minecraft: Java Edition written from scratch in C and Direct3D 12, with ray tracing (NVIDIA RTX only), VR, custom VRM players and its own mod format. It ships no Minecraft assets: **you need your own licensed copy of Minecraft: Java Edition with version 26.3 installed**. Windows 10/11 64-bit. Get the installer from [Releases](../../releases/latest). Not affiliated with or endorsed by Mojang or Microsoft.

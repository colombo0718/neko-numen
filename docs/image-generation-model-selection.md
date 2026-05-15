# NN 圖像生成模型選用決策

> NN（NekoNumen / 貍奴洞天）六貓 × 三層身份的圖像生成、要用 ComfyUI 搭配哪個模型？
> 本文是「決策文件」、不是工具教學（工具層見 [`../../image-studio/docs/tool-selection-guide.md`](../../image-studio/docs/tool-selection-guide.md)）。

---

## 一、NN 的特殊需求清單

跟 LL 其他生圖需求比、NN 有六項硬約束：

```
1. 角色一致性    六隻貓、每隻在不同場景外觀必須相同（臉/毛色/紋路/體型）
2. 風格連貫      跨平台（XX / RR / SS / YT / 周邊）「看得出是同一隻」
3. 三層身份切換  A 萌系幼貓 / B 武俠成貓 / C 兇名老貓、同一隻要能跨層
4. 五品種多樣    豹紋 / 賓士 / 玳瑁 / 緬因 / 布偶 / 斯芬克斯（六貓六品種）
5. 商業可用      無「AI 圖」感、可印製、可放卡牌 / 海報 / 周邊
6. Home 訓得起   home GPU = RTX 2060 6GB、LoRA 訓練要塞得進
```

→ 五跟六會打架：商業級畫質想 Flux Dev、但 home 6GB 訓不動 Flux LoRA。

---

## 二、模型對比

| 模型 | 商業畫質 | 角色 LoRA 易訓 | 多品種貓擅長 | 文字渲染 | Home 6GB 訓得起 |
|------|---------|---------------|-------------|---------|----------------|
| **Flux Dev** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ❌（需 12GB+）|
| **Flux Schnell** | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ❌ |
| **SDXL base** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | 🟡（rank 低可）|
| **SDXL Animagine** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐（偏二次元）| ⭐⭐ | 🟡 |
| **SDXL Pony** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐ | 🟡 |
| **SD 1.5** | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ | ✅ |

→ NN 走寫實 × 擬人風（不是純萌系二次元、也不是純寫實照片）、
   品種辨識度要強（豹紋紋路、玳瑁色塊要清楚）、
   所以 Animagine / Pony 偏二次元的不適合主力。

---

## 三、三個方案

### 方案 A：Flux Dev + Multi-LoRA（畫質最頂）

```
模型：Flux Dev（FP8 量化版約 12GB）
訓練：雲端 GPU 租 A100 / H100（runpod / vast.ai）約 $0.5-2/hr
推論：home 6GB 跑 Flux Dev FP8 勉強（30 步約 60-90 秒/張）

優點：
  ✓ 商業畫質頂、印製無壓力
  ✓ 文字渲染強（卡牌上的字直接生）
  ✓ 跟 LL 主推 Flux 系一致

缺點：
  ✗ LoRA 訓練要雲端（不能本機迭代）
  ✗ 推論慢、批次生圖痛苦
  ✗ Flux LoRA 生態小於 SDXL
```

### 方案 B：SDXL Animagine / 萌系 checkpoint + LoRA（最務實）

```
模型：SDXL 變體（Animagine XL 3.1 / 或寫實 checkpoint 如 Juggernaut XL）
訓練：home 6GB rank 8-16 LoRA、約 2-4 小時/隻
推論：home 6GB SDXL ~15-20 秒/張、流暢

優點：
  ✓ Home 全流程跑得起、迭代快
  ✓ LoRA 生態最大、社群案例多
  ✓ 6 隻 × 訓 3 層 = 18 個 LoRA、home 訓得完

缺點：
  ✗ 商業畫質比 Flux 弱一截
  ✗ Animagine 偏二次元、品種辨識度要 prompt 補
  ✗ 文字渲染弱（卡牌字要 PS 後製）
```

### 方案 C：兩階段混合 ⭐ 推薦

```
階段 1（now → 3 個月）：SDXL on home
  ─ 角色定型期、迭代次數多
  ─ home 訓 LoRA、快速驗證六貓視覺
  ─ 產出「定裝照」+「prompt template」+「初版 LoRA」
  ─ 用途：內部設計、社群測試圖、概念驗證

階段 2（3 個月後）：Flux Dev with cloud GPU
  ─ 角色穩定後、轉商業級
  ─ 拿階段 1 的定裝照當 Flux LoRA 訓練資料
  ─ 雲端訓 Flux LoRA、home 跑推論
  ─ 用途：卡牌 / 海報 / 周邊 / 對外正式素材

→ 先 work、再 fast、最後 robust
→ 跟 LL「先用簡單版跑通、再升級」的開發哲學一致
```

---

## 四、Module LoRA 策略

不訓 18 個獨立 LoRA、而是模組化堆疊：

```
6 個角色 LoRA：花花 / 雪雪 / 空空 / 墨墨 / 橘橘 / 柔柔
  ↓ 鎖品種、毛色、紋路、體型、五官
3 個風格 LoRA：A-萌系 / B-武俠 / C-兇名
  ↓ 鎖畫風、色調、線條、氛圍

總計：6 + 3 = 9 個 LoRA
組合：6 × 3 = 18 種畫面
```

ComfyUI 節點堆疊：

```
[Base Model: SDXL or Flux]
      ↓
[Load LoRA: 花花.safetensors, weight=0.8]    ← 角色層
      ↓
[Load LoRA: A-萌系.safetensors, weight=0.6]  ← 風格層
      ↓
[KSampler] → [VAE Decode] → [Save Image]
```

→ 訓 9 個遠比訓 18 個快
→ 未來加新角色（如吉祥物擴編）只要 +1 個 LoRA、不必重訓所有組合
→ 風格 LoRA 可跨角色共用（A-萌系適用六貓）

---

## 五、起手建議

不要一次訓六貓、先單隻試水溫：

```
Week 1：選「花花」（萌系幼貓代表）為起手
  ─ 收 15-20 張定裝參考圖（網路搜尋 + 自家素材 + 既有設定圖）
  ─ 標 caption（品種 / 毛色 / 動作 / 表情）
  ─ home SDXL Animagine、rank 16 LoRA、訓 ~3 hr
  
Week 2：驗收花花 LoRA
  ─ 跑 20 張不同場景測試圖
  ─ 確認：臉一致 / 毛色一致 / 萌系氛圍對
  ─ 不一致 → 補資料 / 調 caption / 重訓

Week 3：A-style 風格 LoRA
  ─ 用花花 + 其他萌系貓圖、訓出「A 層萌系」風格 LoRA
  ─ 跟花花 LoRA 堆疊測試、確認分工合理

Week 4：擴展第二隻貓
  ─ 「雪雪」（白色長毛、緬因？）
  ─ 同樣流程、但風格 LoRA 沿用 A-style

→ 一個月後：花花 + 雪雪 + A-style = 完整萌系雙貓 pipeline
→ 三個月後：六貓 + A-style 完成、可開始 B / C 層
```

---

## 六、關鍵決策節點

```
Q1：要不要直接從 Flux 起手？
   ✗ 不要。Flux LoRA 訓練 home 跑不動、迭代成本太高
   ✓ 用 SDXL 在 home 跑通、未來再升 Flux

Q2：要不要訓「六貓合一」的單一大 LoRA？
   ✗ 不要。單一 LoRA 難分離角色、prompt 容易跑色
   ✓ 一隻一個 LoRA、模組化堆疊

Q3：三層身份要不要訓三個獨立大 LoRA？
   ✗ 不要。會跟角色 LoRA 衝突、且資料量翻三倍
   ✓ 角色 LoRA 鎖外觀、風格 LoRA 鎖氛圍、堆疊解決

Q4：要不要等 home GPU 升級再開工？
   ✗ 不要。6GB SDXL 已經夠 PoC、卡在硬體就會永遠不開始
   ✓ 現在用 SDXL 起手、未來 Flux 升級時資料能複用
```

---

## 七、相關文件

- [`../PROJECT.md`](../PROJECT.md) — NN 六貓設定總覽
- [`./nn-character-bible.html`](./nn-character-bible.html) — NN 角色聖經（外觀基準）
- [`../notes/六貓核心角色系統整理.md`](../notes/六貓核心角色系統整理.md) — 六貓 × 三層身份詳細
- [`../../image-studio/docs/tool-selection-guide.md`](../../image-studio/docs/tool-selection-guide.md) — LL 整體工具選用指南
- [`../../image-studio/docs/path-b-comfyui-roadmap.md`](../../image-studio/docs/path-b-comfyui-roadmap.md) — 路徑 B（ComfyUI + LoRA）roadmap

---

## 八、一句話總結

```
模型：階段 1 SDXL（home 訓得起）→ 階段 2 Flux Dev（雲端訓、商業級）
LoRA：6 角色 + 3 風格 = 9 個、堆疊出 18 種組合
起手：花花（萌系幼貓）單隻試水溫、一個月後雙貓、三個月後六貓完整
```

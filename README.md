# 和弦音階訓練器 Chord-Scale Trainer

爵士 chord-scale 理論互動訓練網站：給定和弦進行，逐一顯示每個和弦的對應調式/音階、和弦音、延伸音與 avoid note，可播放音階、琶音與範例樂句，並有測驗模式。單一 `index.html`，無外部相依，介面為繁體中文。

## 功能

- **預設和弦進行**（可移調，根音拼寫依調性正確拼寫）：
  - ii–V–I（大調）、iiø–V–i（小調，含 7alt 與 mMaj7）
  - Rhythm Changes A 段（簡化）
  - 爵士藍調 12 小節（簡化，含 #IVdim7）
  - 調式 vamp（So What 風格，Dorian 升半音）
  - 安達魯西亞進行 i–VII–VI–V
  - 自訂進行（文字輸入和弦符號，支援 maj7 / m7 / 7 / m7b5 / 7alt / mMaj7 / dim7 / 7sus4 / maj7#11 / 7#11 / 三和弦）
- **真實樂理資料**：12 種和弦類型 × 15 種音階（七調式、Locrian ♮2、旋律小調、Lydian Dominant、Altered、全半/半全減音階、和聲小調、Phrygian Dominant）。
  - m7 → Dorian、7 → Mixolydian、maj7 → Ionian（替代 Lydian）、m7b5 → Locrian（替代 Locrian ♮2）、7alt → Altered、mMaj7 → 旋律小調、dim7 → 全半減音階、7sus4 → Mixolydian（avoid 大三度）。
  - 每種組合的 avoid note 依替代音階分別定義（如 maj7 用 Lydian 時無 avoid、m7 用 Aeolian 時 b6 為 avoid）。
- **正確音名拼寫**：七聲音階依字母順序拼寫（如 Eb Dorian = Eb F Gb Ab Bb C Db；G Altered = G Ab Bb Cb Db Eb F）。
- **鋼琴鍵盤圖**：兩八度鍵盤標示根音／和弦音／延伸音／avoid note，點琴鍵發聲。
- **WebAudio 播放**：音階上下行、琶音、範例 lick（由非 avoid 音階音依固定型態生成，可換句）、整個進行（琶音串連＋卡片高亮）；無 AudioContext 時優雅降級。
- **測驗模式**：隨機和弦、四選一音階（干擾選項排除所有可接受答案，保證唯一正解）、得分與連對、答後解說。
- **對照總表**：由同一份樂理資料自動產生。

## 測試

`window.__app` 暴露核心邏輯（`chordScale`、`parseChord`、`buildProgression`、`makeQuiz`/`checkQuiz`、`makeLick` 等），jsdom 測試驗證：各和弦類型/調性的正確音級集合、avoid note 辨識、音名拼寫、進行移調拼寫、測驗答案判定與唯一正解、lick 不含 avoid 音等。

## 免責聲明

教育用途。和弦—音階對應採爵士樂常見 chord-scale 理論整理，不同教材取捨可能略有差異。

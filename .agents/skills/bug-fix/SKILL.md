---
name: bug-fix
description: 嵌入式韌體 Bug 修正方法。適用異常重現、根因分析、最小修正與 regression 驗證；不把未確認原因的現象直接改寫成新功能。
---

# Bug Fix

## 必要輸入
- 從 `../../TODO.md` 取得症狀、範圍與完成條件。
- 從 `../../context-index.md` 取得問題版本、last-known-good、issue、log、waveform 與測試入口。
- 缺少可重現條件時，先建立最小觀察點或等價證據，不宣稱已找到根因。

## 方法
1. 固定重現條件，分開記錄預期、實際與發生率。
2. 沿資料流、狀態轉移、時序或硬體事件縮小第一個偏離點；問題涉及 ISR、狀態機、共享資料或輸出仲裁時，依 `../architecture-design/patterns.md` 檢查既有模式的契約。
3. 以程式碼、log、量測或版本差異證明根因；相關性不是根因。
4. 優先修正最早造成錯誤的地方，避免用下游遮蔽或全域 workaround。
5. 保留對失敗路徑敏感的 regression，並執行受影響介面的回歸驗證。
6. 影響範圍、變更範圍與未解析項目依 `../../templates/impact-analysis.md` 記錄；修正採最小變更，不順便清理。


## 量測證據格式
依 `../../templates/measurement-evidence.md`。

## 交付證據
- 重現方式或無法重現的限制。
- 根因位置與因果鏈。
- 修改為何足夠且沒有擴張行為。
- 修正前後結果、regression 與仍待實板項目。

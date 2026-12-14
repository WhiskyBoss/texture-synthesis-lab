# 範例紋理合成 · Example-Based Texture Synthesis

以 PatchMatch 近似最近鄰搜尋從 48×48 程序生成範例合成大面積紋理：隨機初始化 NNF、鄰居傳播、指數縮小半徑隨機搜尋、重疊 patch 投票平均重建，逐輪能量（平均 patch MSE）下降。

## 功能
- 5 種範例：磚牆、圓點布、編織格紋、大理石紋、葉簇斑點
- Patch 大小、迭代輪數、輸出尺寸、隨機種子控制
- 範例／合成輸出／NNF 視覺化／能量曲線
- 純函數核心（`window.__app`）：`makeExample`、`patchDistance`、`patchMatch`、`reconstruct`、`synthesize`

## 免責聲明
非營利教育用途。範例紋理為程序生成的示意圖案，合成結果僅供教學演示，不涉及真實影像版權素材。

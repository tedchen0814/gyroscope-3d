# 3D 陀螺儀

在瀏覽器裡即時算圖的黃銅陀螺儀。模型用 Blender 建立，匯出成 Meshopt 壓縮的 glTF（GLB），再用 Three.js 顯示。

- 拖曳旋轉、雙指縮放
- 轉子持續旋轉，外環緩慢進動
- 手機上按「啟用傾斜控制」，傾斜手機就能轉動陀螺儀（需要 https；iOS 會先詢問「動作與方向」權限）

## 檔案

| 檔案 | 說明 |
|---|---|
| `index.html` | 網頁（Three.js 0.169.0，從 jsDelivr 載入） |
| `gyroscope.glb` | 模型，Meshopt 壓縮，約 115 KB（傳輸時約 25 KB） |
| `studio_1k.hdr` | 環境光，Poly Haven「Wooden Studio 05」by Alexander Scholten，CC0 |

## 本機預覽

需要用 http 伺服器開啟，直接雙擊 `index.html` 會載入失敗。網址加 `?hud` 可以顯示 FPS 和面數。

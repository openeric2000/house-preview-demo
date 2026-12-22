# 建材貼圖來源

每款花色的照片貼圖從哪裡來，畫框的畫面在最後一節。兩個來源都是 CC0 1.0（可以再散布、商用，不用署名）：

- Poly Haven：<https://polyhaven.com/license>（2026-12-19 查）
- ambientCG：<https://docs.ambientcg.com/license/>（2026-12-21 查）

原圖是 1K 的 JPG（顏色、OpenGL 法線、粗糙度），用 `npm run textures` 壓成 KTX2。處理設定在 `tools/textures/textures.config.json`。

| 花色代號 | 名稱 | 來源資產 | 作者 | 原始網址 | 授權 | 下載日期 |
|------|------|------|------|------|------|------|
| `wood-oak-light` | 淺橡木 | Laminate Floor 02（調色） | Dario Barresi、Charlotte Baglioni | <https://polyhaven.com/a/laminate_floor_02> | CC0 | 2026-12-21 |
| `wood-ash` | 梣木原色 | Laminate Floor 02（調色） | Dario Barresi、Charlotte Baglioni | <https://polyhaven.com/a/laminate_floor_02> | CC0 | 2026-12-21 |
| `wood-walnut` | 胡桃木 | Wood Floor | Dimitrios Savva | <https://polyhaven.com/a/wood_floor> | CC0 | 2026-12-21 |
| `wood-oak-grey` | 灰橡木 | Laminate Floor 02 | Dario Barresi、Charlotte Baglioni | <https://polyhaven.com/a/laminate_floor_02> | CC0 | 2026-12-21 |
| `tile-grey-60` | 淺灰 60×60 | Tiles 105 | ambientCG | <https://ambientcg.com/a/Tiles105> | CC0 | 2026-12-21 |
| `tile-white-10` | 白色小方磚 10×10 | Tiles 036 | ambientCG | <https://ambientcg.com/a/Tiles036> | CC0 | 2026-12-21 |
| `stone-ivory` | 米白 | Marble 004 | ambientCG | <https://ambientcg.com/a/Marble004> | CC0 | 2026-12-21 |
| `stone-grey-light` | 淺灰 | Marble 021 | ambientCG | <https://ambientcg.com/a/Marble021> | CC0 | 2026-12-21 |
| `stone-grey-dark` | 深灰 | Marble 024（調色） | ambientCG | <https://ambientcg.com/a/Marble024> | CC0 | 2026-12-21 |
| `veneer-neutral` | 中性木色 | Oak Veneer 05 | Jenelle van Heerden | <https://polyhaven.com/a/oak_veneer_05> | CC0 | 2026-12-21 |
| `veneer-light` | 淺原木 | Oak Veneer 02 | Jenelle van Heerden | <https://polyhaven.com/a/oak_veneer_02> | CC0 | 2026-12-21 |
| `board-white` | 白色 | White Maple Veneer | Jenelle van Heerden | <https://polyhaven.com/a/white_maple_veneer> | CC0 | 2026-12-21 |
| `board-wood-light` | 淺木色 | Oak Veneer 04 | Jenelle van Heerden | <https://polyhaven.com/a/oak_veneer_04> | CC0 | 2026-12-21 |
| `paint-detail` | 漆面細紋（只用法線和粗糙度） | White Plaster 02 | Rob Tuytel | <https://polyhaven.com/a/white_plaster_02> | CC0 | 2026-12-21 |
| `wallpaper-linen-grey` | 淺灰麻紋（壁紙） | Fabric 036 | ambientCG | <https://ambientcg.com/a/Fabric036> | CC0 | 2026-12-21 |
| `wallpaper-grasscloth` | 米色草蓆紋（壁紙） | Fabric 045 | ambientCG | <https://ambientcg.com/a/Fabric045> | CC0 | 2026-12-21 |
| `furniture-wood-mid` | 中性木色（家具） | Black Walnut Veneer 02 | Jenelle van Heerden | <https://polyhaven.com/a/black_walnut_veneer_02> | CC0 | 2026-12-21 |
| `furniture-wood-light` | 淺原木（家具） | Silver Oak Veneer 01 | Jenelle van Heerden | <https://polyhaven.com/a/silver_oak_veneer_01> | CC0 | 2026-12-21 |
| `fabric-grey` | 中灰織布（沙發） | Fabric 036 | ambientCG | <https://ambientcg.com/a/Fabric036> | CC0 | 2026-12-21 |
| `fabric-linen-beige` | 亞麻米灰（沙發） | Fabric 036 | ambientCG | <https://ambientcg.com/a/Fabric036> | CC0 | 2026-12-21 |
| `bedding-white` | 白床單 | Fabric 060 | ambientCG | <https://ambientcg.com/a/Fabric060> | CC0 | 2026-12-21 |
| `bedding-ivory` | 米白床單 | Fabric 032 | ambientCG | <https://ambientcg.com/a/Fabric032> | CC0 | 2026-12-21 |
| `rug-warm-grey` | 暖灰地毯 | Carpet 016 | ambientCG | <https://ambientcg.com/a/Carpet016> | CC0 | 2026-12-21 |
| `rug-oat` | 燕麥色地毯 | Carpet 014 | ambientCG | <https://ambientcg.com/a/Carpet014> | CC0 | 2026-12-21 |
| `appliance-steel` | 不鏽鋼（冰箱） | Metal 009 | ambientCG | <https://ambientcg.com/a/Metal009> | CC0 | 2026-12-21 |

## 畫框的畫面

`artwork-modern`、`artwork-japanese-hotel` 兩張拼圖，由 `tools/textures/artwork.js` 拼成。原圖都來自克里夫蘭美術館 Open Access，作品頁標 CC0（2026-12-22 用美術館的 API 查過每一件的授權欄）。

| 用在 | 作品 | 作者 | 原始網址 | 授權 | 下載日期 |
|------|------|------|------|------|------|
| `artwork-modern` | Composition with Red, Yellow, and Blue | Piet Mondrian | <https://clevelandart.org/art/1967.215> | CC0 | 2026-12-22 |
| `artwork-modern` | Composition | Otto Freundlich | <https://clevelandart.org/art/1992.277> | CC0 | 2026-12-22 |
| `artwork-modern` | Tightrope Walker | Paul Klee | <https://clevelandart.org/art/1961.154> | CC0 | 2026-12-22 |
| `artwork-modern` | With the Dot | Paul Klee | <https://clevelandart.org/art/1961.50> | CC0 | 2026-12-22 |
| `artwork-japanese-hotel` | Haboku, Splashed Ink Landscape | Sesshū Tōyō | <https://clevelandart.org/art/1955.43> | CC0 | 2026-12-22 |
| `artwork-japanese-hotel` | Haboku (Flung-ink) Landscape | Shūgetsu Tōkan | <https://clevelandart.org/art/1976.59> | CC0 | 2026-12-22 |
| `artwork-japanese-hotel` | Landscape | Sōami | <https://clevelandart.org/art/1963.262> | CC0 | 2026-12-22 |
| `artwork-japanese-hotel` | Plum Tree | Ogata Kōrin | <https://clevelandart.org/art/1983.10> | CC0 | 2026-12-22 |
| `artwork-japanese-hotel` | Landscape with a Distant Temple | 不詳 | <https://clevelandart.org/art/1979.52> | CC0 | 2026-12-22 |

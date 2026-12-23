# Old Lujiang on today's streets · 庐江老城今昔对照

An interactive map of the old walled county town of Lujiang (庐江), Anhui, China. One slider crossfades four aligned layers:

| Stop | Layer | Source |
|---|---|---|
| 1885 | Town drawing from the county gazetteer, stretched to fit | Guangxu 11 (1885) *Lujiang County Gazetteer* |
| 1945 | Hand-drawn street map, stretched to fit | Lujiang County Museum, via the 2026 fieldwork article below |
| 1969 | US CORONA spy-satellite photo, 10 Feb 1969 | CORONA Atlas, University of Arkansas |
| Today | Street map | OpenStreetMap contributors |

26 landmarks (gates, temples, offices, bridges, water gates, ponds, streets) are marked in Chinese and English, with notes in either language and a rating of how sure each placement is.

**Live page:** <https://clp93.github.io/osint/lujiang-old-town/> (once GitHub Pages is on for this repo)

## How it was made

1. The 1969 CORONA frame (mission 1106, frame 1106-2070df209) comes already orthorectified from the CORONA Atlas. It was matched to the base frame with SIFT features and an affine transform.
2. The OpenStreetMap layer was rendered for the same Web Mercator area and put through the same transform, so 1969 and today line up to within about 20 m (judged by eye on shared roads and canals).
3. The 1945 map (50 matched points) and the 1885 drawing (26 matched points) were stretched onto that frame with thin-plate splines. They are not surveys, so they look more exact than they are.
4. The city wall is traced just inside the moat visible in 1969. It measures about 3.1 km, against a recorded 852 *zhang* (about 2.7 km); the gap is unexplained.
5. Landmarks were placed from surviving sites, the 1969 photo, the 1945 map and published fieldwork, then rated:
   - **Well fixed:** a surviving site or the 1969 photo, mostly within about 50 m.
   - **Fairly sure:** the 1945 street map, within about 100 m.
   - **Rough:** mainly the 1885 drawing, possibly 100 m or more off.

As a check, OpenStreetMap's own positions for 金刚寺 (Jingang Temple) and 周瑜文化园 (Zhou Yu memorial park) fall within about 30 m of the markers.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: markup, styles, script and landmark data |
| `drawing.webp` | 1885 drawing, warped to the frame |
| `map1945.webp` | 1945 street map, warped to the frame, water tinted |
| `photo1969.jpg` | 1969 CORONA photo, cropped, aligned and contrast-adjusted |
| `today.webp` | OpenStreetMap rendering of the same area |

No build step. Open `index.html` from a web server (or GitHub Pages) and it runs.

## Sources

- 《边界未消 城迹可辨——安徽三座老县城空间辨识实践》, 中国文物报, 2026 ([NetEase repost](https://www.163.com/dy/article/L7B7A3CQ0552D4H1.html)): gate sites, bridges, the 1945 map
- 迟惠文《清代安徽庐江县城城池形态复原研究》, 国学 14(1), 2026 ([PDF](https://pdf.hanspub.org/cnc_1000896.pdf)): gates, bridges, temples, wall length
- [CORONA Atlas & Referencing System](https://corona.cast.uark.edu/), University of Arkansas: 1969 imagery
- [OpenStreetMap](https://www.openstreetmap.org/copyright): today's streets
- [百度百科 · 庐江古城](https://baike.baidu.com/item/%E5%BA%90%E6%B1%9F%E5%8F%A4%E5%9F%8E/717842) and [中安在线 · 漫谈庐州地名的文味儿](http://ls.anhuinews.com/lsqywh/202101/t20210115_5071865.html): street and canal history

Licences and credits for each layer are in [ATTRIBUTION.md](ATTRIBUTION.md).

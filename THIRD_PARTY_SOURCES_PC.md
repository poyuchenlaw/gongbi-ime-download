# 共筆輸入法 Windows 版第三方來源與授權

| 元件 | 上游 | 版本 | 授權 | 條件 | 交付 |
|---|---|---|---|---|---|
| Weasel 0.17.4 安裝器 | https://github.com/rime/weasel/releases/tag/0.17.4 | 9cc96e20dc71b80876b12f689bb5863c76c2a7ed | GPL-3.0（上游 LICENSE.txt） | 對應來源及所需建置／安裝資料 | Release：weasel-0.17.4-source.tar.gz（含遞迴子模組）；docs/WEASEL_COMMITS.json；原封上游安裝器與相同 tag＋全部子模組來源並列交付；依本次交付範圍已滿足來源提供 |
| Weasel 子模組 librime | https://github.com/rime/librime | 1c23358157934bd6e6d6981f0c0164f05393b497 | BSD-3-Clause | 保留授權、著作權與免責文字 | 上項 archive 的 librime/；licenses/LIBRIME_BSD-3-Clause.txt；不可據此認定與安裝器預編譯 rime.dll 完全相同 |
| Weasel 子模組 plum | https://github.com/rime/plum | cab9ed35289f2022b6888503750d2dfb1851dbe0 | 見 archive 中 plum/LICENSE | 保留上游原始通知 | weasel-0.17.4-source.tar.gz：plum/；原封上游安裝器與相同tag來源並列交付，來源提供依本輪範圍已滿足 |
| Weasel 來源子模組 glog | https://github.com/google/glog | 7b134a5c82c0c0b5698bb6bf7a835b230c5638e4 | BSD-3-Clause | 保留各元件原始授權；來源子模組不證明已編入版本 | weasel-0.17.4-source.tar.gz：librime/deps/glog/ |
| Weasel 來源子模組 leveldb | https://github.com/google/leveldb | 99b3c03b3284f5886f9ef9a4ef703d57373e61be | BSD-3-Clause | 保留各元件原始授權；來源子模組不證明已編入版本 | weasel-0.17.4-source.tar.gz：librime/deps/leveldb/ |
| Weasel 來源子模組 marisa-trie | https://github.com/rime/marisa-trie | 0d4e8ab58eec355facf8f65ff11ef811b330e373 | BSD-2-Clause／LGPL-2.1 雙授權，本次選 BSD-2-Clause（完整 COPYING 保留） | 保留各元件原始授權；來源子模組不證明已編入版本 | weasel-0.17.4-source.tar.gz：librime/deps/marisa-trie/ |
| Weasel 來源子模組 opencc | https://github.com/BYVoid/OpenCC | e5d6c5f1b78e28a5797e7ad3ede3513314e544b7 | Apache-2.0 | 保留各元件原始授權；來源子模組不證明已編入版本 | weasel-0.17.4-source.tar.gz：librime/deps/opencc/ |
| Weasel 來源子模組 yaml-cpp | https://github.com/jbeder/yaml-cpp | f7320141120f720aecc4c32be25586e7da9eb978 | MIT | 保留各元件原始授權；來源子模組不證明已編入版本 | weasel-0.17.4-source.tar.gz：librime/deps/yaml-cpp/ |
| Weasel隨附7-Zip、curl、WinSparkle及上游工具鏈 | https://github.com/rime/weasel/tree/0.17.4 | 隨原封上游0.17.4安裝器；未獨立重建 | 保留上游元件原授權及通知 | 原安裝器與相同tag及全部子模組來源並列交付 | licenses/WEASEL_*_NOTICE.txt與來源包；來源提供依本輪交付範圍已滿足，不另追上游預編譯相依 |
| octagram 外掛 | https://github.com/lotem/librime-octagram | 57d18b9f58e5284bd891d559f6bdd16cf60341e9 | BSD-3-Clause | 保留授權與免責 | librime-octagram-57d18b9f58e5-source.tar.gz |
| 語言模型 | https://github.com/lotem/rime-octagram-data | 97bf55046aad163c3d1881abae5312040b1bbed9 | LGPL-3.0 | 原樣上游模型，未重新訓練 | octagram-data-97bf55046aad-source.tar.gz |
| Rime 文字方案與字典 | https://github.com/rime | Weasel 0.17.4 隨附來源 | 各原始授權 | 保留各元件原授權及來源 | ZIP rime/、docs/SOURCES_MANIFEST.json、docs/REBUILD.md |
| 教育部重編國語辭典修訂本 | https://dict.revised.moe.edu.tw/ | 2015_20260929 | CC BY-ND 3.0 TW | 姓名標示及原條款 | rime/moe/、docs/PUB11C_PUBLIC_DATA.md |

教育部讀音的擷取與轉表不改動辭典條目，保留教育部的姓名標示與原授權條款。

完整通知見 ZIP docs/THIRD_PARTY_NOTICES.md、第三方授權.md 與 licenses/，以及 third-party-notices.tar.gz。安裝器原樣散布，不宣稱重建上游預編譯元件。

### PUB12 Windows 候選新增公開資料

- 讀音排序及接詞表依 [libchewing-data](https://github.com/chewing/libchewing-data/tree/c44e81aef24b06f1509f19e1be54c99812d0c43f) 原始詞表產生，Copyright (c) 2025 libchewing Core Team，LGPL-2.1-or-later。
- 臺灣字形及僅簡體字篩選依 [OpenCC](https://github.com/BYVoid/OpenCC/tree/3c518094b40d5fe2a2761b5845b911b7943d4252) 抽取與調整，Apache-2.0。
- 沿用教育部重編國語辭典修訂本，另讀取[教育部國語辭典簡編本](https://language.moe.gov.tw/001/Upload/Files/site_content/M0001/respub/dict_concised_download.html)（原始讀音及姓名標示，兩者皆 CC BY-ND 3.0 TW）。
- 對應原檔、短表、產生程式與完整授權附於 pub12-pc-data-source.tar.gz。

### Windows ZIP 文字資料及來源索引

逐檔來源及授權見 ZIP docs/SOURCES_MANIFEST.json。以下為實際交付檔案雜湊。

| 檔案 | SHA-256 |
|---|---|
| `rime/bopomofo.schema.yaml` | 0ad2e993cf9c065fe2efab2b58e5e15f6dd4e926ceb128fa62cd91371d49d0b6 |
| `rime/bopomofo_express.custom.yaml` | 35d2d3c3af30189907cabc9cf7d9508ffe7434998186f9c4329d5bfd3851241b |
| `rime/bopomofo_express.schema.yaml` | 5b8411f0a420f775cb993a71a22acebaeb9c39c8f9c07b4febe40981b53ad65f |
| `rime/default.custom.yaml` | 085ce35450baabdb44616e7b4e00c2fb1f2a8d0ec8b8789a3a98a7847afbe849 |
| `rime/default.yaml` | 90a1075a3fca1afa5d17117c9b8a6551c84b603fcbfed75c2b42718ae865c8b0 |
| `rime/essay.txt` | ae37983a4216145a6854375f21016358470c5dcf5ae9f6a54c29801e70b4d824 |
| `rime/gongbi_pc12_learning.dict.yaml` | c5e79ce4f9274dfed0924828057ff2a71539449cb848d42159726191c076d575 |
| `rime/gongbi_pc12_learning.schema.yaml` | e39796cf8f01ebae7ef68631c50f49bc15bf58ef0c70968f545224052480beb2 |
| `rime/gongbi_pc12_sandhi.dict.yaml` | 76842a2680ae5e2c2ac7ad1ad9d30d9129b08e3452eb815eccbb41fcdeb36a3b |
| `rime/grammar.yaml` | 08f35a1591a1f7b8bbafee6998da4a9d5004bf9df223d68d5fe2b50d7f6f5ca5 |
| `rime/key_bindings.yaml` | ee2476598b4cae89068b823868196eb07b5f72007a600814fe5804b39008b3ed |
| `rime/lua/gongbi_assoc_common.lua` | ee009fe3def41d1c8793d3750350f0504ff36dc744bbd329492729ee34a7c418 |
| `rime/lua/gongbi_assoc_filter.lua` | 32e59e8de7dbb2eec2e58d30f9c61925948e3260503edba7f2b87478e785d831 |
| `rime/lua/gongbi_assoc_processor.lua` | 5744dffec627be8b4cb70bb9394338515c30b67dbe9776ca225907d42c99f424 |
| `rime/lua/gongbi_assoc_translator.lua` | d733d8cd2a3317d8a746baa87b2ba3a285bb0933f0a7a4b82e646e4235abca77 |
| `rime/lua/gongbi_edit_filter.lua` | 5245d36819fdf5ab42763ac261464719337310f5822c22cc01ecb3556d24adc4 |
| `rime/lua/gongbi_edit_focus.lua` | 7b8876d3edc9e797ed0da2bec391d06a1b967f8f5e32ad33d7702d81aaa80100 |
| `rime/lua/gongbi_learning.lua` | 46d4d057bef9c0e390b0ce04a79dcb27e47330a19013d91cc962f5f9b2155bfc |
| `rime/lua/gongbi_local_text.lua` | 91e3cf9b871a7a3c3c7ffc25f1da40a67f7f94f3a6fe67f3c518d5f8bbe42b7c |
| `rime/lua/gongbi_public_lexicon.lua` | d67c5b31aba9bc6f1213f2713bbb8f659d10c7b3e68bc27306a01151fefa6eba |
| `rime/lua/gongbi_public_state.lua` | 3b837f514bd4d6d75385215696b5a2df8b3786983cee2c4cfdf0374e9a21c913 |
| `rime/lua/gongbi_tone.lua` | 30b692c95b3d061d7dc681592d13f76407d323e8be05f50b718b15662597fa80 |
| `rime/moe/ATTRIBUTION.txt` | 42c6b284c7c29d43ad57a7eb6f7d3a463dfb7a5a82b7d2efca5cc32c7c80b376 |
| `rime/moe/USAGE_INSTRUCTIONS.txt` | 43a5511bc1fa48b65e7b6966e29e15e32c9067369b3578497cbc2bfa59c25b0f |
| `rime/moe_reading_shapes.txt` | 285b8b07857813d590b1cc3c79a9626a222afc4544076ef4e510925264b3ab5a |
| `rime/pub12_continuations.tsv` | d3bbde3d27b145fbb14192a843e50d76c6ce423ba379ea4ae07ea5c9517dde51 |
| `rime/pub12_readings.tsv` | 28e8d552e50a5b53ea0cc2cc484c5773500c0059cd702e53766a88cfd99538b3 |
| `rime/pub12_variants.tsv` | 16a968956a9fc73a654153d7fa5e0dc3376ade39d3b9880e06d9f9ac1bb09e47 |
| `rime/punctuation.yaml` | d6f89592149098f0a2d0ed3e5c83f49adb6226cdf1d967b0bc0d293f4e5c496a |
| `rime/stroke.dict.yaml` | 0fe1c1c0673f3564f16deb1f659a75f3ad6a43e5308165dccfb63fd94864f631 |
| `rime/stroke.schema.yaml` | f541d4c7450370b2652ae5e4190396803504edc987f74f16718458811312f303 |
| `rime/symbols.yaml` | 6d08969525bd66c67abf1791c99928079356bd0e673386c49c1959d2a52fdbba |
| `rime/taiwan_readings.yaml` | 34b581deb1471ca612baaa41300a8b10d5929430ac3bd34449101f4ce0c10870 |
| `rime/terra_pinyin.dict.yaml` | 6b63c72de54b17af8ea8c161e93ec0a996f40b935fe16e7be5b959ea9e9ebb96 |
| `rime/weasel.custom.yaml` | 17d5e1754a965b15d858ef186096bacfd092de8b408bd8b5099a4b4ea4683a87 |
| `rime/zh-hant-t-essay-bgw.gram` | 0488ebd6688f900a39200f2b794f2f99bcbf1e8fc27280ae4a2324b08b1559c1 |
| `rime/zhuyin.yaml` | 1a0ba890292c19413a2ad7fbb847330e246c99425721112f40dfdd07c28756c1 |

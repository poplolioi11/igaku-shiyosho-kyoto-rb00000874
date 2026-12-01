# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、116 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。正文等大假名保留在閱讀 TXT，較小的旁訓依可辨字位及左右側存入 JSON、TEI 與 TSV。部分淡墨小字、細訓點與重複版心採選錄。114 幅有本機古籍 OCR 候選，首尾兩幅布面封皮直接目視辨認。背墨與露出鄰頁依所見標記。

使用本機古籍 OCR 提供候選文字，再逐幅回到原圖核對。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 116 canvases were inspected against the source images with AI assistance. Local OCR suggestions were consulted. Full-size katakana are retained in the reading TXT. Legible marginal kana are annotated by character position and side in JSON, TEI and TSV. Faint glosses, fine reading marks and repeated folio marks are selectively recorded. Local OCR candidates were available for 114 canvases. The two cloth covers were reviewed visually. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000874) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000874/manifest.json)

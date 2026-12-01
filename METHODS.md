# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 6 冊、352 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。每冊按館方影幅編號，右面先於左面。序、引書、目次、卷端、版心、歌訣、圖標、方名與小字均保留分層或定位。刷墨空區、透印、書口露出的鄰葉及補紙不混入正文。可辨處保存手寫圈點，部分淡筆及重複書口只錄可定位者。

使用本機古籍 OCR 提供候選文字，再逐幅回到原圖核對。逐幅評估正面印文、原刻句讀、眉批及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 352 canvases were inspected against the source images with AI assistance. Local OCR suggestions were consulted. The source is read by canvas, right face before left. Prefaces, bibliography, contents, folio marks, diagrams, verse, formula names and small print are separately identified where legible. Ink smears, show-through, neighboring leaves and paper repairs are recorded as observations. Legible handwritten stops are anchored to the text. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://catalog.princeton.edu/catalog/9939238033506421) · [館方 IIIF 分冊總目](https://figgy.princeton.edu/concern/scanned_resources/794f89bb-1c8f-401f-a9ee-9a3c1f3af2d9/manifest)

# mysitetest
# 🧋 RR 飲料店 — 品牌展示與線上點餐網頁

> **用心泡好茶，RR 最堅持！**  
> 以原生 HTML5、CSS3 與 JavaScript 打造的單一檔案（Single-File）台式手搖飲品牌官網與互動點餐系統，支援甜度冰量客製化、買五送一自動折抵計算，並串接 Google Apps Script 將訂單即時寫入 Google 試算表。

---

## ✨ 專案亮點與主要功能

- **台式手繪文創視覺**：採用暖奶茶米黃、手炒黑糖深棕與芒果金黃配色，搭配純 SVG 繪製的品牌吉祥物徽章與 14 款飲品插畫杯（含波霸珍珠、黑糖紋路、檸檬切片與推薦印章）。
- **四大系列完整菜單**：涵蓋 **RR 招牌推薦**、**經典原茶系列**、**濃郁奶茶與鮮奶** 與 **消暑冰沙與果茶**，支援 S / M / L 尺寸切換與價格顯示。
- **客製化點餐彈窗**：點擊任一飲品即可選擇尺寸、甜度（微糖／半糖／少糖／全糖）與冰量（去冰／微冰／少冰／正常冰）。
- **「開幕慶買五送一」自動折抵購物車**：側邊點餐單內建優惠進度提示，當總杯數滿 6 杯時自動折抵單價最低的一杯飲品（滿 12 杯折抵 2 杯，以此類推），並提供門市自取與外送表單切換。
- **訂單寫入 Google 試算表**：透過 Google Apps Script Web App 接收訂單資料，搭配 `text/plain;charset=utf-8` 傳輸避免瀏覽器 `OPTIONS` 預檢造成的 CORS 限制，並提供訂單收據檢視與一鍵複製訂單功能。

---

## 🛠️ 使用技術

- **前端結構與視覺**：原生 HTML5、內嵌 SVG 插畫
- **樣式與版面**：原生 CSS3（CSS Variables、Flexbox / Grid 排版、RWD 響應式設計）
- **互動與狀態邏輯**：原生 JavaScript（ES6+）、`fetch` 非同步請求
- **後端與資料儲存**：Google Apps Script (GAS) + Google 試算表

---

## 📁 專案結構

```text
.
├── index.html          # 主要單一檔案網頁應用程式（含 HTML、CSS 與 JavaScript）
└── README.md           # 專案說明文件

### 🔗 我的測試網頁快捷連結
   - 📊 [銷售明細自動化樞紐分析儀表板](https://s890500-dev.github.io/mysitetest/pivotanalyze.html)
   - 🌸 [Perfume 網頁](https://s890500-dev.github.io/mysitetest/Perfume.html)

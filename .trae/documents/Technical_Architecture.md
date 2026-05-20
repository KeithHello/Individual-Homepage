## 1. 架構設計
本網站屬於展示型企業官網，採用現代前端框架開發，搭配靜態網站生成 (SSG) 提升 SEO 表現。無須複雜的後端登錄系統，聯絡表單透過 Serverless 函數或第三方表單服務處理。

```mermaid
graph TD
    A["用戶瀏覽器 (User Browser)"] -->|HTTPS| B["前端應用 (Next.js / React)"]
    B -->|API 請求| C["表單處理 API (Next.js API Route / Resend)"]
    B -->|靜態資源| D["邊緣網路 CDN (Vercel)"]
```

## 2. 技術說明
- **前端框架**: `Next.js` (App Router) + `React@18` - 提供極佳的 SEO 支援與頁面載入速度。
- **樣式與 UI 庫**: `Tailwind CSS v3` (響應式設計), `Framer Motion` (高級流暢動畫), `Lucide React` (圖標)。
- **開發語言**: `TypeScript` - 確保代碼類型安全。
- **表單處理**: Next.js API Routes 搭配發信服務 (如 Resend 或 Formspree)。
- **部署環境**: `Vercel` - 首選方案，與 Next.js 完美整合。

## 3. 路由定義
為追求最佳的轉換率與現代感體驗，全站架構設計為 **單頁式應用 (Single Page Application, SPA)** 滾動形式，搭配平滑滾動導航：

| 區塊錨點 (Anchor) | 頁面用途 |
|-------|---------|
| `#home` | 首頁主視覺與標語 |
| `#about` | 代表致辭與企業理念 |
| `#works` | 實績展示 (教育App、自動化腳本等) |
| `#services` | 服務詳情與透明報價 |
| `#workflow` | 服務提供與交易流程步驟 |
| `#company` | 企業資訊與特定商取引法 |
| `#contact` | 聯絡表單 |

## 4. API 定義
本專案為純展示網站，無後端業務邏輯，僅需處理聯絡表單：

| 端點 | 方法 | 說明 |
|-------|---------|---------|
| `/api/contact` | POST | 處理訪客提交的諮詢表單，觸發 Email 發送 |

**請求定義 (Request Schema):**
```typescript
interface ContactRequest {
  name: string;
  company?: string;
  email: string;
  inquiryType: 'consulting' | 'development' | 'hardware' | 'other';
  message: string;
}
```

## 5. 部署建議 (Deployment Plan)
1. **託管平台 (Hosting)**：推薦使用 **Vercel**。Next.js 的母公司，提供最原生的支援、全球 CDN 分發，並可自動從 GitHub 觸發 CI/CD 部署。
2. **網域配置 (Domain)**：透過 Vercel Dashboard 綁定您的自訂網域，Vercel 會自動化配置免費 SSL 憑證 (HTTPS)。
3. **郵件服務 (Email)**：表單的信件轉發，建議註冊 **Resend** 服務，配置於 Vercel 的環境變數 (`Environment Variables`) 中。
4. **維護與更新**：由於沒有複雜的資料庫，後續修改文案或新增實績，只需將程式碼推送至 Git 儲存庫，Vercel 將自動重新構建並上線。

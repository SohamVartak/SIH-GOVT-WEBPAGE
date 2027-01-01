# Bharat Material Grid source guide

[Project overview](../README.md) · 93 source, configuration and database files grouped by purpose. Each link opens the file directly.

## Import and normalization

- [app/api/ai-structure/route.js](../app/api/ai-structure/route.js)
- [app/api/analyze-csv/route.ts](../app/api/analyze-csv/route.ts)
- [app/api/extract/route.js](../app/api/extract/route.js)
- [app/api/normalize-materials/route.ts](../app/api/normalize-materials/route.ts)
- [app/api/process-datasheet/route.js](../app/api/process-datasheet/route.js)
- [app/test-upload/page.js](../app/test-upload/page.js)
- [src/components/upload/BulkDatasheetUploader.tsx](../src/components/upload/BulkDatasheetUploader.tsx)
- [src/components/views/UploadWorkflowView.tsx](../src/components/views/UploadWorkflowView.tsx)

## Matching, search and embeddings

- [app/api/generate-embeddings/route.js](../app/api/generate-embeddings/route.js)
- [app/api/match-materials/route.js](../app/api/match-materials/route.js)
- [app/api/part-search/route.js](../app/api/part-search/route.js)
- [app/api/semantic-search/route.js](../app/api/semantic-search/route.js)
- [lib/materialHarmonization.ts](../lib/materialHarmonization.ts)
- [lib/materialSearch.js](../lib/materialSearch.js)
- [src/components/views/AIMatchCenterView.tsx](../src/components/views/AIMatchCenterView.tsx)
- [src/materialHarmonization.ts](../src/materialHarmonization.ts)

## Review and master catalog

- [app/api/admin/ai-code-approvals/route.js](../app/api/admin/ai-code-approvals/route.js)
- [app/api/assign-bmg/route.js](../app/api/assign-bmg/route.js)
- [app/api/material-migration/bulk/route.js](../app/api/material-migration/bulk/route.js)
- [app/api/material-migration/route.js](../app/api/material-migration/route.js)
- [app/api/materials/active/route.js](../app/api/materials/active/route.js)
- [app/api/ncs-master/route.js](../app/api/ncs-master/route.js)
- [app/api/recent-products/route.js](../app/api/recent-products/route.js)
- [app/api/save-material/route.js](../app/api/save-material/route.js)
- [app/api/standardization-action/route.js](../app/api/standardization-action/route.js)
- [app/api/standardization-requests/route.js](../app/api/standardization-requests/route.js)
- [src/components/views/CommonMasterView.tsx](../src/components/views/CommonMasterView.tsx)
- [src/components/views/Material360View.tsx](../src/components/views/Material360View.tsx)
- [src/components/views/MaterialMigrationView.tsx](../src/components/views/MaterialMigrationView.tsx)
- [src/components/views/ReviewQueueView.tsx](../src/components/views/ReviewQueueView.tsx)

## Administration and reporting

- [app/admin/datasheet/download/route.js](../app/admin/datasheet/download/route.js)
- [app/admin/page.tsx](../app/admin/page.tsx)
- [app/api/admin/datasheet/route.js](../app/api/admin/datasheet/route.js)
- [app/api/admin/user/route.ts](../app/api/admin/user/route.ts)
- [app/api/audit-log/route.js](../app/api/audit-log/route.js)
- [app/api/dashboard-stats/route.js](../app/api/dashboard-stats/route.js)
- [app/api/data-quality/route.js](../app/api/data-quality/route.js)
- [app/api/datasheet-download/route.js](../app/api/datasheet-download/route.js)
- [app/api/erp-integration/route.js](../app/api/erp-integration/route.js)
- [src/components/views/AdminView.tsx](../src/components/views/AdminView.tsx)
- [src/components/views/AuditCenterView.tsx](../src/components/views/AuditCenterView.tsx)
- [src/components/views/DataQualityView.tsx](../src/components/views/DataQualityView.tsx)

## Other server routes

- [app/api/auth/profile/route.ts](../app/api/auth/profile/route.ts)
- [app/api/auth/session/route.js](../app/api/auth/session/route.js)

## Pages and views

- [app/dashboard/page.tsx](../app/dashboard/page.tsx)
- [app/layout.tsx](../app/layout.tsx)
- [app/page.tsx](../app/page.tsx)
- [src/components/views/CPSEManagementView.tsx](../src/components/views/CPSEManagementView.tsx)
- [src/components/views/DashboardView.tsx](../src/components/views/DashboardView.tsx)
- [src/components/views/HomeView.tsx](../src/components/views/HomeView.tsx)
- [src/components/views/LoginView.tsx](../src/components/views/LoginView.tsx)
- [src/components/views/ProcurementView.tsx](../src/components/views/ProcurementView.tsx)
- [src/components/views/RegisterView.tsx](../src/components/views/RegisterView.tsx)

## Shared components

- [src/components/common/BharatAIAssistant.tsx](../src/components/common/BharatAIAssistant.tsx)
- [src/components/common/CommandPalette.tsx](../src/components/common/CommandPalette.tsx)
- [src/components/common/FloatingChatbotButton.tsx](../src/components/common/FloatingChatbotButton.tsx)
- [src/components/common/GovernmentLogos.tsx](../src/components/common/GovernmentLogos.tsx)
- [src/components/common/NotificationsDrawer.tsx](../src/components/common/NotificationsDrawer.tsx)
- [src/components/common/ToastContainer.tsx](../src/components/common/ToastContainer.tsx)
- [src/components/demo/SIHDemoModal.tsx](../src/components/demo/SIHDemoModal.tsx)
- [src/components/layout/GovBreadcrumb.tsx](../src/components/layout/GovBreadcrumb.tsx)
- [src/components/layout/GovFooter.tsx](../src/components/layout/GovFooter.tsx)
- [src/components/layout/GovHeader.tsx](../src/components/layout/GovHeader.tsx)
- [src/components/layout/Header.tsx](../src/components/layout/Header.tsx)
- [src/components/layout/Sidebar.tsx](../src/components/layout/Sidebar.tsx)
- [src/components/ui/AIInsightCard.tsx](../src/components/ui/AIInsightCard.tsx)
- [src/components/ui/AnimatedButton.tsx](../src/components/ui/AnimatedButton.tsx)
- [src/components/ui/AnimatedDrawer.tsx](../src/components/ui/AnimatedDrawer.tsx)
- [src/components/ui/AnimatedModal.tsx](../src/components/ui/AnimatedModal.tsx)
- [src/components/ui/ConfidenceMeter.tsx](../src/components/ui/ConfidenceMeter.tsx)
- [src/components/ui/EmptyState.tsx](../src/components/ui/EmptyState.tsx)
- [src/components/ui/KPICard.tsx](../src/components/ui/KPICard.tsx)
- [src/components/ui/LoadingSkeleton.tsx](../src/components/ui/LoadingSkeleton.tsx)
- [src/components/ui/ProgressBar.tsx](../src/components/ui/ProgressBar.tsx)
- [src/components/ui/StatusBadge.tsx](../src/components/ui/StatusBadge.tsx)

## State, types and data

- [lib/supabase.ts](../lib/supabase.ts)
- [src/context/AppContext.tsx](../src/context/AppContext.tsx)
- [src/data/mockData.ts](../src/data/mockData.ts)
- [src/types/index.ts](../src/types/index.ts)

## Entry points, styles and configuration

- [app/globals.css](../app/globals.css)
- [eslint.config.mjs](../eslint.config.mjs)
- [index.html](../index.html)
- [metadata.json](../metadata.json)
- [next-env.d.ts](../next-env.d.ts)
- [next.config.ts](../next.config.ts)
- [package.json](../package.json)
- [postcss.config.mjs](../postcss.config.mjs)
- [server.ts](../server.ts)
- [src/App.tsx](../src/App.tsx)
- [src/index.css](../src/index.css)
- [src/main.tsx](../src/main.tsx)
- [tsconfig.json](../tsconfig.json)
- [vite.config.ts](../vite.config.ts)


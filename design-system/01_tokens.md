# 第一章：设计令牌（CSS 变量定义）

> **产品经理**：无需关注此章，AI 会自动应用。
> **前端开发**：将此段放入项目 CSS 的 `:root`，作为全局变量基础。

```css
:root {
  /* ── 公司默认品牌色（客户项目用品牌包覆盖） ── */
  --color-primary:        #1B4FD8;
  --color-primary-hover:  #1640B8;
  --color-primary-active: #1438A0;
  --color-primary-light:  rgba(27, 79, 216, 0.10);
  --color-primary-lighter:rgba(27, 79, 216, 0.06);
  --color-secondary:      #64748B;
  --color-accent:         #0EA5E9;

  /* ── 字体（客户项目在品牌包中覆盖） ── */
  --font-family:        -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
  --font-size-xs:       12px;
  --font-size-sm:       13px;
  --font-size-base:     14px;
  --font-size-md:       16px;
  --font-size-lg:       20px;
  --font-size-xl:       24px;
  --font-size-2xl:      32px;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-bold:   600;
  --line-height-tight:  1.3;
  --line-height-normal: 1.6;

  /* ── 中性色 ── */
  --color-bg:             #FFFFFF;
  --color-bg-secondary:   #F7F8FA;
  --color-bg-tertiary:    #F0F2F5;
  --color-border:         #E5E7EB;
  --color-border-strong:  #D1D5DB;
  --color-text-primary:   #111827;
  --color-text-secondary: #4B5563;
  --color-text-tertiary:  #9CA3AF;
  --color-text-disabled:  #D1D5DB;
  --color-text-inverse:   #FFFFFF;

  /* ── 功能色 ── */
  --color-success:    #10B981;
  --color-success-bg: #ECFDF5;
  --color-warning:    #F59E0B;
  --color-warning-bg: #FFFBEB;
  --color-danger:     #EF4444;
  --color-danger-bg:  #FEF2F2;
  --color-info:       #3B82F6;
  --color-info-bg:    #EFF6FF;

  /* ── 圆角（简洁商务基调） ── */
  --radius-sm:   2px;
  --radius-md:   4px;
  --radius-lg:   6px;
  --radius-xl:   8px;
  --radius-full: 9999px;

  /* ── 间距（8px 基准网格） ── */
  --space-1:  4px;
  --space-2:  8px;
  --space-3:  12px;
  --space-4:  16px;
  --space-5:  20px;
  --space-6:  24px;
  --space-8:  32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;

  /* ── 阴影 ── */
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.06);
  --shadow-md: 0 2px 6px rgba(0,0,0,0.08);
  --shadow-lg: 0 4px 12px rgba(0,0,0,0.10);

  /* ── 过渡 ── */
  --transition-fast:   0.15s ease;
  --transition-normal: 0.25s ease;

  /* ── 布局 ── */
  --sidebar-width:     240px;
  --topbar-height:     56px;
  --content-max-width: 1200px;
}
```

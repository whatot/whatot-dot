# 设计系统落地示例

这些示例把 [设计系统基准数据](rules-design-system-baseline.md) 变成可以直接放进项目设计系统的实现形状。完整的 CSS 基准实现位于 [example-design-system-tokens.css](example-design-system-tokens.css)。示例用于说明接线方式，项目可以改名或映射到自己的 token 命名，但应保留有限刻度、语义角色和组件引用关系。

## 推荐的落地顺序

1. 将 `example-design-system-tokens.css` 作为主题层基准实现载入一次。
2. 为项目的任务和平台约束调整语义角色的映射。
3. 让 primitive 和 compound component 只引用语义角色与有限刻度。
4. 让页面 scaffold 只组合组件，不在页面中重新定义颜色、间距和阴影。
5. 用真实内容和状态验证，只有验证失败时才回到体系层调整。

## 主题层示例

```css
/* 主题层保留原始色阶与语义角色的边界。组件只读取语义角色。 */
:root {
  --surface: var(--grey-100);
  --surface-raised: #fff;
  --surface-sunken: var(--grey-200);
  --border: var(--grey-300);
  --border-strong: var(--grey-500);
  --text-primary: var(--grey-900);
  --text-secondary: var(--grey-700);
  --text-tertiary: var(--grey-600);
  --text-disabled: var(--grey-400);
  --action: var(--primary-500);
  --action-text: #fff;
}

@media (prefers-color-scheme: dark) {
  :root {
    --surface: var(--grey-900);
    --surface-raised: var(--grey-800);
    --surface-sunken: hsl(209, 61%, 12%);
    --border: var(--grey-700);
    --border-strong: var(--grey-400);
    --text-primary: var(--grey-200);
    --text-secondary: var(--grey-300);
    --text-tertiary: hsl(209, 23%, 66%);
    --text-disabled: var(--grey-600);
    --action: var(--primary-400);
    --action-text: var(--grey-900);
  }
}
```

## 组件示例

```css
.button {
  min-height: var(--space-7);
  padding-inline: var(--space-4);
  border: var(--border-width) solid transparent;
  border-radius: var(--radius);
  background: var(--action);
  color: var(--action-text);
  font-size: var(--text-base);
  font-weight: var(--weight-bold);
  line-height: var(--leading-snug);
  box-shadow: var(--shadow-1);
}

.field {
  min-height: var(--space-7);
  padding-inline: var(--space-4);
  border: var(--border-width) solid var(--border-strong);
  border-radius: var(--radius);
  background: var(--surface-raised);
  color: var(--text-primary);
}

.field::placeholder {
  color: var(--text-tertiary);
}

.field:focus-visible {
  outline: var(--border-width-thick) solid var(--action);
  outline-offset: var(--space-1);
}
```

```html
<section class="card" aria-labelledby="billing-title">
  <h2 id="billing-title">Billing details</h2>
  <p class="secondary">Use the address associated with this account.</p>
  <label for="address">Address</label>
  <input id="address" class="field" autocomplete="street-address" />
  <button class="button" type="submit">Save address</button>
</section>
```

这个例子展示了三个稳定关系。卡片表面引用 `surface-raised`，正文层级引用 `text-primary` 和 `text-secondary`，控件使用 `action`、`border-strong`、固定间距和固定 elevation。页面可以改变任务内容和组件组合，页面级 CSS 不需要重新发明这些值。

## 例外示例

如果产品需要品牌紫色、平台要求 `8px` 圆角或桌面端必须使用系统字体，覆写应集中在主题层，并留下原因。

```css
/* 例外理由：品牌规范要求紫色主动作，组件接口不变。 */
:root {
  --primary-500: hsl(262, 83%, 48%);
  --primary-600: hsl(262, 83%, 42%);
  --action: var(--primary-500);
}
```

例外覆盖的是系统映射。页面和组件继续使用 `--action`，这样主题、状态、无障碍和跨页面验证仍然有统一入口。

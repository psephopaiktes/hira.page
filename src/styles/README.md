# CSS Rule

ネイティブCSSのみを使用する（プリプロセッサなし）。ネスト・カスタムプロパティ・Relative Color Syntax を活用する。

## ブレークポイント

画面幅のしきい値は `breakpoints.css` に定義する。各フラグはしきい値未満で `false`、しきい値以上で `true` になる。

```css
.example {
  @container viewport style(--bp-xs: false) {
    display: none;
  }
}
```

`viewport` は `body` に付けたコンテナ名。`body` が `:root` からフラグを継承するので、途中に別のコンテナがあっても画面幅のフラグを参照できる。

`@container` で切り替えられるのはコンテナの子孫。ページのレイアウトは `body` の直下にある `.l-body` に指定する。`body` 自身の文字サイズは `--when-md-up` と `var()` で切り替える。

```css
body {
  --body-font-size-md: var(--when-md-up) 16px;
  font-size: var(--body-font-size-md, 14px);
}
```

`md` 未満のフラグは無効値なので `14px`、`md` 以上のフラグは空の値なので `16px` が適用される。`prefers-color-scheme` などの環境設定には `@media` を使う。

## カラー

カラーは `--color-*`（hex）をカスタムプロパティで定義（`foundation.css`）。透明度は Relative Color Syntax で指定する。

```css
/* 透明度あり */
color: rgb(from var(--color-theme) r g b / 0.5);

/* 透明度100% */
color: var(--color-theme);
```

## 共通の再利用値

`foundation.css` の `:root` に定義：

- `--transition`（トランジション）
- `--filter-shadow`（共通シャドウ）
- `--color-placeholder`（画像プレースホルダ）

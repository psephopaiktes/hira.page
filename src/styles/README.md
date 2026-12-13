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

`body` 自身のレイアウトやフォントサイズは、`breakpoints.css` の同じしきい値で切り替えたカスタムプロパティを `var()` で参照する。画面幅の数値は `breakpoints.css` にまとめる。`prefers-color-scheme` などの環境設定には `@media` を使う。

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

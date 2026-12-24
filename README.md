# 平安夜祝福 H5

这是一个平安夜祝福页面，使用 GitHub Pages 托管。

## 页面地址

https://36gif.github.io/pingan-night/

## 本地文件

- `index.html`：页面主文件
- `apple.png`：页面图片
- `music.mp3`：背景音乐

## 修改祝福内容

打开 `index.html`，搜索需要修改的文字，直接替换即可。

## 短链跳转

如果使用 Vercel 短链，`vercel.json` 中的跳转地址填写：

```json
{
  "redirects": [
    {
      "source": "/133",
      "destination": "https://36gif.github.io/pingan-night/",
      "permanent": false
    }
  ]
}

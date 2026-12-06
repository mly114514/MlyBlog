# 内容与文章说明

### 文章撰写方法

https://docs-firefly.cuteleaf.cn/zh/

## 可下载文件（附件）

文章中需要供读者下载的文件（如 zip、pdf、安装包等二进制文件）**不要放在 `src/content/posts/` 里**，请放到项目根目录的 `public/` 下，例如：

```
public/downloads/OneGate-项目包.zip
```

然后在文章 Markdown 中用站点根路径链接：

```md
[项目包下载](/downloads/OneGate-项目包.zip)
```

原因：`src/pages/posts/[...slug].astro` 会通过 `import.meta.glob("../../**")` 扫描 `src/` 下的文件用于解析本地封面图。二进制文件放在 `src/` 内会被 Vite 当作文本模块解析，导致构建失败（`stream did not contain valid UTF-8`）。`public/` 下的文件会被原样复制到站点根目录，不参与模块打包。

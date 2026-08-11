# 同济大学推荐信 LaTeX 模板

[English](README.md) | 简体中文

这是一个经过匿名化处理的单页英文推荐信模板，包含同济大学视觉元素。即使你从未使用过 LaTeX，也可以按照下面的步骤完成修改和导出。

## 效果预览

<p align="center">
  <a href="tongji-template.pdf">
    <img src="assets/tongji-template-preview.png" alt="同济大学推荐信模板效果预览" width="680">
  </a>
</p>

点击预览图可以打开编译好的 PDF。

## 最简单的用法：使用 Overleaf

Overleaf 是一个在线 LaTeX 编辑器。使用它不需要在电脑上安装 LaTeX，适合第一次接触 LaTeX 的用户。

### 1. 下载模板

在本仓库页面点击绿色的 **Code** 按钮，再点击 **Download ZIP**。不要只下载 `tongji-template.tex`，因为模板还需要 `assets` 文件夹中的校徽素材。

### 2. 上传到 Overleaf

1. 登录 [Overleaf](https://www.overleaf.com/)。
2. 点击 **New Project**，选择 **Upload Project**。
3. 上传刚刚下载的 ZIP 文件。
4. 打开项目后，确认主文件是 `tongji-template.tex`。

如果 Overleaf 没有识别到主文件，请先解压 ZIP，进入解压后的文件夹，再把其中的所有文件和 `assets` 文件夹重新压缩。新的 ZIP 根目录中应当直接看到 `tongji-template.tex`，而不是先看到另一层文件夹。

Overleaf 的官方上传说明见 [Uploading a project](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project)。

### 3. 选择 XeLaTeX

这个模板必须使用 **XeLaTeX**，不能使用默认的 pdfLaTeX。

在 Overleaf 项目设置中找到 **Compiler**，将编译器改为 **XeLaTeX**，然后点击 **Recompile**。如果设置正确，右侧会出现一页 PDF。

### 4. 修改推荐信

在左侧打开 `tongji-template.tex`。模板中所有待填写内容都采用下面的形式：

```tex
\Field{Applicant Name}
```

请把整段 `\Field{...}` 替换为真实内容。例如：

```tex
% 修改前
\Field{Applicant Name}

% 修改后
Zhang San
```

不要只修改花括号里的文字，否则最终 PDF 中仍会保留灰色斜体和方括号。

建议按以下顺序修改：

1. 推荐人姓名、职称、院系、邮箱和电话。
2. 日期、申请人姓名、项目名称和学校名称。
3. 推荐人与申请人的关系及认识时间。
4. 课程、项目或研究经历中的具体事实和可核实成果。
5. 推荐强度、落款信息，以及推荐人确认后的签名。

模板正文只是写作框架。请让推荐人根据亲身了解的事实进行修改和确认，不要直接提交未核实的示例文字。

### 5. 导出 PDF

每次修改后点击 **Recompile** 查看效果。确认无误后，在 PDF 预览区域点击下载按钮，保存最终 PDF。Overleaf 的官方说明见 [Downloading a project](https://docs.overleaf.com/managing-projects-and-files/downloading-a-project)。

## 几个必须知道的 LaTeX 规则

LaTeX 会把部分符号当作命令。正文中需要这些符号时，请按右侧方式输入：

| 想显示的字符 | 在 `.tex` 中输入 |
| --- | --- |
| `%` | `\%` |
| `&` | `\&` |
| `_` | `\_` |
| `#` | `\#` |

还需要注意：

- `%` 后面的同一行内容会被当作注释，不会出现在 PDF 中。
- `{` 与 `}` 必须成对出现。
- 不要修改 `assets/Tongji.pdf` 和 `assets/logo-watermark.pdf` 的路径或文件名。
- 本模板按英文推荐信设计。如果要加入大量中文内容，需要额外配置中文字体和宏包。

## 常见问题

### 出现 `fontspec` 相关错误

通常是因为编译器仍为 pdfLaTeX。请将编译器改为 XeLaTeX 后重新编译。

### 出现 `File ... not found`

请确认上传的是完整项目，并且项目中仍有以下两个文件：

```text
assets/Tongji.pdf
assets/logo-watermark.pdf
```

### PDF 中仍有灰色方括号

说明还有 `\Field{...}` 没有替换。使用编辑器的搜索功能查找 `\Field`，逐项检查。

### 推荐信变成两页

优先精简重复表达，让每段只保留具体、可核实的信息。除非熟悉 LaTeX，否则不建议直接修改页边距或字体大小。

### 修改后编译失败

先检查刚刚修改的位置，尤其是未转义的 `%`、`&`、`_`、`#`，以及缺失的 `}`。如果仍无法解决，可以恢复到上一次可编译的版本，再分小段修改。

## 在本地编译

如果电脑上已经安装了带 XeLaTeX 的 TeX 发行版，可以在项目目录运行：

```bash
xelatex -interaction=nonstopmode -halt-on-error tongji-template.tex
xelatex -interaction=nonstopmode -halt-on-error tongji-template.tex
```

生成的文件是 `tongji-template.pdf`。第一次接触 LaTeX 时，仍然推荐优先使用 Overleaf。

## 文件说明

- `tongji-template.tex`：需要编辑的推荐信源文件。
- `tongji-template.pdf`：编译好的效果预览。
- `assets/Tongji.pdf`：页眉中的同济大学标识。
- `assets/logo-watermark.pdf`：页面中的浅色校徽水印。
- `NOTICE.md`：项目与同济大学不存在官方关联的声明。

## 提交前检查

- 已搜索并清除所有 `\Field{...}` 占位符。
- 姓名、职称、院系、联系方式和日期准确无误。
- 推荐内容均由推荐人核实，并获得推荐人同意。
- PDF 只有一页，没有文字溢出、遮挡或空白页。
- 最终 PDF 中没有不应公开的个人信息或编辑备注。

## 许可与商标声明

MIT License 仅适用于 LaTeX 源码和仓库文档。同济大学名称、校名标识、校徽及其他机构标志不包含在 MIT License 的授权范围内，相关权利归其权利人所有。使用前请阅读 [NOTICE.md](NOTICE.md)。

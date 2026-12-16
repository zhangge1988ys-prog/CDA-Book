# 属性数据分析

新疆财经大学 张戈、王芝皓 编著

本仓库收录《属性数据分析》前六章的配套 R 实验。各章使用教学模拟数据，给出可运行的代码、计算结果和解释。

## [在线阅读 · GitHub Pages](https://zhangge1988ys-prog.github.io/CDA-Book/)

| 章节 | 案例与方法 |
| --- | --- |
| [第一章　分类响应与比例推断](https://zhangge1988ys-prog.github.io/CDA-Book/ch-introduction.html) | 校园借阅调查，比例区间、假设检验与 Beta 后验 |
| [第二章　列联表分析](https://zhangge1988ys-prog.github.io/CDA-Book/ch-contingency.html) | 按期归还记录，独立性检验、精确推断与分层分析 |
| [第三章　广义线性模型](https://zhangge1988ys-prog.github.io/CDA-Book/ch-glm.html) | 优惠券核销与车险赔案，二项回归、泊松回归与过度离散 |
| [第四章　Logistic 回归模型](https://zhangge1988ys-prog.github.io/CDA-Book/ch-logistic.html) | 会员续费，优势比、概率预测、ROC 曲线与 AUC |
| [第五章　Logistic 回归模型的构建与应用](https://zhangge1988ys-prog.github.io/CDA-Book/ch-model-building.html) | 服装退货，模型选择、影响诊断、跨期验证与完全分离 |
| [第六章　多分类与有序 Logistic 回归模型](https://zhangge1988ys-prog.github.io/CDA-Book/ch-multicategory.html) | 取货方式与满意度，基准类别模型、累计 logit 和比例优势假设 |

## 复现实验

下载 [bookdown 实验包](https://github.com/zhangge1988ys-prog/CDA-Book/raw/refs/heads/main/bookdown.zip) 并解压。各章的 `.Rmd` 文件可以分别运行，按所选章节的代码顺序执行即可。表格排版使用 `knitr`，第六章用到 R 推荐包 `nnet` 和 `MASS`。

如需重新构建网页，请先准备好 Pandoc 和 `bookdown`，在解压后的 `bookdown` 目录中运行以下命令。

```r
bookdown::render_book("index.Rmd", "bookdown::gitbook")
```

GitHub Actions 将实验包中的 `bookdown/_book` 目录发布到 GitHub Pages。

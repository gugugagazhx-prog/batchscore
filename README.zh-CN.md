# BatchScore：蒙特卡洛批次结果合并工具

**按仿真历史数汇总，而不是把各批次的均值直接平均。**

例如，一批跑了 100 条历史、计分为 0；另一批跑了 900 条、计分为 180。直接平均两批的结果会得到 **0.10**，按总分除以总历史数则是 **0.18**。BatchScore 把这个合并步骤做成可重复运行的命令：检查重复批次，按单位分组，并可导出带输入指纹和批次编号的 JSON。只需 Python 3.10+，无需额外依赖。

[英文文档](README.md) · [示例数据](examples/batches.csv) · [MIT 许可证](LICENSE)

解压后，在文件夹里打开 PowerShell，已有 Python 3.10+ 时运行：

```powershell
py batchscore.py examples/batches.csv
py batchscore.py examples/batches.csv --format json
py -m unittest discover -s tests -v
```

示例是合成数据，两批基线合计 180 个事件、1000 条历史，每条历史 0.18。零计分允许，漏填会报错。同一条件和计分项的重复批次会被拦截，不同单位分组、不混算。JSON 结果列出输入文件指纹和批次编号，方便回查。

用自己的结果前，参照示例整理为六列：批次、条件、计分项、单位、历史数、原始总和。TOPAS 3.7 使用相匹配的 Sum 和 Histories，不是 Mean 和 Count_In_Bin。这个版本不直接读取 TOPAS 原始文件，也不输出统计误差。不要把相同种子或重叠作业重复计入。仓库不包含实验数据、所内参数或任何学籍文件。

如果 BatchScore 帮你省下了手工合并结果的时间，欢迎点个 Star，也欢迎提交可复现的问题或小样例。

# 江城三国志｜武汉三国文化遗址数字叙事网络

以城址为线索、以政府档案与地方文史资料为依据，交互探索武汉汉水入江口两岸的三国文化空间记忆。

- **项目类型**：数字人文 / 历史地理 / 文化遗产数字叙事
- **课程选题**：第 7 项“武汉三国文化遗址的数字化叙事网络”
- **版本**：静态前端 MVP
- **在线体验**：仓库改名并启用 GitHub Pages 后，预期地址为 https://shengxianxian.github.io/jiangcheng-sanguozhi/

## 功能
1. 城址空间关系示意图：夏口城、江夏城（鲁山城）、却月城。
2. 城址类别筛选与详情卡片。
3. 历史时间轴与人物—地点关系网络。
4. 多视角解说卡：城址、名称、空间三个视角。
5. 资料来源、史料层级与研究边界说明。

## 本地运行
本项目使用原生 HTML、CSS 和 JavaScript，无需安装依赖或配置 API 密钥。

```bash
git clone https://github.com/shengxianxian/jiangcheng-sanguozhi.git
cd jiangcheng-sanguozhi
python -m http.server 8000
```

浏览器访问 http://localhost:8000，也可直接打开 index.html。

## GitHub Pages
仓库改名后，在 Settings → Pages 中允许 GitHub Actions 发布。仓库内的 .github/workflows/pages.yml 会在 main 分支更新时自动部署。首次发布需确认 Actions 运行成功。

## 技术栈
HTML5、CSS3、原生 JavaScript、SVG、GitHub Actions、GitHub Pages。无数据库、无第三方运行时依赖、无在线大模型 API。

## 资料来源
- 武昌区档案馆《历史沿革》：https://www.wuchang.gov.cn/zjwc/wcgk/lsyg/202005/t20200520_1324542.html
- 汉阳区档案馆《历史沿革》：https://www.hanyang.gov.cn/mlhy/lsyg/202405/t20240524_2406673.shtml
- 《武汉备要·武汉古城》：https://zhongguodiqing.cn/dqwh/dqwh_zszg/202109/t20210908_5358148.shtml
- 《武汉文史资料》2023年第11期相关研究：https://www.whzx.gov.cn/zxzl/wsl/whwszl/202312/P020240123571845853720.pdf

## 史料使用原则
对不同来源关于筑城者、年代和城址方位的差异保留限定语。古汉水河道与现代水系不同，页面地图仅表达区域性关系，不代表精确 GIS 测绘或历史行军路线。解说卡由本地预设模板生成，不代表在线大语言模型实时输出。

## 开源许可
原创代码采用 MIT License。引用资料的权利归原发布机构或作者所有。


## 页面预览

![江城三国志首页预览](docs/home-preview.svg)

系统架构图： [docs/architecture.svg](docs/architecture.svg)。完整页面截图已随课程提交 Word 文档与项目源码压缩包提供。

## 团队信息

团队成员与建议分工见 [docs/TEAM.md](docs/TEAM.md)。最终提交前请由全体成员核对实际贡献比例。

## 最终提交检查

请按 [docs/SUBMISSION_CHECKLIST.md](docs/SUBMISSION_CHECKLIST.md) 完成仓库改名、Pages 发布设置和地址核验。

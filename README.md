# 我的网站看板

个人网站与智能分析工具的统一入口。

## 已收录网站

- [Hermes 研究工作台](https://124.221.239.74/) · 每日研究工作台与研究日报
- [Hermes 期货研究](https://124.221.239.74/futures/) · Hermes 期货研究日报与复盘专栏
- [期货信号看板](http://110.42.220.207:8000/#bu2610) · 期货行情与交易信号
- [期货强度 · 市场工作台](http://110.42.220.207:18765/) · QSD 强度指标实时排行榜
- [期研 · 观点库](https://121.199.171.145/dashboards) · 公司内部期货研究观点库
- [纳斯达克排行榜](http://110.42.235.192:8081/) · 纳斯达克个股涨跌与强度排行
- [黑天鹅分析引擎](https://wanghahaniu.github.io/blackswan/) · [查看源码](https://github.com/wanghahaniu/blackswan)
- [事实核查引擎](https://wanghahaniu.github.io/factcheck/) · [查看源码](https://github.com/wanghahaniu/factcheck)
- [K线行情智能归因与宏观推演系统](https://wanghahaniu.github.io/kline-attribution-site/) · [查看源码](https://github.com/wanghahaniu/kline-attribution-site)

## 本地预览

```bash
python -m http.server 8000
```

然后打开 <http://localhost:8000/>。

## GitHub Pages 部署

本项目为纯静态单页，无需构建步骤。将 `main` 分支根目录作为 GitHub Pages 来源，入口文件为 `index.html`。

后续新增网站时，直接编辑 `index.html` 中的 `projects` 配置数组即可。

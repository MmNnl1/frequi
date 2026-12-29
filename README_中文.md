# AI量化交易终端 · 前端

浏览器里看K线、持仓、收益，启停机器人的网页界面。

> 基于开源项目 [FreqUI](https://github.com/freqtrade/frequi) 二次整理，遵循 **GPL-3.0**，`LICENSE` 必须保留。我们的改动：中文标题与品牌文案。前端本身不下单，必须连后端机器人（freqtrade 仓库）运行。

## 怎么跑

```bash
git clone https://github.com/MmNnl1/frequi.git
cd frequi
pnpm install
pnpm dev        # 开发模式，浏览器打开提示的本地地址
# 或 pnpm build 后把 dist 交给后端/静态服务器托管
```

打开页面后登录：填后端地址（默认 `http://127.0.0.1:8080`）和后端配置 `api_server` 里的用户名密码。

## 注意

- 先模拟盘（dry-run）看懂界面和策略，再考虑真钱。
- 登录密码是后端配置里自己设的，不要用默认密码对外开放端口。
- 风险提醒和API获取教程见后端仓库 `README_中文.md`。

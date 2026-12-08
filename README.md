# csbook-site

《计算机科学全书》（Bits to Qubits）App 的落地页，发布在 https://teancum.me/csbook-site/ 。`/` 是中文，`/en/` 是英文，打开时按系统语言自动跳，顶栏和页脚可以手动切。

这里的文件由 App 仓库里的 `tools/landing.py` 生成：数字、目录、实验分组和颜色都从 App 的内容和代码里读，
图标和手机截图从 App 的图标集和 `AppStore/screenshots/raw/` 压缩而来。改页面请改生成脚本，重新生成后在这里提交；不要直接手改 `index.html`。

网站放在子路径下，页面里的链接和图片都是相对路径，没有 `CNAME`。

脚本顶部的开关：`LIVE = False` 时按钮显示「即将上架 App Store」；填了 `BETA_URL`（TestFlight 公开链接）按钮变成「加入公测」；
上架后填 `APP_ID`、把 `LIVE` 改成 `True` 重新生成，按钮就链到 App Store。

支持页、隐私政策、使用条款在 https://teancum.me/csbook-support/ 。

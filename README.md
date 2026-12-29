# boston-apiao.github.io

波士顿阿漂 · 绿卡数据工具的首页和说明页。

- `index.html` 首页（四个工具的入口）
- `method.html` 数据和方法
- `about.html` 关于
- `privacy.html` 免责声明和隐私
- `site.css` 这几页共用的样式
- `perm-timeline/` PERM 进度估算（数据写在 index.html 里的 MONTHLY 和 DOL）
- `perm-employer/` 公司 PERM 记录（index.html + data.json，data.json 是劳工部披露数据按公司汇总的结果）
- `guangzhou-visa/` 广州领馆每月签发（数据写在 index.html 里的 RAW）
- `eb2-eb3/` EB-2 和 EB-3 对比（index.html 里 DATA:BEGIN 到 DATA:END 之间的数据，取自两个排队工具最新一期的库存和 BULLETIN；HIST 是每期排期表的 Final Action Date。每月更新排队工具后要同步更新这里，并在 HIST 末尾加一行）
- `case-inquiry/` 找议员催案（ZIP 对应州的表写在 index.html 里的 RANGES、EXC、MULTI，来源是人口普查局 2020 ZCTA–County 对应表）

另外四个工具在各自的仓库里（eb1-china-queue、eb2-china-queue、eb3-china-queue、niw-eb1-profile），自动挂在这个站点的同名路径下。

每月更新工具数据后，把 `index.html` 底部 `SITE_DATA` 里的日期一起改掉。

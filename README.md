# day-timezone

天时区展示：在浏览器里同时查看全球主要时区的当前日期与时间。

页面按卡片网格列出各地时间，每秒刷新。时间由浏览器 `Intl` 按 IANA 时区标识计算，因此会跟随该时区的夏令时。

## 功能

- 同时展示多个时区的当地日期与时间
- 开关控制是否显示日期、秒、UTC 偏移
- 点击时区标识或 UTC 偏移即可复制到剪贴板
- 窄屏下卡片自动改为单列

## 技术栈

- [Vue 3](https://vuejs.org/)
- [Vite](https://vite.dev/)
- [Element Plus](https://element-plus.org/)

## 开始使用

需要 Node.js 18 及以上。

```bash
npm install
npm run dev
```

开发服务器默认地址为 `http://localhost:5173`。

```bash
npm run build    # 产出静态文件到 dist/
npm run preview  # 本地预览构建结果
```

## 时区列表

数据写在 `src/components/TimezoneGrid.vue` 的 `rawTimezones` 中。每条记录包含 IANA 标识、地区简称、中文名称和 UTC 偏移标签。

| 标识 | 地区 | UTC 偏移 |
| --- | --- | --- |
| `Asia/Shanghai` | 中国 | UTC+08:00 |
| `Pacific/Honolulu` | 美国-夏威夷 | UTC-10:00 |
| `America/Adak` | 美国-埃达克 | UTC-09:00 |
| `America/Juneau` | 美国-阿拉斯加 | UTC-08:00 |
| `America/Los_Angeles` | 美国-洛杉矶 | UTC-07:00 |
| `America/Chicago` | 美国-芝加哥 | UTC-06:00 |
| `America/Mexico_City` | 墨西哥 | UTC-05:00 |
| `America/Toronto` | 加拿大 | UTC-04:00 |
| `America/Sao_Paulo` | 巴西 | UTC-02:00 |
| `America/Nuuk` | 丹麦-格陵兰 | UTC-02:00 |
| `Atlantic/Cape_Verde` | 佛得角 | UTC-01:00 |
| `Europe/London` | 英国 | UTC+00:00 |
| `Europe/Berlin` | 德国 | UTC+01:00 |
| `Africa/Johannesburg` | 南非 | UTC+02:00 |
| `Europe/Moscow` | 俄罗斯 | UTC+03:00 |
| `Asia/Dubai` | 阿联酋 | UTC+04:00 |
| `Asia/Karachi` | 巴基斯坦 | UTC+05:00 |
| `Asia/Dhaka` | 孟加拉国 | UTC+06:00 |
| `Asia/Bangkok` | 泰国 | UTC+07:00 |
| `Asia/Hong_Kong` | 中国香港 | UTC+08:00 |
| `Asia/Tokyo` | 日本 | UTC+09:00 |
| `Pacific/Port_Moresby` | 巴布亚新几内亚 | UTC+10:00 |
| `Australia/Sydney` | 澳大利亚 | UTC+11:00 |
| `Pacific/Nauru` | 瑙鲁 | UTC+12:00 |
| `Pacific/Auckland` | 新西兰 | UTC+12:00 |

卡片上的时钟按 IANA 标识实时计算。UTC 偏移是数据里的固定标签，用于展示和复制，不参与计时。

增加一个时区时，在 `rawTimezones` 追加一条即可：

```js
{ identifier: 'Europe/Paris', countryShort: 'FR', countryFull: '法国', utcOffset: 'UTC+01:00' }
```

`identifier` 需为浏览器支持的 [IANA 时区名](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)。

## 目录

```
day-timezone/
├── index.html
├── vite.config.js
├── src/
│   ├── main.js                      # 应用入口，注册 Element Plus
│   ├── App.vue                      # 页头与布局
│   ├── style.css
│   └── components/
│       └── TimezoneGrid.vue        # 时区数据、刷新与卡片
└── package.json
```

## 许可

[GNU GPL v3](LICENSE)

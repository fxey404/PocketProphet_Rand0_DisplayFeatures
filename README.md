# Rand/0 Pocket Prophet — Custom Display Tools

A small collection of independent, browser-based tools for the **MindReset Rand/0 Pocket Prophet**.

Each HTML page creates a 200 × 200 image and sends it to the Rand/0 over your local Wi-Fi using the device's Display Mode. You do not need to install a separate desktop application or run a server.

> This is a personal community project, not an official MindReset application.

## What's included

| Tool | File | What it does |
|---|---|---|
| **TXT Reader V15** | `TXT-Reader-V15.html` | Reads local TXT books, lays them out for the 200 × 200 screen, remembers reading progress, and supports built-in or uploaded fonts. |
| **Gold & Silver Display V9** | `Gold-Silver-Display-V9.html` | Displays gold (Au99.99) and silver (Ag T+D) prices, percentage changes, and update time. |
| **Stock Price Display V1** | `Stock-Price-Display-V1.html` | Displays two configurable stock quotes, percentage changes, and update time. |

**TXT Reader V15 is the current reader version.** The older V12 file has been removed from the main project to avoid confusion.

## Quick start

1. Connect your computer and Rand/0 to the **same Wi-Fi network**.
2. Put the Rand/0 into **Display Mode** and find the device's local IP address.
3. Open the HTML file for the tool you want to use in a modern desktop browser. Chrome or Edge is recommended.
4. Enter the Rand/0 IP address in the page's **Rand/0 IP** field. Enter only the IP address, for example `192.168.1.123` — do not add `http://`, `ws://`, or a path.
5. Click **Connect Rand/0**. Keep the device in Display Mode while using the tool.

The pages connect to the device automatically through these WebSocket endpoints:

- TXT Reader: `ws://<device-ip>/display/bw` (black and white)
- Gold/Silver and Stock displays: `ws://<device-ip>/display/gray4` (four-level grayscale)

## 1. TXT Reader V15

**File:** `TXT-Reader-V15.html`

- Open a local `.txt` file. The reader tries UTF-8 first and falls back to GBK.
- Adjust font size (20–28 px), choose a built-in font, or enable bold text.
- Upload custom fonts in TTF, OTF, WOFF, or WOFF2 format.
- Automatically paginates the text to fit the 200 × 200 display.
- Jump directly to a page or reset the current book's saved progress.
- Remembers reading progress and reader settings in your browser.
- Saves uploaded custom fonts in the browser's IndexedDB storage.

**Rand/0 buttons**

- **Up:** previous page
- **Down:** next page

Reading progress and settings are stored in the browser profile on your computer. Use the same browser and the same book file to resume reliably. Changing the font or font size triggers repagination while attempting to preserve your approximate reading position.

## 2. Gold & Silver Display V9

**File:** `Gold-Silver-Display-V9.html`

- Shows **Gold Au99.99** and **Silver Ag T+D**.
- Displays the price in CNY per gram, the percentage change, and the last update time.
- Lets you customize the labels and optionally add a background image.
- Refresh intervals: 10 seconds, 30 seconds, 1 minute, or 3 minutes.
- Uses the Eastmoney quote API, so an internet connection is required.

**Rand/0 buttons**

- **Up:** show gold
- **Down:** show silver

## 3. Stock Price Display V1

**File:** `Stock-Price-Display-V1.html`

- Displays two stocks that you choose by entering their stock codes.
- Includes example codes: `300059.SZ` and `600519.SS`.
- Supports optional custom names and a background image.
- Shows the current price, percentage change, and update time.
- Refresh intervals: 30 seconds or 1 minute.
- Uses the Eastmoney quote API, so an internet connection is required.

**Rand/0 buttons**

- **Up:** show Stock 1
- **Down:** show Stock 2

## Notes and troubleshooting

- **Connection failed:** Check that the Rand/0 is still in Display Mode, both devices are on the same Wi-Fi network, and the IP address is correct.
- **Market data is missing:** Check your internet connection. The market tools depend on the Eastmoney quote service, which may occasionally be unavailable or change its API.
- **Custom fonts or reading progress are missing:** These are saved in the browser's local storage. Clearing browser data, switching browsers, or using a different computer can remove or make them unavailable.
- The TXT Reader processes the selected book in your browser and sends rendered page data to the Rand/0 over your local network. It does not include a cloud book-upload service.
- Market-data tools make requests to Eastmoney. Quote availability and update timing depend on that service.

---

## 中文说明

这是一个为 **MindReset Rand/0 口袋先知**制作的个人浏览器工具集合。电脑和设备连接同一个 Wi-Fi 后，打开对应的 HTML 文件，输入设备 IP 并点击 **Connect Rand/0**，即可把生成的画面发送到墨水屏。

- **TXT Reader V15：** TXT 阅读器，支持 UTF-8/GBK 自动识别、字体大小调整、内置字体和自定义字体、自动分页、跳页，以及本地阅读进度保存。设备上键向上是上一页，向下是下一页。
- **Gold & Silver Display V9：** 显示 Au99.99 黄金和 Ag T+D 白银价格、涨跌幅和更新时间；支持自定义名称、背景图片和刷新间隔。设备上键向上选择黄金，向下选择白银。
- **Stock Price Display V1：** 显示两只自选股票的价格、涨跌幅和更新时间；支持自定义股票代码、名称、背景图片和刷新间隔。设备上键向上选择股票 1，向下选择股票 2。

TXT 阅读器使用黑白显示接口；行情页面使用四级灰度接口。行情数据来自东方财富，需要电脑保持联网。本项目为独立个人项目，并非 MindReset 官方软件。

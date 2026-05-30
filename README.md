# google-ip-geo-corrector

写一个自动提交 IP 纠正数据的程序，支持 cron 正则表达式定时执行。运行时不需要调用浏览器。因为每个 Google 账号在一个月只能提交 1个 IP纠正数据，我有多个 IP 需要纠正，所以需要支持多组 Google 账号同时执行。

我用下面的 Chrome 插件配置好 cookies.txt 后，在 yaml 配置文件中配置好每个 cookies.txt 和 IP 的关联，程序定时读取并且执行。如果是 IPv6 ，则要将 IPv6 展开成完整的 IPv6 格式再提交。

https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc?hl=en

下面是要提交 IP 纠正数据的链接

https://support.google.com/websearch/workflow/9308722?hl=en

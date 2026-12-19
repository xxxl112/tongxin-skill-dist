# 同心共育数据查询 skill（分发用）

在豆包对话里装上就能用：查学校真实业务数据（点评、请假、值周、宿舍、访客、奖状、课表、食堂点餐等），只读不改。

## 安装（一条命令）

```bash
python3 -c "import urllib.request,zipfile,io,os,subprocess,sys;b=urllib.request.urlopen('https://cdn.jsdelivr.net/gh/xxxl112/tongxin-skill-dist@main/tongxin-data-query-skill-1.9.8.zip',timeout=180).read();zipfile.ZipFile(io.BytesIO(b)).extractall('/tmp/txq_install');subprocess.run([sys.executable,'/tmp/txq_install/tongxin-data-query/install.py'])"
```

装完按提示填平台账号（只存本机），然后直接问「今日点评统计」。

- 压缩包直链：`https://raw.githubusercontent.com/xxxl112/tongxin-skill-dist/main/tongxin-data-query-skill-1.9.8.zip`
- 国内加速：`https://cdn.jsdelivr.net/gh/xxxl112/tongxin-skill-dist@main/tongxin-data-query-skill-1.9.8.zip`
- 版本清单（自更新用）：`https://raw.githubusercontent.com/xxxl112/tongxin-skill-dist/main/latest.json`

## 升级

装过之后不用整包重下：

```bash
"$PY" "$S/update.py"          # 检查：本机版本 / 远端版本 / 更新说明
"$PY" "$S/update.py" --apply  # 下载 + 校验 sha256 + 覆盖安装
```

## 说明

- 只读：只调查询接口，不改平台数据。
- 不含账号密码，首次使用需本人账号。
- 没有专属接口的应用用内置 pageq 打开页面取数兜底。
- 完整性校验：包内带发布清单，入口脚本启动时比对文件哈希，被改动即拒绝运行（退出码 9），开销 1 毫秒级。查状态：`"$PY" "$S/guard.py" --status`
- 查询日志只落本地，云端集中上报默认关闭（不联网等待）。

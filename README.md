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

---

# 同心共育操作问答 skill（tongxin-howto）

问「某个功能怎么用、在哪进、有哪些功能页、步骤是什么」（如“怎么去点评”“怎么查询课表”）。自带脱敏语料，离线检索，不联网、不需要大模型；本机若装了知识库版，会自动交给它答得更全。

## 安装（一条命令）

```bash
python3 -c "import urllib.request,zipfile,io,os,subprocess,sys;b=urllib.request.urlopen('https://cdn.jsdelivr.net/gh/xxxl112/tongxin-skill-dist@main/tongxin-howto-skill-1.0.5.zip',timeout=180).read();zipfile.ZipFile(io.BytesIO(b)).extractall('/tmp/txh_install');subprocess.run([sys.executable,'/tmp/txh_install/tongxin-howto/install.py'])"
```

装完直接问「怎么去点评」。

- 压缩包直链：`https://raw.githubusercontent.com/xxxl112/tongxin-skill-dist/main/tongxin-howto-skill-1.0.5.zip`
- 国内加速：`https://cdn.jsdelivr.net/gh/xxxl112/tongxin-skill-dist@main/tongxin-howto-skill-1.0.5.zip`
- 版本清单（自更新用）：`https://raw.githubusercontent.com/xxxl112/tongxin-skill-dist/main/latest-howto.json`

## 升级

```bash
python3 <技能目录>/scripts/update.py           # 检查
python3 <技能目录>/scripts/update.py --apply   # 下载 + 校验 sha256 + 覆盖安装
```

升级会保留你在 `references/知识库/` 里自己追加的语料。

## 自己补语料

在 `references/知识库/` 新建 md，按「**问法**／**结论**／**去哪核实**」写，下次检索即可命中：

```bash
python3 <技能目录>/scripts/howto.py "你新加的问题"
```

## 说明

- 只读语料检索，不操作系统、不改数据。
- 语料为脱敏快照：不含内层路由、账号、密码。
- 命中不了会说没命中，不编；权限、卡号位数、接口对接这类需研发/产品确认。

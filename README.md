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
python3 -c "import urllib.request,zipfile,io,os,subprocess,sys;b=urllib.request.urlopen('https://cdn.jsdelivr.net/gh/xxxl112/tongxin-skill-dist@main/tongxin-howto-skill-1.0.7.zip',timeout=180).read();zipfile.ZipFile(io.BytesIO(b)).extractall('/tmp/txh_install');subprocess.run([sys.executable,'/tmp/txh_install/tongxin-howto/install.py'])"
```

装完直接问「怎么去点评」。

- 压缩包直链：`https://raw.githubusercontent.com/xxxl112/tongxin-skill-dist/main/tongxin-howto-skill-1.0.7.zip`
- 国内加速：`https://cdn.jsdelivr.net/gh/xxxl112/tongxin-skill-dist@main/tongxin-howto-skill-1.0.7.zip`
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

---

## 在豆包（AI 软件）里怎么用

### 一次装好（3 步）
1. 先打开豆包桌面端并登录，进过一次「办公 / 工作模式」——这会让技能目录 `.../agent_mode/workspace/.user_skills` 存在。
2. 打开「终端」（macOS：聚焦搜索输入 Terminal），粘贴安装命令（见上面「安装（一条命令）」），回车。看到 `已安装到 ...` 就是成功。
3. 重启豆包（或新开一个对话）。技能列表里会出现 `tongxin-howto`。

### 装完怎么问
- 直接在对话框里说人话：`怎么去点评`、`课表在哪看`、`宿舍点评怎么操作`、`值周管理怎么加流动红旗`。
- 想指定技能：`用 tongxin-howto 技能查一下补办校徽的流程`。
- 问得越具体越准：带上应用名或功能页名（「宿舍点评」比「点评」准）。

### 不想跑命令，手动装
1. 下载 `tongxin-howto-skill-1.0.7.zip`，双击解压，得到一个 `tongxin-howto` 文件夹；
2. 把这个文件夹拖进技能目录：
   - macOS：`~/Library/Application Support/Doubao/Default/.doubao/agent_mode/workspace/.user_skills`
   - 该目录不存在的，先打开豆包进一次「办公 / 工作模式」再找；
3. 重启豆包。

### 没有 AI 软件也能用
装完就是一目录，命令行直接问：

```bash
python3 ~/Library/Application\ Support/Doubao/Default/.doubao/agent_mode/workspace/.user_skills/tongxin-howto/scripts/howto.py "怎么查询课表"
```

### Windows
脚本是纯 Python，能跑；但安装器默认按 macOS/Linux 找技能目录，Windows 装的时候要自己指定：

```bash
python install.py --dest "C:\Users\你的用户名\AppData\Roaming\Doubao\.doubao\agent_mode\workspace\.user_skills"
```

定时自动更新在 Windows 上不自动挂（会打印一条计划任务命令，可自行添加）。

---

## 直接把这段话发给 AI，让它替你装

> 帮我装一个豆包技能 `tongxin-howto`：
> 1）下载 `https://cdn.jsdelivr.net/gh/xxxl112/tongxin-skill-dist@main/tongxin-howto-skill-1.0.7.zip` 到临时目录并解压；
> 2）运行解压出来的 `tongxin-howto/install.py`（macOS 用 `python3`，Windows 用 `python` 或 `py`）；
> 3）装完把安装路径告诉我，并运行 `scripts/howto.py "怎么去点评"` 验证能答；
> 4）如果提示找不到技能目录，先帮我打开豆包进一次「办公 / 工作模式」，再重试。

Windows 若自动找目录失败，加参数：`--dest "%APPDATA%\Doubao\.doubao\agent_mode\workspace\.user_skills"`。

## Windows 下的两条差异
- 技能目录在 `%APPDATA%\Doubao\.doubao\agent_mode\workspace\.user_skills`（安装器已自动识别）；
- 定时自动更新不挂系统服务，会打印一条计划任务命令，可自行加到「任务计划程序」。

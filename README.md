<h1 align="center"><img src="docs/brand/banner.png" width="100%" alt="DragonMoji — Your stickers, in your AI chats."></h1>

<p align="center"><strong>v0.7.0 Beta　·　Python 3.10+　·　MCP stdio</strong></p>

[English](README.en.md) · [安装与配置](INSTALL.md) · [开发指南](CONTRIBUTING.md) · [更新记录](CHANGELOG.md)

让 AI 助手从本地图库里挑一张合适的表情。DragonMoji 提供标准 MCP 服务和 Codex 表情面板，自带白龙娘表情包，支持按情绪、拼音或格式搜索。

## 白龙娘表情包 · 23 个

安装后即可使用 **17 张 PNG 和 6 张动态 GIF**。试试搜索「抱抱」「训练中」或「显存爆了」。想换成自己的表情，可以在支持面板的 Codex 客户端中导入。

<table>
<tr>
<th align="left">贴贴</th>
<td align="center"><img src="plugins/dragonmoji/assets/15_hug.png" width="104" alt="抱抱"><br>抱抱</td>
<td align="center"><img src="plugins/dragonmoji/assets/10_love.png" width="104" alt="喜欢"><br>喜欢</td>
<td align="center"><img src="plugins/dragonmoji/assets/6_blink.gif" width="104" alt="眨眼"><br>眨眼 · GIF</td>
<td align="center"><img src="plugins/dragonmoji/assets/8_wink.png" width="104" alt="Wink"><br>Wink</td>
<td align="center"><img src="plugins/dragonmoji/assets/16_hide.png" width="104" alt="躲起来"><br>躲起来</td>
</tr>
<tr>
<th align="left">开心</th>
<td align="center"><img src="plugins/dragonmoji/assets/1_joy.png" width="104" alt="开心"><br>开心</td>
<td align="center"><img src="plugins/dragonmoji/assets/1_joy.gif" width="104" alt="开心"><br>开心 · GIF</td>
<td align="center"><img src="plugins/dragonmoji/assets/14_thumb.png" width="104" alt="点赞"><br>点赞</td>
<td colspan="2"></td>
</tr>
<tr>
<th align="left">傲娇</th>
<td align="center"><img src="plugins/dragonmoji/assets/2_angry.png" width="104" alt="生气"><br>生气</td>
<td align="center"><img src="plugins/dragonmoji/assets/5_hmph.png" width="104" alt="哼"><br>哼</td>
<td align="center"><img src="plugins/dragonmoji/assets/2_hmph.gif" width="104" alt="哼哼"><br>哼哼 · GIF</td>
<td align="center"><img src="plugins/dragonmoji/assets/6_smug.png" width="104" alt="得意"><br>得意</td>
<td colspan="1"></td>
</tr>
<tr>
<th align="left">疑惑</th>
<td align="center"><img src="plugins/dragonmoji/assets/4_what.png" width="104" alt="疑惑"><br>疑惑</td>
<td align="center"><img src="plugins/dragonmoji/assets/3_what.gif" width="104" alt="什么"><br>什么 · GIF</td>
<td align="center"><img src="plugins/dragonmoji/assets/7_deadpan.png" width="104" alt="无语"><br>无语</td>
<td colspan="2"></td>
</tr>
<tr>
<th align="left">委屈</th>
<td align="center"><img src="plugins/dragonmoji/assets/3_cry.png" width="104" alt="呜呜呜"><br>呜呜呜</td>
<td align="center"><img src="plugins/dragonmoji/assets/11_dizzy.png" width="104" alt="晕晕"><br>晕晕</td>
<td colspan="3"></td>
</tr>
<tr>
<th align="left">日常</th>
<td align="center"><img src="plugins/dragonmoji/assets/9_sleepy.png" width="104" alt="困困"><br>困困</td>
<td align="center"><img src="plugins/dragonmoji/assets/13_wave.png" width="104" alt="挥手"><br>挥手</td>
<td colspan="3"></td>
</tr>
<tr>
<th align="left">科研</th>
<td align="center"><img src="plugins/dragonmoji/assets/12_focus.png" width="104" alt="专注"><br>专注</td>
<td align="center"><img src="plugins/dragonmoji/assets/17_train.png" width="104" alt="训练中"><br>训练中</td>
<td align="center"><img src="plugins/dragonmoji/assets/4_think.gif" width="104" alt="思考中"><br>思考中 · GIF</td>
<td align="center"><img src="plugins/dragonmoji/assets/5_oom.gif" width="104" alt="显存爆了"><br>显存爆了 · GIF</td>
<td colspan="1"></td>
</tr>
</table>

[查看整套表情总览](docs/stickers.png)

## 先试一张

使用 Python 3.10 或更新版本，在项目根目录执行以下命令。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install .
.\.venv\Scripts\dragonmoji.exe doctor
.\.venv\Scripts\dragonmoji.exe config
```

将输出中的服务条目合并到可信 MCP 客户端，重启服务后试试这句话。

> 用 dragonmoji_search 搜索「抱抱」，再用 dragonmoji_render 展示第一张原图。

图片能否直接显示取决于客户端。macOS、Linux 和 Codex 用户请看[安装指南](INSTALL.md)。

## 如何选择接入方式

| 接入方式 | 提供的能力 |
| --- | --- |
| 默认 stdio MCP | 按名称、标签、拼音或格式检索，返回图片，列出与读取资源 |
| Codex 模式 | 支持面板的宿主可导入、编辑、收藏、分类、替换图片和恢复回收站内容 |
| Codex 源码插件 | 保留 server.py 入口和可选的提示词钩子，需在本机生成配置 |

## 数据与隐私

图片与 SQLite 数据保存在本机。接入的客户端可以读取图库，Codex 管理工具还可修改数据。图片或本机路径可能进入聊天记录。请只接入可信客户端，先用独立图库试用。

默认数据目录与早期个人版分开。若已设置 DRAGONMOJI_DATA_DIR，请检查其值，或显式指定新的 --data-dir。

[MIT 许可证](LICENSE) · [示例素材及依赖说明](THIRD_PARTY_NOTICES.md)

---

<p align="center"><img src="docs/brand/logo.png" width="80" alt="DragonMoji"><br><a href="docs/brand/mascot.png">白龙娘原图</a> · <a href="docs/brand/logo.png">Logo</a></p>

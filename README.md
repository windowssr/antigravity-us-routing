# Antigravity 美国线路分流

把 Antigravity 相关服务固定到美国节点，其余流量继续走日本节点。这里保存了本次使用的 iKuuu 规则，以及采用同一份域名清单的 Clash/Mihomo 配置。

本仓库只提供分流配置。需要自备可用的美国、日本节点，并保持代理客户端运行。

## 文件

- [域名清单](rules/antigravity-domains.txt)：维护入口，当前共 9 个服务域名。
- [iKuuu：Antigravity-US](configs/ikuuu/Antigravity-US.txt)：粘贴到美国规则组。
- [iKuuu：Default-JP](configs/ikuuu/Default-JP.txt)：粘贴到日本默认规则组。
- [Clash：合并片段](configs/clash/merge.yaml)：已有配置时使用。
- [Clash：完整示例](configs/clash/config.example.yaml)：接入自己的节点后使用。
- [Clash：域名规则集](rules/antigravity-us.yaml)：两个 Clash 配置共用的规则文件。

## iKuuu 使用方法

本次在 macOS、iKuuuVPN 0.17.5、Antigravity 2.37.0 上配置。

1. 打开「我的 → 插件市场」，安装官方的「自定义代理规则」。
2. 在「已安装」中打开该插件设置，创建 `Antigravity-US` 规则组。编辑分组，通过「批量输入」粘贴 `configs/ikuuu/Antigravity-US.txt` 的内容。
3. 再创建 `Default-JP` 规则组，导入 `configs/ikuuu/Default-JP.txt`。
4. 保持 `Antigravity-US` 在 `Default-JP` 前面，并让「自定义代理规则」插件排在其他通用分流插件前面。本次它位于「基础路由」之后。
5. 回到主页，选择「规则」模式，保留 TUN 开启。
6. 在「服务器」页面，分别给 `Antigravity-US` 选择美国节点，给 `Default-JP` 选择日本节点。

本次使用的是美国 Y01 / IEPL 和日本 Y07 / IEPL。美国 Y01 在客户端中标记为 1.5 倍流量；实际倍率以你的服务商为准。

`Default-JP` 中的 TCP、UDP 规则会接住前面没有匹配到的普通流量。因此，放在它之后的其他网站分流规则通常不会再命中。这是为了保留原来统一走日本的行为。客户端已有的本地网络、DNS 等特殊处理仍由客户端管理。

本次 iKuuu 的规则编辑器拒绝了 `PROCESS-PATH` 类型，所以采用服务域名匹配。

## Clash / Mihomo 使用方法

Clash 版按 Mihomo（Clash.Meta）配置语法编写，适用于使用该核心的客户端。未验证旧版 Clash 核心的兼容性。

### 已经有节点和配置

1. 把 `rules/antigravity-us.yaml` 复制到 **Mihomo 核心工作目录**下的 `rules/antigravity-us.yaml`。配置中的相对路径以核心工作目录为准。
2. 参考 `configs/clash/merge.yaml`，把两个分组和 `rule-providers` 条目合并到现有对应字段。将 `YOUR_US_NODE_NAME`、`YOUR_JP_NODE_NAME` 替换为配置中真实存在的节点名称。
3. 把其中两条 `rules` 放在其他通用规则前面。已有的回环、局域网、公司内网例外可继续保留在最前面。日本兜底规则之后的规则不会命中。
4. 在客户端启用「规则」模式和 TUN，确认两个分组选择正确。

合并片段不能作为完整配置直接导入；不要在同一个 YAML 中重复定义多个顶层 `rules` 或 `proxy-groups` 字段。订阅自动更新可能覆盖直接编辑的内容，有覆写或合并功能的客户端应通过该功能保留修改。

### 从完整示例开始

1. 将 `configs/clash/config.example.yaml` 复制为自己的本地配置，例如 `config.local.yaml`。
2. 将仓库中的规则集复制到核心工作目录下的 `rules/antigravity-us.yaml`。
3. 在核心工作目录下准备 `providers/nodes.local.yaml`。这是你自己的节点文件，顶层需要是 `proxies:` 列表；已有完整 Clash 配置时，取其中的节点列表即可。仓库不包含节点凭据或订阅地址。
4. 加载本地配置，在 `Antigravity-US` 中选择美国节点，在 `Default-JP` 中选择日本节点。两个分组最初为 `REJECT`，选好实际节点后才开始转发。
5. 如果节点没有出现在分组中，检查节点名称是否包含美国 / US / USA、日本 / JP / Japan 等标记，或按实际名称修改配置中的 `filter`。

完整示例包含 TUN 和 DNS 设置，需要客户端具有相应权限。它没有复制公司 VPN 的路由例外；有公司内网需求时，应以现有配置为基础合并规则。

这两个 Clash 文件共用同一份域名规则集；日本兜底使用 `MATCH,Default-JP`。

## 生效范围

- 按域名匹配的 Antigravity 相关请求走美国，其余被接管的普通流量走日本。
- 这是服务域名分流。其他软件访问相同域名，也会命中美国规则；Antigravity 内置浏览器打开普通网站仍走默认线路。
- 服务端看到的是对应节点的出口 IP。配置不会修改设备的 GPS、系统地区或时区。
- 「全局」模式会跳过这套规则，统一使用全局选定的节点。
- 域名清单来自本次安装版本和本机日志中出现的服务地址，包含开发环境端点。它不是 Google 承诺保持不变的完整域名清单；应用更新后可能需要补充。

## 验证记录

2026-12-02 在本机 iKuuu 配置上完成了以下检查：

- 临时将出口检测地址加入美国分组，检测返回 `US`，随后删除这条临时规则。
- 普通网站的出口检测返回 `JP`。
- Antigravity 能启动并显示模型列表；没有发送测试对话。

Clash 版由同一份清单整理，已做规则一致性与 YAML 语法检查，未在本机切换到 Clash 进行实际联网测试。API 根路径返回 404 只能说明 HTTP 服务可达，不能据此判断模型推理成功。

## 更新规则

修改 `rules/antigravity-domains.txt`，然后生成各客户端的规则副本：

```sh
python3 scripts/sync_rules.py
python3 scripts/sync_rules.py --check
```

脚本仅使用 Python 标准库。生成后需要将更新后的规则重新导入客户端，或复制到核心工作目录；Git 推送不会自动修改正在运行的代理配置。

真实节点、订阅地址和本地配置请留在本机。`.gitignore` 已排除 `*.local.yaml`、`*.local.yml`、`*.local.json`、`providers/` 和 `private/`。

## 配置参考

- [Mihomo 路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 手动选择分组](https://wiki.metacubex.one/config/proxy-groups/select/)
- [Mihomo 代理集合](https://wiki.metacubex.one/config/proxy-providers/)
- [Mihomo TUN](https://wiki.metacubex.one/config/inbound/tun/)

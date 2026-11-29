# scoop-esphas

[![Tests](https://github.com/esphas/scoop-esphas/actions/workflows/ci.yml/badge.svg)](https://github.com/esphas/scoop-esphas/actions/workflows/ci.yml) [![Excavator](https://github.com/esphas/scoop-esphas/actions/workflows/excavator.yml/badge.svg)](https://github.com/esphas/scoop-esphas/actions/workflows/excavator.yml)

个人自用的 [Scoop](https://scoop.sh) Bucket，用于收纳常用小工具并在多台 Windows 设备间统一安装与同步更新。

## 使用方式

添加 Bucket 并安装应用：

```pwsh
scoop bucket add esphas https://github.com/esphas/scoop-esphas
scoop install esphas/<app-name>
```

更新已安装应用：

```pwsh
scoop update
scoop update <app-name>
```

## 收录清单

<!-- 在此维护已收录的应用列表 -->

| 应用名称 | 说明 |
| --- | --- |
| `antigravity-proxy` | [Google Antigravity 代理启动器与快捷方式管理工具](https://github.com/esphas/kokodayo/tree/main/tools/antigravity-proxy) |

## 维护命令

新增或修改 `bucket/<app-name>.json` 后，可在仓库根目录执行以下命令进行校验：

```pwsh
# 格式化所有清单 JSON
.\bin\formatjson.ps1

# 检查并自动更新版本（指定单个应用或全部）
.\bin\checkver.ps1 <app-name> -u

# 校验下载链接与哈希
.\bin\checkurls.ps1 <app-name>
.\bin\checkhashes.ps1 <app-name>

# 运行 Bucket 测试套件
.\bin\test.ps1
```

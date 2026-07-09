# surfboard使用手册

> 来源：<https://help.huacloud.dev/surfboard>  
> 本手册根据 FlowerCloud 的 Surfboard 配置说明整理，适用于使用 Surfboard 客户端导入订阅、选择节点并启动代理的基础流程。

## 目录

1. 准备工作
2. 获取 Surfboard 订阅地址
3. 在 Surfboard 中导入订阅
4. 确认导入成功
5. 选择节点
6. 启动代理
7. 常见检查点

## 1. 准备工作

开始前，请先准备好以下内容：

- 已购买并开通的 FlowerCloud 服务。
- 可登录的 FlowerCloud 账号。
- 已安装的 Surfboard 客户端。
- 稳定的网络环境。

如果还没有安装 Surfboard 客户端，可以从原文中的下载入口进入：

- [点击此处下载](https://help.huacloud.dev/surfboard/%E7%82%B9%E5%87%BB%E6%AD%A4%E5%A4%84%E4%B8%8B%E8%BD%BD)

## 2. 获取 Surfboard 订阅地址

打开 FlowerCloud 官网并登录账号：

- [FlowerCloud 用户中心](https://api-flowercloud.com/clientarea.php)

登录后，在服务列表中找到你已经购买的服务，点击进入对应的产品管理页面。

![FlowerCloud 产品管理页面](imgs/01-product-management.png)

在产品管理页面中，找到 Surfboard 订阅区域，点击图中的复制按钮，复制 Surfboard 订阅地址。

![复制 Surfboard 订阅地址](imgs/02-copy-surfboard-subscription.png)

> 注意：订阅地址通常等同于你的节点配置入口，请不要随意公开或转发给他人。

## 3. 在 Surfboard 中导入订阅

打开 Surfboard 客户端，进入订阅导入相关入口。

![打开 Surfboard 导入入口](imgs/03-open-surfboard-import-menu.png)

在导入方式中选择通过订阅导入节点信息。

![选择订阅导入](imgs/04-select-subscription-import.png)

进入导入页面后，准备粘贴刚才复制的 Surfboard 订阅地址。

![进入导入页面](imgs/05-start-import.png)

将 Surfboard 订阅地址粘贴到输入框中，然后点击导入按钮。

![粘贴订阅地址并导入](imgs/06-paste-subscription-url.png)

## 4. 确认导入成功

导入完成后，Surfboard 会显示相关订阅或节点信息。看到这些信息后，即表示订阅已经成功导入。

![Surfboard 导入成功](imgs/07-import-success.png)

如果导入后没有显示节点，请优先检查：

- 订阅地址是否完整复制。
- FlowerCloud 服务是否处于有效状态。
- 当前网络是否可以正常访问订阅地址。
- Surfboard 是否有网络访问权限。

## 5. 选择节点

订阅导入成功后，进入节点列表，根据需要选择一个可用节点。

![选择节点](imgs/08-select-node.png)

建议优先选择延迟较低、状态正常的节点。如果某个节点无法连接，可以切换到其他节点再次尝试。

## 6. 启动代理

选择节点后，返回 Surfboard 主界面，启动代理开关。

![启动代理](imgs/09-start-proxy.png)

启动后，即可开始通过 Surfboard 使用已导入的节点配置。

## 7. 常见检查点

### 导入失败

确认订阅地址没有缺失字符，尤其是复制时不要多复制空格或少复制末尾内容。

### 没有节点

确认 FlowerCloud 服务仍然有效，并重新复制 Surfboard 订阅地址后再导入一次。

### 无法联网

确认已经选择节点并启动代理。如果仍然无法访问网络，可以切换节点，或关闭 Surfboard 后重新打开。

### 速度不稳定

更换其他节点进行测试。不同节点的速度会受线路、地区、拥塞情况影响。

## 快速流程

```text
登录 FlowerCloud
  -> 进入已购买服务的产品管理页面
  -> 复制 Surfboard 订阅地址
  -> 打开 Surfboard
  -> 选择订阅导入
  -> 粘贴订阅地址并导入
  -> 选择节点
  -> 启动代理
```

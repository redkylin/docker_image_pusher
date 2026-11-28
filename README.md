# Docker Images Pusher
修改image.txt文件
nginx
#支持私库
k8s.gcr.io/kube-state-metrics/kube-state-metrics:v2.0.0
xhofe/alist:latest
#支持指定架构
--platform=linux/arm64 xiaoyaliu/alist

action执行完成以后
1 $ docker login --username=red_kylin crpi-bj5tl41uvp47zeev.cn-qingdao.personal.cr.aliyuncs.com
用于登录的用户名为阿里云账号全名，密码为开通服务时设置的密码。

您可以在访问凭证页面修改凭证密码。

2. 从Registry中拉取镜像
$ docker pull crpi-bj5tl41uvp47zeev.cn-qingdao.personal.cr.aliyuncs.com/mastershf/nginx:[镜像版本号]
使用Github Action将国外的Docker镜像转存到阿里云私有仓库，供国内服务器使用，免费易用<br>
- 支持DockerHub, gcr.io, k8s.io, ghcr.io等任意仓库<br>
- 支持最大40GB的大型镜像<br>
- 使用阿里云的官方线路，速度快<br>

视频教程：https://www.bilibili.com/video/BV1Zn4y19743/

作者：**[技术爬爬虾](https://github.com/tech-shrimp/me)**<br>
B站，抖音，Youtube全网同名，转载请注明作者<br>

## 使用方式
####crpi-bj5tl41uvp47zeev.cn-qingdao.personal.cr.aliyuncs.com/mastershf/

### 配置阿里云
登录阿里云容器镜像服务<br>
https://cr.console.aliyun.com/<br>
启用个人实例，创建一个命名空间（**ALIYUN_NAME_SPACE**）
![](/doc/命名空间.png)

访问凭证–>获取环境变量<br>
用户名（**ALIYUN_REGISTRY_USER**)<br>
密码（**ALIYUN_REGISTRY_PASSWORD**)<br>
仓库地址（**ALIYUN_REGISTRY**）<br>

![](/doc/用户名密码.png)


### Fork本项目
Fork本项目<br>
#### 启动Action
进入您自己的项目，点击Action，启用Github Action功能<br>
#### 配置环境变量
进入Settings->Secret and variables->Actions->New Repository secret
![](doc/配置环境变量.png)
将上一步的**四个值**<br>
ALIYUN_NAME_SPACE,ALIYUN_REGISTRY_USER，ALIYUN_REGISTRY_PASSWORD，ALIYUN_REGISTRY<br>
配置成环境变量

### 添加镜像
打开images.txt文件，添加你想要的镜像 
可以加tag，也可以不用(默认latest)<br>
可添加 --platform=xxxxx 的参数指定镜像架构<br>
可使用 k8s.gcr.io/kube-state-metrics/kube-state-metrics 格式指定私库<br>
可使用 #开头作为注释<br>
![](doc/images.png)
文件提交后，自动进入Github Action构建

### 使用镜像
回到阿里云，镜像仓库，点击任意镜像，可查看镜像状态。(可以改成公开，拉取镜像免登录)
![](doc/开始使用.png)

在国内服务器pull镜像, 例如：<br>
```
docker pull registry.cn-hangzhou.aliyuncs.com/shrimp-images/alpine
```
registry.cn-hangzhou.aliyuncs.com 即 ALIYUN_REGISTRY(阿里云仓库地址)<br>
shrimp-images 即 ALIYUN_NAME_SPACE(阿里云命名空间)<br>
alpine 即 阿里云中显示的镜像名<br>

### 多架构
需要在images.txt中用 --platform=xxxxx手动指定镜像架构
指定后的架构会以前缀的形式放在镜像名字前面
![](doc/多架构.png)

### 镜像重名
程序自动判断是否存在名称相同, 但是属于不同命名空间的情况。
如果存在，会把命名空间作为前缀加在镜像名称前。
例如:
```
xhofe/alist
xiaoyaliu/alist
```
![](doc/镜像重名.png)

### 定时执行
修改/.github/workflows/docker.yaml文件
添加 schedule即可定时执行(此处cron使用UTC时区)
![](doc/定时执行.png)

---

## 实测排障记录（2026-11 n8n 转存）

**结论：本 fork 的 workflow 已改为「`docker pull` → `docker save` → `skopeo copy docker-archive`」方案**，以解决 OCI zstd 层问题。

### 关键坑（踩过的雷，供后续复用）

1. **新版 n8n（2.x）用 OCI zstd 压缩层**（前几层 `application/vnd.oci.image.layer.v1.tar+zstd`）
   - 阿里云个人仓库**不支持 zstd 层**，直接 `docker push` / `skopeo copy --format v2s2` 都报 `blob type invalid`
   - **解决**：`docker pull`（解压 zstd）→ `docker save`（强制 gzip 层）→ `skopeo copy docker-archive:...` 到阿里云
   - 症状：日志 `error from registry: blob type invalid` 或 `uploading layer chunked: unknown: blob type invalid`

2. **GitHub runner 磁盘不足**（`no space left on device`）
   - `easimon/maximize-build-space` 会把 `/var/lib/docker` 重挂到小 LVM 卷，大镜像放不下
   - **解决**：**移除 `maximize-build-space` 步骤**（默认根分区 87GB 可用足够）

3. **buildx setup 步骤多余**：纯 `docker login/pull/tag/push` 转存**不需要** `docker/setup-buildx-action`，且该步骤在 runner 上易失败，**直接移除**

4. **GitHub secret 更新 API**：字段名必须是 **`encrypted_value`**（不是 `value`），且值需用 **repo public key + PyNaCl `crypto_box_seal`** 加密，否则 422 `encrypted_value wasn't supplied`

5. **阿里云访问凭证失效**：`docker login` 报 `unauthorized: authentication required` → 到阿里云控制台「访问凭证」重置密码，本地 `docker login` + GitHub secret 都更新

6. **转存后清理**（约定）：每次转存完成后清空 `images.txt`（注释形式保留），阿里云上测试镜像与正式镜像共享层、不占额外空间，删除需控制台或 AccessKey

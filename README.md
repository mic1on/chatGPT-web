> ## ⚠️ 本项目已停止维护
>
> **最后更新：2023 年 4 月。本项目不再维护，不再接受功能请求、Issue 和 Pull Request。**
>
> 这是一个 2023 年初的 ChatGPT 私有化部署实验项目，仅作历史存档保留。它面向的是 `gpt-3.5-turbo` 刚发布那个时代的 OpenAI API，放到今天已经不能按原样使用：
>
> - **默认模型已下线。** 默认配置用的是 `text-davinci-003`，这类 completions 模型已被 OpenAI 下线，克隆下来直接跑是跑不通的；仓库里只有 `gpt-3.5-turbo` 那条调用链还有参考价值。
> - **余额显示已失效。** 页面顶部的「当前余额」依赖 `dashboard/billing/credit_grants` 接口，该接口已被 OpenAI 调整，基本取不到数据。
> - **前端传 Key 的方式不再安全。** 项目没有任何鉴权，API Key 由浏览器端输入、存在 localStorage、随请求头直传后端。当年这么做是为了让 Key 不写进前端代码，但以今天的标准，把 Key 交给浏览器页面保管是不安全的。**请不要再把本项目部署到公网。**
>
> 为什么停：OpenAI 的 API 已经演进到完全不同的形态，而这个项目的前端直传 Key 架构也已经不符合现在的安全要求。与其留一个「看起来还能用」的仓库误导后来的人，不如把状态写清楚。
>
> 如果你只是想看看 FastAPI + Vue3 怎么串一个对话界面，代码仍然可以读。如果你要一个能真正用的 ChatGPT 前端，请改用仍在维护的项目。
>
> 感谢这 688 个 star 和 240 次 fork，也感谢所有提过 issue 和 PR 的朋友。
>
> **Unmaintained.** Last updated April 2023. This is an archived 2023 experiment for self-hosting a ChatGPT UI on FastAPI + Vue 3, built for the `gpt-3.5-turbo`-era API. The default models have been retired by OpenAI, the billing endpoint no longer works, and passing an API key from the browser is no longer considered safe — do not deploy this publicly. Issues and PRs are not accepted.

## ChatGPT-WEB

![](https://miclon-job.oss-cn-hangzhou.aliyuncs.com/img/20230306213958.png)

注意：图中的余额指的是`chatgpt`中`API_KEY`的余额。

本项目为`chatgpt`私有化部署，基于`fastapi` `vue3` `chatgpt api`实现。



- [笔者案例 - 我用AI帮我完成了单子](https://52caiji.com/posts/other/developer-use-openai.html)

## 更新日志：
03-04：支持代理，环境变量`HTTPS_PROXY`，如`HTTPS_PROXY=http://127.0.0.1:7890`，如果不需要代理，可以不设置。

03-02：支持 `gpt-3.5-turbo` 模型

02-20：支持了API的**连续对话**

02-15：前端可以自定义 `API_KEY` ，优先级大于后端自定义的 `API_KEY` 。


## 快速开始

### 1. docker 部署
作者已经将 `chatgpt` 打包成镜像，可以直接使用 `docker` 部署。

```bash
docker run --name chatgpt -d -p 8000:8000 -e API_KEY=sk-xxxx miclon/chatgpt:latest
```

docker-compose 部署

```bash
version: '3'

services:
  chatgpt:
    image: miclon/chatgpt:latest
    container_name: chatgpt
    ports:
      - "8000:8000"
    environment:
      # 填写你的 API_KEY
      - API_KEY=sk-xxxxxx
      # 填写API请求代理地址
      - HTTPS_PROXY=http://192.168.1.17:7890
```

代理相关问题移步： [PROXY.md](PROXY.md)

### 2. 本地部署

- 拉取项目，安装依赖

```bash
cd web
pnpm install
pnpm run build
```

```bash
cp -r web/dist api/dist
cd api
pip install -r requirements.txt
```

- 启动项目


```bash
# 启动前端
cd web
pnpm run dev
```

```bash
# 启动后端
cd api
python app.py
```

## 如果你不想动手

笔者自建了微信公众号：**代码领悟**，您关注后即可直接与AI对话。

公众号搭建chatGPT搭建流程图：

![](https://miclon-job.oss-cn-hangzhou.aliyuncs.com/img/20230210220109.png)


## 答疑

- 为什么需要`API_KEY`？

`API_KEY`是`chatgpt`的API密钥，通过API_KEY方可调用官方接口，您可以在[chatgpt](https://platform.openai.com/account/api-keys)官网申请。`API_KEY`通常是`sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`这种形式。

- 我想修改项目中版权信息，如何修改？

如果你不懂前端，你可以直接fork项目，替换前端字符串然后提交自己仓库，然后会自动docker构建。但是有个前提，你需要在github actions中配置`DOCKER_USERNAME`和`DOCKER_PASSWORD`，这两个变量是你的docker账号和密码。

- 为什么要内置后端？

前端其实可以直接通过`axios`请求`chatgpt`官方接口，但是为了数据安全，如果前端调用那就会暴露自己的`API_KEY`，所以笔者将前端和后端分离，前端只负责展示，后端负责调用`chatgpt`官方接口。

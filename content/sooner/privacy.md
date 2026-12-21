---
title: 趁鲜隐私政策 / Sooner Privacy Policy
description: 趁鲜隐私政策：本机数据、Apple 健康、条码查询、可选 AI、反馈与服务商保留。Sooner privacy policy: local data, Apple Health, barcode lookup, optional AI, feedback, and provider retention.
lang: en
---

# *趁鲜 / Sooner* <span lang="zh-CN">隐私政策</span> / <span lang="en">Privacy Policy</span>

<span lang="zh-CN">更新与生效日期：2026年12月21日</span> / <span lang="en">Updated and effective: December 21, 2026</span>

<nav aria-label="语言 / Language">
  <a href="#zh" lang="zh-CN">中文</a>
  <a href="#en" lang="en">English</a>
</nav>

<section id="zh" lang="zh-CN" aria-labelledby="zh-title">
<h2 id="zh-title">趁鲜隐私政策</h2>

简单说：趁鲜不需要账号。食物清单、营养成分、饮食偏好、对话历史和记录都保存在手机上；可选的 Apple 健康数据只在本机估算热量目标，用完即弃；条码查询会联网；只有你同意使用 AI 时，照片或提问所需的内容才会交给 AI 服务。你主动发送的反馈也会上传。下面分别说明这些数据去哪里、用来做什么，以及怎样停止发送或清除。

### 适用范围

本政策说明趁鲜 iPhone App（英文名 Sooner，包括 TestFlight 测试版）及其相关服务如何处理信息。有些功能只在部分版本里有。本隐私网页本身使用的服务另列在下方。

### 保存在手机上的数据

食物名字、份数、存放位置、到期日、照片、历史记录、记住的条码和名称、保存的营养成分与配料表（含致敏原）、饮食与厨房偏好（目标、每日热量和营养素目标、用餐人数、过敏项、忌口、厨具、烹饪风格）、已确认的个人记忆，以及「问趁鲜」的对话历史，都保存在 App 的本机数据库中。文字识别（含包装背面营养表与配料表识别）、食物分类、条码识别和每日热量目标计算在手机上完成。把食物标为「吃完」或「扔掉」会留下本机历史记录，不等于删除它。

趁鲜没有账号或 App 自己的云同步。若你使用 iCloud 设备备份或电脑备份，App 数据可能随系统备份保存；这些备份我们看不到。

### 相机、提醒与 Apple 健康

相机用于录入食物、识别条码、到期日以及包装背面的营养成分表和配料表。App 在你打开相机时请求权限；不允许相机也可以打字添加或手动填写。到期提醒在手机上生成，不经过我们的服务器；你可以拒绝通知或在 iOS 设置中关闭。

Apple 健康权限是可选且只读的，只在你在「热量目标估算」中主动点击导入时请求。经你授权后，App 仅在本机读取生理性别、出生日期（用于换算年龄）、身高、体重以及过去 7 天的活动能量，用来按 Mifflin-St Jeor 公式在手机上估算每日热量和营养素目标。原始的 Apple 健康读数、身高、体重、年龄、生理性别与 BMI 在关闭估算页后立即丢弃，不会写入本机数据库，也不会发送给任何服务器或 AI。只有你选择应用的每日目标整数（热量、蛋白质、碳水、脂肪）和饮食目标会保存在本机的饮食与厨房偏好中。

App 不请求定位、通讯录或麦克风权限，也不会把拍摄的照片自动存入系统相册。

### 条码查询

查询商品名时，App 把条码数字发送给我们的服务器，不附上食物清单。查询手机上没有记住的条码时，还会附上下方「设备验证与每日次数」所说的设备验证；服务器据此按设备统计每天查询了几个新条码，但不记录是哪些条码。服务器先查缓存，未命中时查询极速数据（阿里云市场）取得商品名称和品牌；未命中时再查询 Open Food Facts，除商品名称和品牌外，如该公开库收录了营养成分、配料表或致敏原信息也会一并返回。我们发给这两家服务的查询内容只有条码数字，不包含你的照片或清单。

服务器缓存条码对应的名称、品牌以及来自 Open Food Facts 的公开营养和配料信息：查到结果的缓存有效期为 180 天，查不到的为 14 天；过期后再次查询会重新获取结果。过期不代表记录已经删除，目前没有为这类缓存设置自动删除期限。这些缓存不与某个人或设备关联。网络请求本身也会产生 IP 地址等连接信息，见下方服务商说明。[Open Food Facts 隐私政策](https://world.openfoodfacts.org/privacy)。

### 你选择使用的 AI

「用 AI」默认关闭，App 会先征求同意，同一张同意页说明照片、问题、当前对话历史、食物清单与偏好会怎样发送。你可以选择「先不用」，或随时在 App 设置中关闭；关闭后首页不显示「问趁鲜」，也不再发送新的 AI 请求。不使用 AI 不影响手动添加和手机上的识别。如果你在旧版本里只同意过发送照片，或只同意过旧版「问趁鲜」说明，第一次使用「问趁鲜」时会再征求一次同意。

开着「用 AI」时，你拍摄并提交的照片（包括小票，以及在营养编辑页主动点击「用 AI 重读」时提交的背面营养表/配料表照片）会发给 AI 识别；这次拍摄中扫到的条码数字和对应名称也会作为提示一起发送，名称可能来自手机上记住的名称，不一定出现在照片里。每次使用「问趁鲜」，会发送问题、当前对话之前的问答（单段对话最多 24 轮，且续聊时会重发该对话开始时记录的食物清单与偏好以及后续变化）、你当前的食物清单（最多 200 项，而不只是问题提到的食物，包括名字、份数、存放位置、到期日、日期是否待确认，以及已保存的营养成分、配料表和致敏原）、你保存的饮食与厨房偏好及已确认的个人记忆，以及手机上的当前日期时间，用来理解上下文和回答。「用 AI」关闭时，照片只在手机上识别，不会发出。照片和「问趁鲜」每天各有次数，分开计算，一样用完不影响另一样；「每天」按北京时间算。每问一次，上述提问内容都会先发到我们的服务器，再由它转给 AI；服务器不保存这些内容，回答只显示在你的手机上（对话记录仅保存在本机）。如果某一次被告知次数已用完，这一次的照片或问题已经到了我们的服务器，但不会再转给 AI。App 一旦得知当天次数用完（包括用掉最后一次时），到北京时间当天 24 点前不再发出这一类内容：照片改在手机上识别，「问趁鲜」要过了北京时间 24 点才能再问。识别或回答太慢时，我们的服务器会把同一份照片或问题再发一次给同一家 AI 服务，最多一次，用先回来的结果。AI 没有及时回复时，App 会改在手机上识别，但已经发出的照片仍可能由相关服务处理。

AI 照片发送前缩到最长边 1024 像素并重新压成 JPEG，不保留照片中的拍摄地点等元数据；图片里直接可见的信息仍会一起发送，拍的时候避开不想给人看的东西。

这些内容经过我们由 AirBuild 托管的服务器、AirBuild 的 AI 转发服务 AirRouter、OpenRouter，再交给托管在 Google Cloud 的 Google Vertex AI 上的模型处理（当前照片与标签识别使用 Gemini 模型，「问趁鲜」默认使用托管在 Google Vertex AI 上的 DeepSeek V4.1 Flash，服务端也可切换回同一平台上的 Gemini 模型），不会改走其他通道；不是手机直接发给 Google Cloud。设备标识不会随 AI 内容发给 Google Cloud。

我们的服务器不会把这些照片、条码提示、问题、对话历史、食物清单、营养成分与配料表、偏好与记忆和回答写入服务器数据库，也不主动记录内容日志。这不代表经由的服务商完全不留存；托管平台可能处理请求和错误日志。服务商的处理范围与规则见下一节。

### AI 服务商的处理与保留

AirBuild、OpenRouter 和 Google Cloud 按各自条款处理转交的数据。AirBuild 会记录每次 AI 调用的用量和费用；内容怎样保留，以 AirBuild 的隐私政策为准。[AirBuild 隐私政策](https://air.build/privacy/)。

OpenRouter 的说明是默认不保存提示和回答，但可选日志设置和安全处理会影响保留；被标为疑似儿童性虐待内容的信息可能为人工审核、报告或法律要求保留。它还记录用量、延迟等请求信息。[OpenRouter 隐私政策](https://openrouter.ai/privacy)；[数据处理说明](https://openrouter.ai/docs/guides/privacy/data-collection)。

OpenRouter 对 Google Vertex AI 的说明是不用于训练，但安全检查标记的提示可能为防滥用保留最多 90 天。Google 也说明，模型缓存可能保留至 24 小时，部分模型支持把派生缓存写入存储。所以 Google 那边不是完全不留。[OpenRouter 的服务商规则](https://openrouter.ai/docs/guides/privacy/provider-logging)；[Google 安全保留说明](https://openrouter.ai/docs/guides/features/zdr)；[Google 数据治理说明](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance)。

### 设备验证与每日次数

使用 AI，或查询手机上没有记住的条码时，App 使用 Apple 的 App Attest 验证请求来自真正的趁鲜和真实设备，防止重复请求及滥用，并计算每天的使用次数。AI 和条码查询共用设备验证密钥，首次使用其中一项时生成；密钥失效时可能重新生成。它的编号不是手机序列号，重新安装会更换。请求还带有一次性校验码和 Apple 签名。

服务器保存密钥编号、公钥、校验计数器、运行环境和创建时间等验证记录。连续 90 天没有使用的设备密钥及相关记录会被自动删除；服务器每天检查一次，所以实际删除最多可能比满 90 天晚一天左右。按天统计的次数记录会自动清理两天前及更早的记录。停止使用后，验证记录要到上述期限才会删除；若想提前删除，请用下方邮箱联系我们，我们会说明可处理的范围。只凭邮箱地址，我们通常找不到对应的设备记录。

### 你主动发送的反馈

只有在 App 设置中点「发送」时，反馈才会交给 AirBuild 的 AirFeedback 保存，供开发者处理问题。反馈包括你写的文字、自己选择的图片（最多 4 张）、App 版本、机型、系统版本、语言和地区。图片会重新压缩，不附带原照片的拍摄地点等元数据。

发送反馈时，支持的手机还会向 AirFeedback 发一份设备验证，用来确认反馈来自真的趁鲜 App。它带一个这次安装用的编号，不是手机序列号，也和 AI、查条码用的那个不同；重装后会换，失效时也可能换新的。拿不到验证时，反馈照样能发出。App 不自动附上食物清单或联系方式，但文字和图片里可能有你自行提供的个人信息。发送前请检查，不要提供密码、验证码或不想分享的内容。若你通过邮件联系，我们也会收到你主动发送的邮件地址和正文。

目前没有设定反馈的自动删除期限。想删除某条反馈，请发邮件到 [i@xingbest.fun](mailto:i@xingbest.fun)，提供大概发送时间和足以定位该条反馈的内容；我们会联系平台尽力处理，但不能保证平台一定能删除或承诺完成时间。

### 服务商、权限与清除

提供上述功能时，AirBuild 处理托管、AI 转发和反馈；OpenRouter 与 Google Cloud（Google Vertex AI）处理 AI 内容；极速数据和 Open Food Facts 处理条码查询；Apple 的 App Attest 用于验证 App 和设备。网络连接会向接收方暴露 IP 地址等技术信息。托管平台可能处理请求网址、时间及错误等日志；我们的 App 服务器代码不主动读取或保存 IP 地址。服务可能在你所在国家或地区以外处理信息。

App 没有另接广告、使用分析、崩溃上报或购买上报服务。Apple 根据你自己的设置处理 App Store、TestFlight 和系统诊断信息，这是 Apple 的渠道，不是 App 另加的上报。[Apple 隐私政策](https://www.apple.com/legal/privacy/)；[TestFlight 隐私说明](https://www.apple.com/legal/privacy/data/en/test-flight/)。

你可以在 App 设置中关闭「用 AI」、不再发送反馈，并在 iOS 设置或「健康」App 中撤回相机、通知和 Apple 健康权限。撤回后不再进行依赖该同意的新操作，不会撤回已经发给服务商的数据。你可以在 App 内逐条删除食物、营养记录、饮食记忆或「问趁鲜」对话；卸载 App 会移除本机的全部 App 数据，已有系统备份由你的备份设置控制。App 内目前没有一键清空全部数据的功能，也没有需要注销的账号。

### 本隐私网页

本网页托管在 Cloudflare，沿用 zaxh.org 的 [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/) 网页访问量及性能统计。打开网页时，这些服务会处理网络请求，包括 IP 地址、浏览器和所请求页面等技术信息。本网页不会读取趁鲜 App 内的食物清单。

### 更新与联系

本政策变更时会更新此页日期。隐私问题，以及访问、更正或删除信息的请求，请联系 [i@xingbest.fun](mailto:i@xingbest.fun)。我们会核实请求和可定位的信息，说明可处理的范围；本机资料由你控制，服务商已保留的信息还受其规则和法律要求约束。不要发来密码或其他敏感信息。

</section>

<section id="en" lang="en" aria-labelledby="en-title">
<h2 id="en-title">Sooner Privacy Policy</h2>

In short: Sooner does not require an account. Your food list, nutrition facts, Diet & Kitchen preferences, chat threads, and history stay on your phone. Optional Apple Health readings are used strictly on device to estimate calorie targets and are discarded right away. Barcode lookup uses the internet. Photos or information needed for a question go to AI services only when you consent to using AI. Feedback you choose to send is also uploaded. This policy explains where that information goes, why it is used, and how to stop sending or remove it.

### Scope

This policy describes how the Sooner iPhone app (趁鲜 in Chinese, including TestFlight builds) and its related services handle information. Some features are only in some versions. The services used by this privacy webpage are described separately below.

### Data on your phone

Food names, quantities, storage locations, expiry dates, photos, history, remembered barcodes and names, saved nutrition facts and ingredient lists (including allergens), Diet & Kitchen preferences (dietary goal, daily calorie and macro targets, household size, allergies, dislikes, kitchen appliances, and cooking styles), confirmed personal notes, and Ask Sooner chat threads are stored in the app's local database. Text recognition (including back-of-pack nutrition label and ingredient OCR), food classification, barcode recognition, and local calorie target calculation run on your phone. Marking food as eaten or thrown away keeps a local history entry; it does not delete that entry.

Sooner has no account or app-operated cloud sync. If you use iCloud device backups or computer backups, app data may be included in those system backups. We can't see those backups.

### Camera, reminders, and Apple Health

The camera is used to add food and read barcodes, dates, and back-of-pack nutrition tables and ingredient lists. The app asks for camera access when you open the camera. You can add food by typing or enter nutrition facts manually if you decline. Expiry reminders are generated on your phone, not sent through our server. You can decline notifications or turn them off in iOS Settings.

Apple Health access is optional and read-only, requested only when you tap Import from Apple Health inside the local Calorie Target Calculator. With your permission, the app reads biological sex, date of birth (to calculate age), height, weight, and active energy over the past 7 days strictly on your phone to estimate daily calorie and macro targets using the Mifflin-St Jeor equation. Raw Apple Health readings, height, weight, age, biological sex, and BMI are discarded as soon as the sheet closes and are never saved to the app's local database or sent to any server or AI. Only the daily target integers (calories, protein, carbs, fat) and dietary goal that you choose to apply are saved locally in Diet & Kitchen preferences.

The app does not request location, contacts, or microphone access, and does not automatically save photos to your system photo library.

### Barcode lookup

To look up a product name, the app sends the barcode number to our server without your food list. For a barcode not remembered on your phone, the request also carries the device verification described under "Device verification and daily limits" below; the server uses it to count how many new barcodes each device looks up per day, but does not record which barcodes. The server checks its cache, then queries 极速数据 (Jisu Data, through Alibaba Cloud Marketplace) for the product name and brand and, when that misses, Open Food Facts for the product name, brand, and any available public nutrition facts, ingredient lists, and allergen tags. The query content we send to these two services is only the barcode number, not your photos or food list.

The server caches barcode-to-name, brand, and any Open Food Facts public nutrition and ingredient results. Successful lookup results are reused for up to 180 days, and unsuccessful results for 14 days. After that, a new lookup fetches a fresh result. Expiry does not delete the stored entry; these cache records currently have no automatic deletion period. They are not linked to a person or device. Network connections also expose technical information such as IP addresses, as explained below. [Open Food Facts Privacy Policy](https://world.openfoodfacts.org/privacy).

### AI you choose to use

Use AI is off by default, and the app asks for your consent first. One consent screen explains how photos, questions, current chat history, your food list, and saved preferences are sent. You can choose Not Now, or turn it off at any time in the app's settings. Turning it off hides Ask Sooner on the home screen and stops new AI requests. You can still add food manually and use on-device recognition. If you consented only to sending photos or to an earlier Ask Sooner notice in a previous version, the app asks again before you first use Ask Sooner.

With Use AI on, photos you take and submit — including receipts, and back-of-pack nutrition or ingredient photos when you tap Re-read with AI — are sent to AI to read. Barcode numbers scanned during the session and their names are sent with them as hints; names may come from names remembered on your phone and may not appear in the photo. Each Ask Sooner question sends your question, earlier messages in the current chat (up to 24 user turns per chat, including the food list and preferences captured when that chat started plus later changes), your current food list (up to 200 items), not only foods mentioned in the question, including names, quantities, storage locations, expiry dates, whether dates need confirmation, and any saved nutrition facts, ingredient lists, and allergens, your saved Diet & Kitchen preferences and confirmed personal notes, and the current date and time on your phone. When Use AI is off, photos are read on your phone only and are not sent. Photos and Ask Sooner each have their own daily limit, counted separately, so running out of one doesn't affect the other. Days are counted in Beijing time. Each question and its context first go to our server, and the server passes them on to AI. The server doesn't save this content, and the answer is shown only on your phone (chat threads are stored locally on your device only). If a request is told the limit has run out, that photo or question has already reached our server, but it isn't passed on to AI. Once the app learns today's limit is used up (including when the last use is spent), it stops sending that kind of content until midnight Beijing time: photos are read on your phone, and Ask Sooner can be used again after midnight Beijing time. If AI is slow to respond, our server sends the same photos or question once more to the same AI service, at most once, and uses whichever result comes back first. If AI does not answer in time, the app reads them on your phone, but photos already sent may still be processed by the services involved.

Before upload, AI photos are resized to a maximum dimension of 1024 pixels and re-encoded as JPEG without metadata such as the capture location. Information visible in the image is still sent. Keep anything you don't want to share out of the shot.

This content passes through our AirBuild-hosted server, AirBuild's AirRouter AI relay, and OpenRouter before reaching models hosted on Google Cloud's Google Vertex AI — currently Gemini models for photo and label reading, and DeepSeek V4.1 Flash (with Gemini as a server-configured fallback on the same platform) for Ask Sooner. Requests are not routed to any other provider. It is not sent directly from your phone to Google Cloud. The device ID is not sent to Google Cloud with AI content.

Our server does not save these photos, barcode hints, questions, chat history, food lists, nutrition facts, preferences, personal notes, or answers in a server-side database or actively record content logs. This does not mean every service in the chain retains nothing; hosting infrastructure may process request and error logs. The next section describes the providers' rules.

### AI providers and retention

AirBuild, OpenRouter, and Google Cloud process forwarded data under their respective terms. AirBuild records usage and cost for each AI call; how it keeps content is governed by AirBuild's Privacy Policy. [AirBuild Privacy Policy](https://air.build/privacy/).

OpenRouter states that it does not store prompts and responses by default, but optional logging settings and safety processing affect retention. Content flagged as potential child sexual abuse material may be retained for human review, reporting, or legal requirements. OpenRouter also records request information such as usage and latency. [OpenRouter Privacy Policy](https://openrouter.ai/privacy); [data collection](https://openrouter.ai/docs/guides/privacy/data-collection).

For Google Vertex AI, OpenRouter states that data is not used for training, but prompts flagged by safety checks may be retained for up to 90 days to prevent abuse. Google also describes model caching for up to 24 hours, including durable storage of derived cache data on supported models. So Google may keep some data for a limited time. [OpenRouter provider policies](https://openrouter.ai/docs/guides/privacy/provider-logging); [Google safety retention](https://openrouter.ai/docs/guides/features/zdr); [Google data governance](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance).

### Device verification and daily limits

For AI requests, and for barcode lookups not remembered on your phone, the app uses Apple's App Attest to verify that requests come from the genuine Sooner app and a real device, prevent replay and abuse, and count daily uses. AI requests and barcode lookups share a device verification key, created when you first use either feature. It may be regenerated if it becomes invalid. Its ID is not your phone's serial number and changes if you reinstall. Requests also include a one-time challenge and an Apple signature.

The server stores verification records including the key ID, public key, verification counter, environment, and creation time. Device keys and related records that go unused for 90 days are deleted automatically. The server checks once a day, so deletion may happen up to about a day after the 90 days are up. Daily usage records from two days ago and earlier are cleaned up automatically. If you stop using the app, these records are deleted on that schedule. To ask for earlier deletion, email us; we will explain what we can process. An email address alone usually isn't enough for us to find your device record.

### Feedback you choose to send

Feedback is uploaded only when you tap Send in the app's settings. AirBuild's AirFeedback stores it for the developer to investigate problems. It includes your message, images you select (up to four), app version, device model, OS version, language, and region. Images are re-encoded without metadata such as their original capture location.

When you send feedback, supported phones also send AirFeedback a device check that confirms it came from the real Sooner app. It carries an ID for this install. It isn't your phone's serial number, and it's separate from the one used for AI and barcode lookups. It changes if you reinstall, and may be replaced if it stops working. If the check isn't available, your feedback still sends. The app does not automatically attach your food list or contact details. Your message or images may still contain personal information you include. Review them before sending, and do not send passwords, verification codes, or anything you do not want to share. If you contact us by email, we also receive the email address and message you choose to send.

Feedback currently has no automatic deletion period. To request deletion of an item, email [i@xingbest.fun](mailto:i@xingbest.fun) with its approximate submission time and enough content to locate it. We will contact the platform and try to help, but cannot guarantee that the platform can delete it or promise a completion time.

### Providers, permissions, and removal

AirBuild handles hosting, AI relay, and feedback; OpenRouter and Google Cloud (Google Vertex AI) process AI content; Jisu Data and Open Food Facts handle barcode lookup; and Apple's App Attest verifies the app and device. Network connections expose technical information such as IP addresses to their recipients. Hosting infrastructure may process request URLs, times, and error logs. Our app server code does not actively read or store IP addresses. Services may process information outside your country or region.

The app does not add advertising, usage analytics, crash-reporting, or purchase-reporting services. Apple handles App Store, TestFlight, and system diagnostic information according to your own settings through Apple's channels, rather than additional reporting built into this app. [Apple Privacy Policy](https://www.apple.com/legal/privacy/); [TestFlight privacy information](https://www.apple.com/legal/privacy/data/en/test-flight/).

You can turn off Use AI in the app, stop sending feedback, and revoke camera, notification, or Apple Health access in iOS Settings or the Apple Health app. This stops new actions that depend on your consent, but does not recall data already sent to providers. You can delete individual items, nutrition records, saved notes, or Ask Sooner chat threads inside the app. Uninstalling removes all local app data; existing system backups remain under your backup settings. There is currently no clear-all-data control in the app and no account to close.

### This privacy webpage

This webpage is hosted on Cloudflare and uses zaxh.org's existing [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/) for webpage traffic and performance statistics. Opening it sends network requests that include technical information such as your IP address, browser, and requested page. This webpage does not read the food list stored in the Sooner app.

### Changes and contact

We will update this page's date when the policy changes. For privacy questions or requests to access, correct, or delete information, contact [i@xingbest.fun](mailto:i@xingbest.fun). We will verify the request and what information can be located, and explain what we can handle. You control local data, while information already held by providers remains subject to their rules and legal requirements. Don't send passwords or other sensitive information.

</section>

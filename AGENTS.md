<!-- RDFZ lesson integration -->
本候选使用 standalone 静态免构建接入。lesson.html 为发布入口，index.html 为完整原始成品；不发布源码、迁移工程或配置。

入口读取完整成品后，仅替换旧宅预览的动态图片赋值，使用原页面对应缩略图已内联的数据地址。保留原脚本顺序、事件绑定、导航和匿名交互，不修改原成品文件。入口及原件通过相对 URL 解析，按实际 HTML 文件地址打开。

平台登录和班级数据功能未启用。hlm_uv、hlm_wrong、hlm_tear、hlm_fb_v1 保持原有浏览器本地存储，既未同步到平台，也未按平台学生隔离。相关闭包状态尚无身份切换重置接口；本候选不得作为已完成 class 身份适配的版本。

仓库无模型业务调用，不导入服务端 SDK。未来如增加模型功能，应由具有有效请求身份的服务端调用 runtimeServices.chatCompletion({messages,maxTokens,timeoutMs,signal}) 并读取返回值 content；当前静态页面没有该服务端请求上下文，不应直接调用或持有平台模型凭据。

已进行只读源码和资源引用检查；未运行仓库脚本、安装依赖、构建或浏览器测试。

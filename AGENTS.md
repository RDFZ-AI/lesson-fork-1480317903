<!-- RDFZ lesson integration -->
本候选使用 standalone 免构建静态展示，入口为仓库根目录 index.html。保留完整原件，不使用尚在迁移中的 honglou 前端工程，不启动服务，不引入服务端 SDK。

平台登录和班级数据功能未启用。页面现有判词解锁、错题、活动进度和反馈只保存在本机浏览器 localStorage，未上传或同步，也未按平台学生及班级隔离。同一浏览器中的这些记录可能由不同使用者共享。

后续 class 接入需在原有数据读取和保存操作处确认身份，按挂载课件、学校、班级及学生隔离本地记录，并在切换或退出时清理闭包中的旧状态。身份监听应先于初始身份读取；初始身份从当前课件挂载根下的 _identity 获取，丢弃身份变化前发起的迟到响应。导航、地图、翻页及其他匿名展示不得等待身份读取。仅用户主动登录或受保护操作缺少身份时派发 rdfz:lesson-identity。

仓库没有运行时模型调用，无需迁移模型服务。未来需要模型功能时，应通过具有有效请求身份的服务端调用 runtimeServices.chatCompletion({messages,maxTokens,timeoutMs,signal})，从结果 content 读取文本，不在浏览器暴露供应商凭据。

资源限制：旧宅详情动态请求 assets/nr_pre.webp、assets/hf_pre.webp、assets/tx_pre.webp，但这些发布路径不存在；原图位于 honglou/public/assets。当前候选保留原件，该处详情图片缺失尚未修复，其他主要图片和全文数据已内联。

核对方式为源码及资源引用静态检查；未执行构建、启动脚本或浏览器交互测试。

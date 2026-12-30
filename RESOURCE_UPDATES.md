# MAA Native v6.23.5-native.117

自动同步官方 dev-v2 `8490dcb8695d7c29daa621822e2bee9e5a276b9f`，保留手机适配、快速截图、后台控制与暂停/恢复。

## 本次官方提交

8490dcb869 chore: bump resource version
7c4b2ba31a fix(go): 串行处理任务启动与停止、追加和修改请求
1d3634c26d fix(wine): 创建回调队列失败时在写入回调前返回
b11adeae1b fix(wpf): 实时预览连接失败后恢复按钮和预览状态
b632389424 docs(ja-jp): 让模拟器安装说明的链接匹配站点生成的标题
58911ec475 docs: 提醒手动收集启动日志时检查敏感信息
43b15051c0 docs(zh-tw): 修正蓝叠 Hyper-V 端口问题的章节链接
9e0b160b3f docs(ko-kr): 旧版 Windows 的帮助链接指向系统问题
50f5f4f5a5 docs(ko-kr): 修正 MuMu 截图增强模式的章节链接
8ba980b7ae docs(ja-jp): 修正外服适配指南的 PR 教程链接
5b4e09e19c fix(wpf): 美服分辨率帮助链接直达包含要求的新手指南
61de64ec46 fix(core): 拒绝非空数组形式的连接参数以免异常越过 C 接口
f006b22a6c fix(roguelike): 重新设参时按新模式重置准备局标记
00ea32916b fix(wpf): 下载日志省略链接中的查询参数
5bf0f96d13 fix(python): 获取版本的子进程失败时避免永久等待
eca514867e fix(go): 避免并发追加或修改在停止后写回旧任务
b94c66ffeb fix(test): zsh 冒烟测试等待所有客户端并报告末项失败
eaa4fbe847 fix(python): 拒绝长度不符的更新分片和合并包
230145378a fix(wpf): 删除任务后保留当前设置或选中相邻条目
393ec43358 fix(wpf): 移动任务跨过当前选中行时保持设置页指向原任务
e1710bef7f perf(python): 截图只复制实际返回的图像字节
b296ce9c3a fix(resource): 避免外服资源生成顺序影响 THRM-EX 识别规则
5071973c1e fix(resource): 优先匹配美服预备干员的完整职业名
06ddc38742 fix(python): 获取更新包大小时跳过错误响应并跟随重定向
9f851ec058 fix(wpf): 资源重载返回失败时不再提示更新成功
ba0894c045 fix(wpf): 忽略空截图和不完整的 BGR 帧
26770f82a0 fix(wpf): 序列化抛出异常时标记出错的任务条目
36901b8f77 fix(wpf): 清空任务列表前解除条目的事件订阅
396052f88e fix(wine): 持锁检查回调队列的停止状态
d19148402e fix(wine): 在启动工作线程前初始化队列的同步对象
4509645c7a fix(wine): 发布回调任务前持有调用方的引用
fb83bfb605 fix(rust): 修改任务成功后同步任务列表中的参数
b25c066659 perf(wpf): 按文件顺序生成反馈分卷，避免反复复制和扫描列表
be70c98f55 fix(wpf): 异步截图等操作完成时保留任务链运行状态
717f33838b fix(rust): 内核拒绝创建任务时返回错误
ef58273f5f fix(rust): 保留连接配置字符串直到原生调用结束
81336b00f9 fix(go): 修改任务只返回一次结果，成功后再更新缓存
b6f534172f fix(wpf): 没有可打包的调试日志时仍可生成反馈包
35fee7c3bc fix(wpf): 关闭自定义配置时避免提前切档占用其他定时任务的启动时间
4671ae6d4a fix(go): 停止任务后保留可写的任务缓存

完整包用于新安装；程序更新包由内置更新器使用，保留配置、数据、资源和壁纸。资源继续同步官方 MaaResource。

AGPL-3.0，非官方发行版。

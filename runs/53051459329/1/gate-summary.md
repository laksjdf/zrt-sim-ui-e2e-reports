# Browser E2E Gate

- 结论：**PASS**
- Playwright 退出码：`0`
- 总数：804
- 通过：800
- 失败：0
- 跳过：4

| 状态 | 用例文件 | 用例 | 耗时（秒） |
| --- | --- | --- | ---: |
| passed | `l0/inference/inference-model.spec.ts` | @L0 推理模型性能评估完整闭环 | 19.327 |
| passed | `l0/shell/home.spec.ts` | @L0 首页与核心入口可达 | 2.801 |
| passed | `l0/shell/performance-backend.spec.ts` | @L0 管理员切换算子耗时预测后端并在刷新后读回 | 5.490 |
| passed | `l0/shell/service-availability.spec.ts` | @L0 服务读取链路的浏览器请求全部成功 | 2.157 |
| passed | `l0/shell/user-manual-navigation.spec.ts` | @L0 普通用户可打开用户手册 | 1.367 |
| passed | `l0/training/training-model-estimate.spec.ts` | @L0 训练模型评估从浏览器提交到报告和任务历史 | 36.030 |
| passed | `l0/training/training-operator.spec.ts` | @L0 训练算子性能评估 | 6.236 |
| passed | `l0/training/training-operator.spec.ts` | @L0 训练算子恢复混合计价配置时明确选择新任务引擎 | 0.970 |
| passed | `l0/training/training-operator.spec.ts` | @L0 推理算子恢复混合计价配置时明确选择新任务引擎 | 0.999 |
| passed | `l1/assets/asset-catalog-parity.spec.ts` | @L1 资产列搜索与硬件实时组网兼容：更新和撤销草稿不修改只读规格 | 1.781 |
| passed | `l1/assets/asset-catalog-parity.spec.ts` | @L1 Module 算子选择按归属和分类展示，选中同名资产时复制准确规格 | 1.020 |
| passed | `l1/assets/asset-catalog-parity.spec.ts` | @L1 旧训练硬件按原链路名称展示带宽，不模拟未记录的拓扑层级 | 0.932 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 空硬件创建两条场景曲线、取消修改并回读已保存的实测值 | 2.472 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 删除仅限当前固定形状，同名场景的其他形状和 FA 实测值保留 | 1.272 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 仿真参考组在编辑后保持顺序，选择另一组可保存并回读 | 2.085 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 沿折线移动显示各场景当前 shape 的实测值或插值 | 1.166 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 FA 按 H 同组对比，Q 始终线性插值，短曲线按端点取值 | 1.143 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 FA 只填 H 与 Q 实测点即可保存，禁止新增重复 H，历史草稿需主动启用 | 1.501 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 跨精度 FA 冲突按场景和 H 选择共享曲线并保留其他测量 | 1.159 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 编辑同名 FA 草稿不会更改已启用的共享曲线 | 1.181 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 PPU 示例按算子和精度展示真实场景 | 1.138 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 资产双向搬运规格的导入、校验、保存与只读详情 | 1.186 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 infer两层硬件文件导入后编辑与保存保持有效规格 | 1.277 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 train两层硬件文件导入后编辑与保存保持有效规格 | 1.294 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 新建硬件仅提供四种拓扑，Clos 选择可往返 YAML | 1.419 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 双场景硬件芯片型号在表单与高级YAML及保存间同步 | 1.400 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 infer旧硬件未配置芯片型号可保存及重新编辑 | 1.191 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 train旧硬件未配置芯片型号可保存及重新编辑 | 1.176 |
| passed | `l1/assets/asset-hardware-import.spec.ts` | @L1 train,infer旧硬件未配置芯片型号可保存及重新编辑 | 1.229 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 管理员确认后按原资产 ID 编辑、双向转换及删除 | 1.411 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 普通用户看不到转换操作且不能修改内置硬件 | 0.971 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 旧双域硬件以原始 YAML 局部编辑并保留所有未改字段 (legacy) | 1.404 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 旧双域硬件以原始 YAML 局部编辑并保留所有未改字段 (canonical) | 1.259 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 读取原始规格期间打开新增，迟到响应不会替换当前表单 | 1.047 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 硬件详情分级利用率默认只展开基础值 | 0.995 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 在硬件编辑中清除历史利用率只随保存生效 | 1.321 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 通信域时延表保留默认行，校验重复大小并保存实测值 | 3.255 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 通信域时延表试填后关闭并保存，原公式和启用状态保持不变 | 1.143 |
| passed | `l1/assets/asset-hardware-lifecycle.spec.ts` | @L1 通信域时延表历史空行在详情提示，可在编辑中修正并保存 | 1.226 |
| passed | `l1/assets/asset-hardware-unified-real.spec.ts` | @L1 NVIDIA train 硬件修改显存后导出和回导保留手工利用率 | 1.849 |
| passed | `l1/assets/asset-hardware-unified-real.spec.ts` | @L1 HUAWEI infer 硬件修改显存后导出和回导保留手工利用率 | 2.139 |
| passed | `l1/assets/asset-hardware.spec.ts` | @L1 #377 数据库平铺硬件导出、再导入、编辑拓扑均保留规格 | 2.056 |
| passed | `l1/assets/asset-hardware.spec.ts` | @L1 硬件资产 CRUD 与内置保护 | 1.810 |
| passed | `l1/assets/asset-hardware.spec.ts` | @L1 管理员通过真实资产接口设为内置、编辑、转为非内置及软删除 | 1.928 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 models 管理员使用原始规格编辑、双向转换和按 ID 删除 | 1.454 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 operators 管理员使用原始规格编辑、双向转换和按 ID 删除 | 1.458 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 modules 管理员使用原始规格编辑、双向转换和按 ID 删除 | 1.527 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 models 管理员按原 ID 和名称修复损坏规格 | 1.358 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 operators 管理员按原 ID 和名称修复损坏规格 | 1.144 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 modules 管理员按原 ID 和名称修复损坏规格 | 1.161 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 不匹配的资产身份即使标为损坏也不能进入修复 | 0.870 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 模型显示名不同于存储名时仍按同一资产版本更新 | 0.943 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 普通用户无内置资产生命周期入口，仍可创建模型副本 | 3.128 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 models 真实接口按 ID 维护并保留原始规格 | 1.152 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 operators 真实接口按 ID 维护并保留原始规格 | 1.277 |
| passed | `l1/assets/asset-lifecycle.spec.ts` | @L1 modules 真实接口按 ID 维护并保留原始规格 | 1.311 |
| passed | `l1/assets/asset-model-conflict.spec.ts` | @L1 手搓模型页同名保存显示客户端去重错误 | 1.575 |
| passed | `l1/assets/asset-model-conflict.spec.ts` | @L1 手搓模型页 409 服务端冲突显示错误提示 | 2.160 |
| passed | `l1/assets/asset-model-conflict.spec.ts` | @L1 训练提交配额超限展示错误提示 | 2.533 |
| passed | `l1/assets/asset-model.spec.ts` | @L1 自定义模型 CRUD 与内置保护 | 3.991 |
| passed | `l1/assets/asset-model.spec.ts` | @L1 模型初始化完成前不可输入且加载后保存名称不丢失 | 3.473 |
| passed | `l1/assets/asset-model.spec.ts` | @L1 不同用户可导入同名私有模型且只看到自己的版本 | 0.894 |
| passed | `l1/assets/asset-module.spec.ts` | @L1 Module 算子按需加载 › 场景、来源和算子数量在默认布局和拖窄列后均完整显示为一行 | 1.217 |
| passed | `l1/assets/asset-module.spec.ts` | @L1 Module 算子按需加载 › 乱序成功响应不覆盖当前场景，旧请求结束不提前关闭 loading | 1.384 |
| passed | `l1/assets/asset-module.spec.ts` | @L1 Module 算子按需加载 › 关闭重开后旧查询失败不清空新查询的选项 | 1.081 |
| passed | `l1/assets/asset-module.spec.ts` | @L1 Module 算子按需加载 › 关闭旧编辑后迟到回调不改写新表单的 Spec JSON | 1.024 |
| passed | `l1/assets/asset-module.spec.ts` | @L1 Module 算子按需加载 › 首屏仅加载模块，新增时查询算子并随场景切换 | 1.223 |
| passed | `l1/assets/asset-module.spec.ts` | @L1 Module 算子按需加载 › 首次编辑按模块场景读取算子并保留已选项和保存能力 | 0.997 |
| passed | `l1/assets/asset-module.spec.ts` | @L1 Module 算子按需加载 › 新增算子查询失败时结束加载，保留表单且再次打开可重试 | 1.085 |
| passed | `l1/assets/asset-module.spec.ts` | @L1 Module 算子按需加载 › 编辑算子查询失败时结束加载，保留表单且再次打开可重试 | 1.058 |
| passed | `l1/assets/asset-module.spec.ts` | @L1 Module CRUD 与复用 | 2.218 |
| passed | `l1/assets/asset-operator.spec.ts` | @L1 自定义算子 CRUD | 1.825 |
| passed | `l1/assets/asset-operator.spec.ts` | @L1 新增算子失败显示错误并保持弹窗打开 | 0.938 |
| passed | `l1/assets/asset-theme.spec.ts` | @L1 模型详情和规模扩充主题覆盖表单、预览和错误，并保持浅色及打印 | 1.515 |
| passed | `l1/assets/asset-theme.spec.ts` | @L1 算子和 Module 编辑选择器在深色下可选择并保留输入 | 1.894 |
| passed | `l1/assets/asset-theme.spec.ts` | @L1 硬件详情和新增表单统一深色且校验不改写数值 | 1.060 |
| passed | `l1/assets/asset-theme.spec.ts` | @L1 独立旧模型画布的边界节点和来源页签使用 dev 语义色且保留草稿 | 1.284 |
| passed | `l1/assets/asset-theme.spec.ts` | @L1 dev 原生模型展开模块与 Config 预览随主题切换保留结构和 JSON 草稿 | 0.838 |
| passed | `l1/assets/search-curve-scenario.spec.ts` | @L1 V2 训练工作台切换硬件不沿用之前的同名场景 evaluate | 3.362 |
| passed | `l1/assets/search-curve-scenario.spec.ts` | @L1 V2 训练工作台切换硬件不沿用之前的同名场景 optimize | 3.279 |
| passed | `l1/assets/search-curve-scenario.spec.ts` | @L1 寻优提交保留硬件的实现场景 train/optimize/strategy | 2.194 |
| passed | `l1/assets/search-curve-scenario.spec.ts` | @L1 寻优提交保留硬件的实现场景 train/optimize/hardware | 2.269 |
| passed | `l1/assets/task-curve-scenario.spec.ts` | @L1 训练硬件步骤按场景提交，保留资产引用 | 6.023 |
| passed | `l1/calibration/calibration-rule-cache.spec.ts` | @L1 校准规则搜索保留已选摘要，分页回包不覆盖完整详情且提交顺序保持 | 1.116 |
| passed | `l1/calibration/user-calibration-batch.spec.ts` | @L1 可行批量训练子结果必须命中冻结的用户校准 | 4.781 |
| passed | `l1/calibration/user-calibration-inference-batch.spec.ts` | @L1 decode 批量任务使用冻结硬件身份命中校准 | 61.294 |
| passed | `l1/calibration/user-calibration-inference-batch.spec.ts` | @L1 prefill 批量任务使用冻结硬件身份命中校准 | 73.289 |
| passed | `l1/calibration/user-calibration-inference.spec.ts` | @L1 推理默认手工校准从页面提交到实际利用率命中 | 17.676 |
| passed | `l1/calibration/user-calibration-overview.spec.ts` | @L1 校准总览区分启用版本和自动规则 | 0.798 |
| passed | `l1/calibration/user-calibration-overview.spec.ts` | @L1 版本列表保持整宽并可找回归档版本 | 0.851 |
| passed | `l1/calibration/user-calibration-overview.spec.ts` | @L1 关闭详情后迟到的读取不能重新打开面板 | 0.954 |
| passed | `l1/calibration/user-calibration-task-drawer.spec.ts` | @L1 训练任务一次性校准从设置抽屉进入执行与结果 | 14.708 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 手工校准和规则预览的算子候选随阶段筛选 | 1.316 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 校准优先顺序可调整保存且预览命中首个同级版本 | 1.300 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 校准已选阶段不隐藏其他候选 | 1.050 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 阶段先选后仅显示同域资产并清除失效选择 | 1.364 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 校准算子目录可搜索原始 key 且支持手输 | 0.880 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 全部 dtype 预览逐项显示局部命中而不误报全回退 | 0.958 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 规则预览输入改变后忽略旧响应且可立即重查 | 1.191 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 修改采集并行策略后必须重新确认 | 0.862 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling 首批导入后原弹框继续完成构建准备 | 0.988 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling构建候选提交、刷新恢复与精确报告 | 11.362 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 单条Profiling无源任务构建仅精确Shape候选 | 4.494 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 源任务不兼容在构建前解释原因且不创建构建任务 | 1.293 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 手输源任务仅确认后诊断且失败可重试 | 1.712 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 手输任务切换到下拉任务只检查最终选择 | 1.508 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 重查源任务失败后不沿用旧的兼容性通过状态 | 7.506 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 真实训练页面任务可作为 Profiling 候选来源 | 36.639 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling构建候选期间修改批次使旧运行失效 | 7.870 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling构建候选显式终止后回到草稿 | 13.739 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling终止重载完成前不允许重试并保留新运行终止能力 | 10.982 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling构建候选同页关闭重开从服务器恢复 | 14.057 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling迟到打开版本响应不覆盖较新的构建候选 | 11.075 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling批次迟到错误不污染同版本或另一版本重开 | 3.852 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling追加导入迟到成功不关闭重开的弹窗 | 1.796 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 用户 Profiling CSV 私有批次导入与移除 | 2.132 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 Profiling 导入明确格式与采集来源 | 0.899 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 模拟补全的原始 kernel_details CSV 可导入并保留原件 | 1.289 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 原始Profiling首次导入失败不遗留空草稿 | 0.953 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 旧草稿拟合响应不能污染新草稿报告 | 1.480 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 用户手工校准工作台闭环 | 4.795 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 工作台自动规则作用于普通训练任务且失效前置决策 | 14.140 |
| passed | `l1/calibration/user-calibration.spec.ts` | @L1 模拟原始Profiling从浏览器发布并作用于下一次训练 | 22.619 |
| passed | `l1/configuration/unified-quant-ui.spec.ts` | @L1 统一阶段联动、单独覆盖和 P/D 共用量化 | 2.247 |
| passed | `l1/configuration/unified-quant-ui.spec.ts` | @L1 推理对比复用统一阶段并独立复制配置 | 1.133 |
| passed | `l1/configuration/unified-quant-ui.spec.ts` | @L1 批量 P/D 预检发送实际阶段精度而非界面草稿 | 1.224 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑页面 N=384 S=16 八项结果 | 1.456 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑页面 N=384 S=32 八项结果 | 1.412 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑页面 N=384 S=48 八项结果 | 1.423 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑页面 N=384 S=64 八项结果 | 1.376 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑页面 N=384 S=96 八项结果 | 1.433 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑页面 N=384 S=128 八项结果 | 1.374 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑页面 N=384 S=192 八项结果 | 1.410 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑页面 N=384 S=384 八项结果 | 1.380 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑直接计算 N=100 S=64 取整边界 | 0.860 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑直接计算 N=8 S=384 取整边界 | 0.830 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑直接计算 N=400 S=384 取整边界 | 0.854 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑直接计算 N=96 S=48 取整边界 | 0.844 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 默认拓扑直接计算 N=1000 S=384 取整边界 | 0.841 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=64 N=1 T=1 M=1 | 0.952 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=64 N=2 T=1 M=1 | 0.927 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=64 N=3 T=1 M=1 | 0.910 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=64 N=4 T=1 M=1 | 0.945 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=64 N=5 T=1 M=1 | 0.976 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=64 N=6 T=1 M=1 | 0.888 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=32 N=3 T=1 M=1 | 0.951 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=128 N=3 T=1 M=1 | 0.978 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=48 N=3 T=1 M=1 | 0.976 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=64 N=3 T=2 M=1 | 0.978 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=64 N=3 T=1 M=2 | 0.943 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树 R=64 N=3 T=2 M=2 | 0.927 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 真实失焦纠偏 p=100 | 1.106 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 真实失焦纠偏 p=20000000 | 1.128 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 真实失焦纠偏 r=33 | 1.101 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 真实失焦纠偏 n=9 | 1.099 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 真实失焦纠偏 t=100 | 1.109 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 真实失焦纠偏 m=-3 | 1.094 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 初值、空输入跳过、选项顺序、模块独立和重置 | 1.654 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 tooltip、公式和零规模说明完整可见 | 1.646 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 硬件管理入口、链接直达、返回和刷新 | 2.498 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 计算无需业务接口、浅深色与移动端无横向溢出 | 2.898 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树Enter提交校验 n=9 | 1.183 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树Enter提交校验 r=33 | 1.162 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树Enter提交校验 t=100 | 1.214 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 胖树Enter提交校验 m=-3 | 1.167 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 折叠的配置无效时自动展开并显示错误 | 1.719 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 通用标题、1520可选及自定义交换型号 | 2.640 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 自定义拓扑、超节点规模和卡数倍数纠偏 | 1.797 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 不统计交换芯片时保留未知状态及CPU加速卡配比 | 1.990 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 参数变更清除旧结果且不影响胖树，重置恢复参考参数 | 1.551 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 超节点卡数及拓扑非法参数有可见错误并阻止计算 | 2.439 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 卡数加减默认按8步进并保持上下限和倍数对齐 | 0.921 |
| passed | `l1/hardware/network-sizing.spec.ts` | @L1 单层交换方案只统计L1并支持自定义8卡超节点 | 1.481 |
| passed | `l1/inference/eagle-single-chain.spec.ts` | @L1 eagle decode 提交、算子结果与配置恢复 | 16.026 |
| passed | `l1/inference/eagle-single-chain.spec.ts` | @L1 eagle3 decode 提交、算子结果与配置恢复 | 15.339 |
| passed | `l1/inference/eagle-single-chain.spec.ts` | @L1 eagle3 prefill 提交、算子结果与配置恢复 | 28.058 |
| passed | `l1/inference/glm5next-options.spec.ts` | @L1 ReplaySSM 默认开启，固定仿真根据原生图证据和用户选择提交 | 0.585 |
| passed | `l1/inference/glm5next-options.spec.ts` | @L1 证据不全的历史 ReplaySSM 任务保留启用，显式关闭后不允许重新启用未知能力 | 0.362 |
| passed | `l1/inference/glm5next-options.spec.ts` | @L1 派生 NextN 预览与提交使用服务端字段描述及最终哈希 | 1.478 |
| passed | `l1/inference/inference-auto-ep.spec.ts` | @L1 evaluate Prefill EP 只读跟随 TP × CP × DP | 3.257 |
| passed | `l1/inference/inference-auto-ep.spec.ts` | @L1 evaluate Decode EP 只读跟随 TP × CP × DP | 3.062 |
| passed | `l1/inference/inference-auto-ep.spec.ts` | @L1 evaluate PD 混布 EP 只读跟随 TP × CP × DP | 3.080 |
| passed | `l1/inference/inference-auto-ep.spec.ts` | @L1 evaluate PD 分离 EP 只读跟随 TP × CP × DP | 3.126 |
| passed | `l1/inference/inference-auto-ep.spec.ts` | @L1 optimize Prefill EP 只读跟随 TP × CP × DP | 2.736 |
| passed | `l1/inference/inference-auto-ep.spec.ts` | @L1 optimize Decode EP 只读跟随 TP × CP × DP | 2.879 |
| passed | `l1/inference/inference-auto-ep.spec.ts` | @L1 optimize PD 混布 EP 只读跟随 TP × CP × DP | 2.873 |
| passed | `l1/inference/inference-auto-ep.spec.ts` | @L1 pd-ratio PD 分离 EP 只读跟随 TP × CP × DP | 3.020 |
| passed | `l1/inference/inference-batch-experiment.spec.ts` | @L1 推理批量实验悬停显示长资产名称并可切换选择 | 1.157 |
| passed | `l1/inference/inference-batch-experiment.spec.ts` | @L1 推理批量实验服务闭环 | 103.378 |
| passed | `l1/inference/inference-batch-optimization-toggle.spec.ts` | @L1 推理批量实验寻优开关可往返切换：strategy_search | 1.979 |
| passed | `l1/inference/inference-batch-optimization-toggle.spec.ts` | @L1 推理批量实验寻优开关可往返切换：hardware_sensitivity | 1.906 |
| passed | `l1/inference/inference-batch-optimization-toggle.spec.ts` | @L1 推理批量预检和入队绑定同名模型中选中的 ID | 3.226 |
| passed | `l1/inference/inference-batch-optimization-toggle.spec.ts` | @L1 连续修改推理硬件时只预检最终组合 | 1.111 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理多硬件对比提交固定物理卡与额外 TPOT，结果只展示后端实有行 | 1.361 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理多硬件对比历史配置恢复原物理卡、附加 TPOT 和基准 | 1.037 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理对比编辑目录硬件后提交原始链路和动态时延表 | 1.245 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 冻结硬件的显存和链路编辑随提交保留，移除后新选目录模板不带旧编辑 | 1.227 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理对比同名候选只提交用户明确选中的资产 ID | 1.795 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 取消替换同名模型后只提交原资产 ID | 1.777 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 对比失败只在结果页展示，返回硬件后只校验当前输入 | 1.255 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 对比轮询超时不是任务失败，终止和后台提示不带入配置页 | 1.372 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理对比历史另建要求确认模型身份（archived） | 1.059 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理对比历史另建要求确认模型身份（fallback） | 1.122 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理对比历史另建要求确认模型身份（mixed） | 0.962 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理对比移除已删除资产不会向目录注入占位模型，内联快照须显式切换 | 0.976 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理对比原任务重试不重绑同名目录，失败详情留在结果步骤 | 1.102 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理对比旧目录个人模型获取失败时不得静默按名称提交 | 1.165 |
| passed | `l1/inference/inference-compare-sla.spec.ts` | @L1 推理对比冷恢复期间不可提交，重试目录不替换历史资产 | 0.957 |
| passed | `l1/inference/inference-compare.spec.ts` | @L1 推理对比悬停显示待选和已选模型的全名 | 1.609 |
| passed | `l1/inference/inference-compare.spec.ts` | @L1 推理硬件性能对比 | 523.941 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 Prefill 默认开启 各PP Stage间层数自动切分寻优，仅显示一组 PP 候选 | 1.492 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 分步仿真展示 Prefill 主干层，拦截无效切分并允许恢复 | 1.833 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 Prefill 单行展示 80 层并按拖动位置更新相邻两段 | 1.585 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 evaluate Decode 配置在前后步骤往返时完整保留 | 1.715 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 optimize Decode 配置在前后步骤往返时完整保留 | 1.844 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 独立 O-TP=2 CP=1 切分不增加总卡数并保留步骤编辑 | 1.425 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 独立 O-TP=2 CP=2 切分不增加总卡数并保留步骤编辑 | 1.380 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 CP 能力延迟返回不覆盖任务恢复中的并行配置 | 1.212 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 缺少跨 P 能力字段时保留 CP 控件并明确禁用跨 P 传输 | 1.303 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 能力请求失败时 CP 与跨 P 均给出失败提示 | 1.293 |
| passed | `l1/inference/inference-config-navigation.spec.ts` | @L1 Diffusion 的序列并行仍受模型图 CP 能力约束 | 1.318 |
| passed | `l1/inference/inference-custom-communication-tiers.spec.ts` | @L1 推理任务提交用户新增的通信中间层 | 17.753 |
| passed | `l1/inference/inference-diffusion-pipeline-api.spec.ts` | @L1 MiniMax-H3 PP2 真实任务返回两个 stage 并展示去噪结果 | 13.456 |
| passed | `l1/inference/inference-diffusion-pipeline.spec.ts` | @L1 Diffusion PP3 恢复后可编辑并提交，组件候选不跨 stage | 1.628 |
| passed | `l1/inference/inference-diffusion-pipeline.spec.ts` | @L1 Diffusion 旧快照能恢复 PP，但缺少输出能力时明确提示且阻止提交 | 1.140 |
| skipped | `l1/inference/inference-dual-engine-live.spec.ts` | @L1 真实双链路 kimi-k3 提交、持久化、结果与刷新恢复 | 0.000 |
| skipped | `l1/inference/inference-dual-engine-live.spec.ts` | @L1 真实双链路 qwen3.6-27b 提交、持久化、结果与刷新恢复 | 0.000 |
| passed | `l1/inference/inference-hardware-editable.spec.ts` | @L1 推理任务提交修改后的硬件规格并生效 | 17.736 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 HiCache 配置恢复与性能评估结果 | 2.367 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 标准 KV Offload 配置恢复 | 2.341 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 HiCache 冻结最优解寻优结果 | 0.960 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 HiCache 评估不在复用率为 undefined 时展示 75% | 1.183 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 HiCache 评估不在复用率为 0 时展示 75% | 1.208 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 HiCache 评估不在复用率为 0.5 时展示 75% | 1.158 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 HiCache 寻优历史恢复双微批 undefined | 1.149 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 HiCache 寻优历史恢复双微批 false | 1.232 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 HiCache 寻优历史恢复双微批 true | 1.142 |
| passed | `l1/inference/inference-hicache.spec.ts` | @L1 标准 KV Offload 冻结最优解带宽结果 | 0.927 |
| passed | `l1/inference/inference-kernel-statistics.spec.ts` | @L1 V2 CostModel按阶段仅展示含光，保留逻辑计数和原占比，V1 不过滤 | 4.158 |
| passed | `l1/inference/inference-kernel-statistics.spec.ts` | @L1 V2详情只显示实际内核，历史缺失明确标记 | 1.361 |
| passed | `l1/inference/inference-kernel-statistics.spec.ts` | @L1 V2实际内核统计支持来源搜索、排序与P/D阶段，历史结果回退逻辑名称 | 2.786 |
| passed | `l1/inference/inference-live-best.spec.ts` | @L1 decode displays best for cancelled runs without claiming a global optimum | 10.232 |
| passed | `l1/inference/inference-live-best.spec.ts` | @L1 decode displays best for succeeded runs without claiming a global optimum | 9.527 |
| passed | `l1/inference/inference-live-best.spec.ts` | @L1 prefill displays best for cancelled runs without claiming a global optimum | 10.220 |
| passed | `l1/inference/inference-live-best.spec.ts` | @L1 legacy displays best for cancelled runs without claiming a global optimum | 4.390 |
| passed | `l1/inference/inference-o-tp-errors.spec.ts` | @L1 O-TP 轮询错误展示 TASK.MODEL.O_TP_UNSUPPORTED | 4.014 |
| passed | `l1/inference/inference-o-tp-errors.spec.ts` | @L1 O-TP 轮询错误展示 TASK.MODEL.O_TP_GRAPH_INVALID | 3.962 |
| passed | `l1/inference/inference-o-tp-errors.spec.ts` | @L1 O-TP 轮询错误展示 TASK.CONFIG.O_TP_INVALID | 4.096 |
| passed | `l1/inference/inference-o-tp-errors.spec.ts` | @L1 O-TP 轮询错误展示 TASK.UNKNOWN | 4.058 |
| passed | `l1/inference/inference-operator.spec.ts` | @L1 推理算子性能评估 | 9.980 |
| passed | `l1/inference/inference-optimal-table.spec.ts` | @L1 推理最优配置统计表硬件过滤与自适应高度 | 1.359 |
| passed | `l1/inference/inference-optimal-table.spec.ts` | @L1 推理最优配置分档表硬件过滤与自适应高度 | 1.189 |
| passed | `l1/inference/inference-optimize-compact-evidence.spec.ts` | @L1 V2 混部报告区分分档与全局最优，候选弹框保留显存的范围和缺失值 | 5.459 |
| passed | `l1/inference/inference-optimize-compact.spec.ts` | @L1 V2 单硬件主 SLA：顶部最优、卡数分档、达标吞吐与显存分项 | 2.093 |
| passed | `l1/inference/inference-optimize-compact.spec.ts` | @L1 V2 最优配置证据随当前方案切换，不借用其他分档的数据 | 2.169 |
| passed | `l1/inference/inference-optimize-compact.spec.ts` | @L1 V2 缺历史 SLA 时不借用当前表单目标或绘制伪达标柱 | 0.992 |
| passed | `l1/inference/inference-optimize-compact.spec.ts` | @L1 V2 Diffusion 使用样本吞吐和去噪步 SLA，不套用 Token 指标 | 1.192 |
| passed | `l1/inference/inference-optimize-compact.spec.ts` | @L1 V2 Diffusion 历史任务连续重试后仍按冻结 SLA 生成紧凑报告 | 2.015 |
| passed | `l1/inference/inference-optimize-compact.spec.ts` | @L1 V2 首次寻优按服务端冻结的资产名称和规格生成报告，不改写草稿 | 1.301 |
| passed | `l1/inference/inference-optimize-compact.spec.ts` | @L1 V2 首次寻优失败后展示失败原因，不出现 Brain 分析入口 | 1.239 |
| passed | `l1/inference/inference-optimize-comparison-review.spec.ts` | @L1 独立寻优对比验收：跨硬件加入四项、上限、基线重排、移除、目标与任务清空 | 4.695 |
| passed | `l1/inference/inference-optimize-comparison-review.spec.ts` | @L1 寻优候选按显式容量证据展示且保留原超限筛选及对比资格 | 1.208 |
| passed | `l1/inference/inference-optimize-comparison-review.spec.ts` | @L1 独立寻优散点验收：键盘选择、tooltip、SLA 边界及浅深色窄屏 | 1.665 |
| passed | `l1/inference/inference-optimize-comparison-review.spec.ts` | @L1 寻优结果阶段冻结：编辑活跃表单不改历史指标、SLA 与已选对比 | 1.563 |
| passed | `l1/inference/inference-optimize-comparison-review.spec.ts` | @L1 历史寻优缺失阶段快照时明确未记录，不借用默认表单阶段 | 1.206 |
| passed | `l1/inference/inference-optimize-report-context.spec.ts` | @L1 寻优旧格式模型快照恢复完整层级并隔离输入Rank，不伪造执行耗时 | 1.275 |
| passed | `l1/inference/inference-optimize-report-context.spec.ts` | @L1 搜索上下文默认业务表单不铺开内部字段，完整快照按需查看 | 1.278 |
| passed | `l1/inference/inference-optimize-report-context.spec.ts` | @L1 寻优上下文读取历史输入，区分区间和实际候选，结构仅展示输入包含关系 | 1.641 |
| passed | `l1/inference/inference-optimize-report-context.spec.ts` | @L1 硬件切换同步规格与最优候选，无解硬件不借用全局最优；缺失和零带宽有区别 | 1.522 |
| passed | `l1/inference/inference-optimize-report-context.spec.ts` | @L1 旧报告无持久化配置不使用活跃表单，保留候选筛选和无解状态 | 1.240 |
| passed | `l1/inference/inference-optimize-report-pruning.spec.ts` | @L1 寻优报告按搜索开关显示候选，enabled=false | 1.265 |
| passed | `l1/inference/inference-optimize-report-pruning.spec.ts` | @L1 寻优报告按搜索开关显示候选，enabled=true | 1.233 |
| passed | `l1/inference/inference-optimize-report-pruning.spec.ts` | @L1 EPLB 关闭时可编辑负载系数，恢复理想均衡不打开开关 | 1.231 |
| passed | `l1/inference/inference-optimize.spec.ts` | @L1 推理策略寻优与应用策略 | 90.988 |
| passed | `l1/inference/inference-optimize.spec.ts` | @L1 Prefill 分块候选沿用固定值步进并限制在四组以内 | 1.674 |
| passed | `l1/inference/inference-optimize.spec.ts` | @L1 Prefill 重用配置恢复 Chunked Prefill Size | 1.261 |
| passed | `l1/inference/inference-optimize.spec.ts` | @L1 Prefill 重用配置在第 2 → 1 → 2 步保留量化和编辑值 | 1.428 |
| passed | `l1/inference/inference-optimize.spec.ts` | @L1 Prefill 重用配置兼容 禁用 Chunked Prefill Size | 1.277 |
| passed | `l1/inference/inference-optimize.spec.ts` | @L1 Prefill 重用配置兼容 缺失 Chunked Prefill Size | 1.232 |
| passed | `l1/inference/inference-pd-ratio.spec.ts` | @L1 PD 配比可行结果 | 65.268 |
| passed | `l1/inference/inference-pd-ratio.spec.ts` | @L1 PD 配比修改显存后恢复所选模板 | 1.708 |
| passed | `l1/inference/inference-pd-ratio.spec.ts` | @L1 PD 配比显存不足时无可行解 | 151.913 |
| passed | `l1/inference/inference-report-dag-audit.spec.ts` | @L1 DAG 热度在浅深主题按可见同类节点归一化且文字保持可读 | 1.629 |
| passed | `l1/inference/inference-report-dag-audit.spec.ts` | @L1 DAG 缩到10%后按钮不反向跳回40%，放大视图支持Escape退出 | 1.777 |
| passed | `l1/inference/inference-report-dag-audit.spec.ts` | @L1 已挂载DAG收到重复外部定位事件后重新展开并选中目标算子 | 1.416 |
| passed | `l1/inference/inference-report-dag-audit.spec.ts` | @L1 紧凑三列中的长名称不遮挡耗时和展开符，完整名称仍可访问 | 1.354 |
| passed | `l1/inference/inference-report-dag-dataflow.spec.ts` | @L1 菱形依赖分叉汇合可分辨，选中上下游突出直接连线并支持定位 | 1.922 |
| passed | `l1/inference/inference-report-dag-horizontal.spec.ts` | @L1 模型内嵌Layer，Module和算子逐列向右展开，保留祖先与归属路径 | 2.071 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 报告 DAG 默认层级保留单次/重复耗时，展开显示真实菱形依赖和内核名 | 1.974 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 DAG 粒度滑块、展开层、缩放复位和拖动画布保留交互 | 2.273 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 DAG 逐级展开保留祖先与包含连线，键盘收起仅移除该分支后代 | 1.771 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 DAG 算子后续页收起再展开保留父模块与当前页，末页折叠后仍可翻页 | 2.686 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 模型概览同时展示 P/D DAG，重复算子 ID 和耗时保持隔离 | 1.639 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 旧结果缺少内核名与依赖时明确告警且不虚构数据流 | 1.454 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 E2E 回显特性开关简况，详情页保持 P/D 完整证据 | 2.056 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 TP/DP/CP/PP 常见组合在注意力与专家视图映射同一批实例卡 | 4.423 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 PD 分离始终展示 P4/D8 两张实例拓扑且视图切换不乘以实例数 | 1.389 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 大规模拓扑明确代表性布局，尺寸不一致时不绘制虚构卡组 | 2.404 |
| passed | `l1/inference/inference-report-dag.spec.ts` | @L1 DAG、专家拓扑和特性详情在浅深色 1440/1920/390 宽度无整页横溢 | 8.532 |
| passed | `l1/inference/inference-report-export.spec.ts` | @L1 1440px 推理 Excel 在顶部跨页签可下载，旧任务无产物时隐藏 | 3.086 |
| passed | `l1/inference/inference-report-export.spec.ts` | @L1 390px 推理 Excel 在顶部跨页签可下载，旧任务无产物时隐藏 | 3.187 |
| passed | `l1/inference/inference-report-focus-layout.spec.ts` | @L1 聚焦默认开启，定位层同步收起其他层，关闭后保留多层 | 1.325 |
| passed | `l1/inference/inference-report-focus-layout.spec.ts` | @L1 默认依赖分层，算子展开保留导航，紧凑详情独立位于最右侧 | 1.650 |
| passed | `l1/inference/inference-report-focus-layout.spec.ts` | @L1 详情隐藏标识和前后序，保留成本来源、Bound与张量；节点高度和间距紧凑 | 1.330 |
| passed | `l1/inference/inference-report-focus-layout.spec.ts` | @L1 窄屏 DAG 局部横向滚动，右侧详情可达且不撑宽页面 | 1.606 |
| passed | `l1/inference/inference-report-height-hierarchy.spec.ts` | @L1 模型结构普通视图增高，放大子DAG和层级总览填满浏览器并随窗口自适应 | 1.812 |
| passed | `l1/inference/inference-report-height-hierarchy.spec.ts` | @L1 大算子DAG在放大视图内部滚动，不让SVG固有高度撑大整列 | 1.352 |
| passed | `l1/inference/inference-report-height-hierarchy.spec.ts` | @L1 连续Block组合与E2E使用同一层级，定位层和聚焦收放穿透组合父链 | 1.485 |
| passed | `l1/inference/inference-report-height-hierarchy.spec.ts` | @L1 旧报告同Layer跨多个收尾块时提示兼容回退且算子不重复 | 1.364 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 默认三级子图展开联动，菱形分支并排汇合，缩放彼此独立 | 1.615 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 原数组乱序时保留原序与ID，拓扑位置仍满足真实前驱 | 1.299 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 跨层输出端口定位真实算子，返回子图保留同一次报告的耗时 | 1.342 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 子图沿用聚焦模式，关闭时可保留多个独立模块画布 | 1.488 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 子图分页端口可以跨到下一页且原始序号不会重置 | 1.386 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 历史缺依赖不补造边，旧总览仍可切换且展开状态保留 | 1.398 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 P/D 子图保持同ID与阶段成本隔离，浅深主题和窄屏无整页溢出 | 1.864 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 START/END 边界保留来源但禁用无效定位，不生成错误提示 | 1.347 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 节点详情按需精简但成本与张量完整，跨层通过边界端口往返定位 | 1.677 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 分页边界可往返定位当前页外依赖，内部保留原始序号 | 1.545 |
| passed | `l1/inference/inference-report-local-dag.spec.ts` | @L1 紧凑曲线长链多列展示，两种布局都保留真实边且路径不穿过卡片 | 1.743 |
| passed | `l1/inference/inference-report-navigation.spec.ts` | @L1 独立硬件对比历史呈现后端倍数，OOM 不给结论且仍可打开明细 | 2.048 |
| passed | `l1/inference/inference-report-navigation.spec.ts` | @L1 硬件对比按部署场景展示实际指标，窄屏保留可滚动规格表 | 3.705 |
| passed | `l1/inference/inference-report-navigation.spec.ts` | @L1 同名历史硬件可以独立看明细但不把整任务流水当成单硬件 | 1.301 |
| passed | `l1/inference/inference-report-navigation.spec.ts` | @L1 热点跨Rank定位Block、算子和DAG，换硬件清空定位且模型输入同步 | 3.046 |
| passed | `l1/inference/inference-report-navigation.spec.ts` | @L1 PD 报表宽屏左右、窄屏上下，分离阶段选择仅影响算子统计 | 2.526 |
| passed | `l1/inference/inference-report-optimizations.spec.ts` | @L1 固定评估展示 HiCache 假设及历史方向证据 | 1.729 |
| passed | `l1/inference/inference-report-optimizations.spec.ts` | @L1 E2E 往返模型概览后保留冻结优化项，PD 两侧独立且缺失不当作关闭 | 3.101 |
| passed | `l1/inference/inference-report-optimizations.spec.ts` | @L1 切换硬件使用当前结果参数，明确关闭不泄漏快照中的启用参数 | 1.311 |
| passed | `l1/inference/inference-report-usability.spec.ts` | @L1 返回 E2E 保留紧凑输入和平均接受参数，合并瓶颈按实际归因去重 | 1.840 |
| passed | `l1/inference/inference-report-usability.spec.ts` | @L1 无层树的历史组合按原层序显示，明细默认收起且展开保留各层成本 | 2.170 |
| passed | `l1/inference/inference-report-usability.spec.ts` | @L1 聚焦模式仅折叠同级分支，完整模块路径显示在算子上 | 1.775 |
| passed | `l1/inference/inference-report-usability.spec.ts` | @L1 流水默认合并相同 Rank，可还原全部并搜索被合并成员 | 1.552 |
| passed | `l1/inference/inference-report-usability.spec.ts` | @L1 已完成任务读取结果期间和结果展示后均不显示已等待秒数 | 0.949 |
| passed | `l1/inference/inference-report-usability.spec.ts` | @L1 重新进入运行中任务按服务器本次执行耗时恢复等待秒数 | 1.719 |
| passed | `l1/inference/inference-report-usability.spec.ts` | @L1 配置总览展示搜索区间、阶段精度和接受 Tokens，并解释 EPLB 关闭的负载语义 | 1.362 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 Ascend、NVIDIA 和未知硬件统一卡单位，旧混部公式只改展示术语 | 1.642 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 PD 配比卡单位覆盖指标、曲线和明细，PDF 保留通用表头 | 9.843 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 固定评估同时展示 OOM 与估算，卸载恢复不标超限 | 6.172 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 prefill 报告保留核心指标与单位，浅深色及三种宽度无整页横溢 | 2.035 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 decode 报告保留核心指标与单位，浅深色及三种宽度无整页横溢 | 2.003 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 pd_separated 报告保留核心指标与单位，浅深色及三种宽度无整页横溢 | 2.025 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 pd_mixed 报告保留核心指标与单位，浅深色及三种宽度无整页横溢 | 1.962 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 diffusion 报告保留核心指标与单位，浅深色及三种宽度无整页横溢 | 2.014 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 Prefill 显存构成独立展开，切换硬件不沿用原段明细 | 1.269 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 报告硬件切换、结果 Tab 和目录跳转保留原交互 | 2.119 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 KPI 计算依据弹层在浅深主题及手机宽度可读且可关闭 | 1.581 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 PD 分离特性详情同时显示两侧 EPLB，混布报表展示独立 Block | 3.323 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 重复 Block 默认折叠显示总次数与耗时，层级展开和硬件切换均正确 | 1.283 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 OOM 与缺少解释报告的老任务继续展示结果和缺失提示 | 1.919 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 TPOT 寻优概览、候选过滤和浅深色响应式布局 | 2.309 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 TTFT 寻优概览、候选过滤和浅深色响应式布局 | 2.360 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 寻优无解保留未达标与 OOM 诊断 | 1.051 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 120 条候选分页、排序、组合过滤与 Excel 下载保持可用 | 2.475 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 多档 SLA 寻优保留硬件筛选、方案详情及浅深主题布局 | 1.892 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 窄屏宽表可局部横向滚动且结果 Tab 仍可切换 | 2.287 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 report-pd-ratio 配比结果保留指标和表格局部滚动 | 1.884 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 report-pd-history 配比结果保留指标和表格局部滚动 | 1.793 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 390px 深色 PD 报告实际导出完整宽表 PNG，导出后保留深色 | 1.490 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 1440 与 1920 宽屏 PD 曲线悬浮对应实际原点和拐点 | 1.385 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 dev 工作台历史入口保留结果、DAG 主题缩放与快照下载 | 1.975 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 dev 工作台旧任务无 DAG 快照时保留说明且不生成替代图 | 1.343 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 窄屏 PD 表格右侧公式悬浮说明不被局部滚动容器裁剪 | 1.762 |
| passed | `l1/inference/inference-report-workbench.spec.ts` | @L1 深色屏幕报告与浅色 PDF 样式隔离且可下载有效 PDF | 4.579 |
| passed | `l1/inference/inference-result-density.spec.ts` | @L1 推理工作台报告的面包屑、标题和正文在宽窄屏保持同一左边界 | 0.922 |
| passed | `l1/inference/inference-result-density.spec.ts` | @L1 evaluate 64EP拓扑紧凑采样、首尾坐标及浅深色窄屏 | 1.706 |
| passed | `l1/inference/inference-result-density.spec.ts` | @L1 optimize 64EP拓扑紧凑采样、首尾坐标及浅深色窄屏 | 1.678 |
| passed | `l1/inference/inference-result-density.spec.ts` | @L1 候选弹框保留过滤、分页与已选方案，关闭回归焦点，窄屏仅内部滚动 | 3.219 |
| passed | `l1/inference/inference-result-evidence.spec.ts` | @L1 推理报告只显示所选硬件的仿真提示和容量证据 | 1.288 |
| passed | `l1/inference/inference-result-rendering.spec.ts` | @L1 含光 Roofline 分项在结果页区分未知和实际零 | 1.227 |
| passed | `l1/inference/inference-result-rendering.spec.ts` | @L1 算力效率来源展示命中条件，仍能按原来源筛选新旧算子 | 1.749 |
| passed | `l1/inference/inference-result-rendering.spec.ts` | @L1 算子明细分页覆盖尾页与全量筛选，图例交互不改变当前页，PDF仍包含全部行 | 2.458 |
| passed | `l1/inference/inference-result-rendering.spec.ts` | @L1 PDF导出失败卸载报表并允许重试，成功下载后也卸载 | 4.069 |
| passed | `l1/inference/inference-result-rendering.spec.ts` | @L1 千行算子 PDF 逐章截图并下载完整明细 | 17.833 |
| passed | `l1/inference/inference-result-rendering.spec.ts` | @L1 翻页后切换阶段和硬件重置页码，混布合并态不显示明细分页 | 1.963 |
| passed | `l1/inference/inference-result-rendering.spec.ts` | @L1 导出等待期间切换历史任务取消旧导出，不下载混合结果 | 1.299 |
| passed | `l1/inference/inference-result.spec.ts` | @L1 推理结果筛选和多硬件切换 | 32.351 |
| passed | `l1/inference/inference-run-elapsed.spec.ts` | @L1 浏览器时钟偏移-12小时，本次run计时及刷新恢复仍以服务器为准 | 3.045 |
| passed | `l1/inference/inference-run-elapsed.spec.ts` | @L1 浏览器时钟偏移12小时，本次run计时及刷新恢复仍以服务器为准 | 3.046 |
| passed | `l1/inference/inference-run-elapsed.spec.ts` | @L1 同任务多次执行按精确run恢复，后续执行不继承首次创建时间 | 2.555 |
| passed | `l1/inference/inference-run-elapsed.spec.ts` | @L1 旧后端缺失耗时时不以首次创建时间或页面开始时间伪造等待秒数 | 0.951 |
| passed | `l1/inference/inference-run-elapsed.spec.ts` | @L1 历史数字run URL经服务端标识映射恢复本次计时 | 0.966 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 结果页按冻结运行调参并复用已另存硬件 | 2.016 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 含光无瓶颈证据显示短横线，通信详情仍可打开 | 1.209 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 推理E2E通信下钻与算子统计主题切换保持结果和滚动 | 4.029 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 推理PD配比KPI及SVG在深色和打印中保持固定快照 | 1.550 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 PD 配比仅将显式容量 OOM 证据与旧标记区分展示 | 1.197 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 dev 专家拓扑视图和模型 DAG 在主题往返中保留真实节点与依赖 | 1.913 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 推理寻优候选结果主题往返保留筛选与SVG数据 | 6.232 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 V2 验证单次仿真可派生且双硬件比较不会请求普通仿真快照 | 2.357 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 V2 推理历史页切换同任务运行后关闭旧调参入口 | 1.214 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 V2 推理历史页空运行号仍可基于最新运行调参 | 2.190 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 A/B结果保持比较语义和主题可读性 | 0.976 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 A/B抽屉的基线、量化和输入在主题往返时保持选择 | 1.618 |
| passed | `l1/inference/inference-theme.spec.ts` | @L1 推理硬件对比结果规格表、倍数标签与折叠在深色和打印间保持数据 | 1.389 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 合并工作台仅显示业务场景配置与性能评估结果，标题面包屑一致且选择器上下置顶 | 1.167 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 1440px 工作台模型与硬件上下排布，展开详情占满内容宽且不横向溢出 | 1.475 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 1024px 工作台模型与硬件上下排布，展开详情占满内容宽且不横向溢出 | 1.454 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 主动展开模型与硬件详情，折叠后保留模型选择及硬件编辑值并完整提交 | 2.451 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 参数页复选两种硬件、拒绝第三种，折叠详情后一次提交两个独立配置 | 1.998 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 双选长硬件名保持单行且不越过下拉框边界 | 1.608 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 空白硬件阻止工作台提交，补充峰值后原样提交内联规格 | 1.440 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 同模板硬件恢复保留各自配置名，编辑停用项不串改再提交规格 | 1.465 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 对比任务恢复后只留一套硬件走普通评估且不继承冻结 Roofline | 1.293 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 硬件对比复制保留冻结规格与配置别名 | 1.185 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 模型详情逆序返回不能覆盖当前选择，当前模型加载完成前禁止运行 | 1.438 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 独立 Prefill 的导航和确认流程包含投机，返回 Decode 后恢复可编辑输出 | 1.408 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 旧任务无快照且原资产缺失时，不用默认模型或其他人的同名模型替代 | 1.726 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 复用模型默认保留任务快照，提交对应 HF 配置 | 1.228 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 复用模型主动切换到目录版本，提交对应 HF 配置 | 1.286 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 复用模型目录加载失败仍用快照，提交对应 HF 配置 | 1.241 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 历史 PD 分离快照按请求 Batch 回填并保留冻结硬件规格 | 1.266 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 固定 Decode 恢复后按本次选择提交 D2H 复算 true | 1.326 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 固定 Decode 恢复后按本次选择提交 D2H 复算 false | 1.343 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 PD 配比仅展开再收起硬件详情不会改名或丢失资产引用 | 1.312 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 v2 PD 配比仅在基础业务配置修改跨 P 部署 | 1.309 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 v2 切到 PD 后要求重选并提交成对的阶段模型图 | 2.171 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 参数页 no-model 时禁止运行且不提交请求 | 0.960 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 参数页 invalid-workload 时禁止运行且不提交请求 | 0.962 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 参数页 no-hardware 时禁止运行且不提交请求 | 0.946 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 工作台 select 参数链接统一为 select，刷新保留合并参数页 | 1.675 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 工作台 workload 参数链接统一为 select，刷新保留合并参数页 | 1.638 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 工作台 hardware 参数链接统一为 select，刷新保留合并参数页 | 1.660 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 工作台 result 深链接及浏览器前后退保持两步导航 | 1.109 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 旧入口 performance/model 保留四步导航与原有步骤链接 | 0.936 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 旧入口 optimize/strategy 保留四步导航与原有步骤链接 | 0.930 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 旧入口 optimize/pd-ratio 保留四步导航与原有步骤链接 | 0.943 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 工作台 A/B 入口读取当前基线，取消后可再次打开 | 1.498 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 独立 Prefill evaluate 不提交旧输出和投机参数 | 1.260 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 独立 Prefill optimize 不提交旧输出和投机参数 | 1.232 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 独立 Prefill evaluate 提交 nextn 初始化 | 1.446 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 独立 Prefill evaluate 提交 dspark 初始化 | 1.643 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 独立 Prefill optimize 提交 dspark 初始化 | 1.345 |
| passed | `l1/inference/inference-workbench-parameters.spec.ts` | @L1 独立 Prefill 复用 DSpark 任务保留零接受率 | 1.056 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 K31 固定配比按双侧 SLA 提交到联合寻优 | 1.351 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 K31 历史联合寻优恢复后双侧 SLA 不被默认值覆盖 | 1.265 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 K31 模型未就绪时不能按旧身份选择自动模式 | 0.932 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 K31 固定配比校验策略权限并保留配比深链 | 1.686 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 K31 以外的模型仍进入配比寻优 | 1.222 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 编辑器深链首次只加载目标模型的模板 | 0.341 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 推理目录请求预算 evaluate | 1.401 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 推理目录请求预算 optimize | 1.414 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 推理目录请求预算 pd-ratio | 1.419 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 推理建模悬停显示长模型全名并可选中正确模型 | 1.971 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 统一入口通过部署场景和策略来源切换，保留模型与配置 | 1.799 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 统一页面的业务模式支持刷新及浏览器前后退 | 1.987 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 配比寻优禁用时不能由统一页面 URL 绕过，固定配比仍按策略寻优权限判断 | 2.610 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 参数页切换 PD 后与运行结果往返保留已有硬件配置 | 1.640 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 异步仿真准备失败时展示后端原因并允许重新运行 | 2.518 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 任务运行中禁止切换，结束后切换清除旧任务和结果 | 2.994 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 统一页面应用最优策略后留在页内评估并保留应用值 | 1.406 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 pd_mixed + manual 提交到正确接口并携带对应配置 | 1.374 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 pd_mixed + auto 提交到正确接口并携带对应配置 | 1.262 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 pd_separated + manual 提交到正确接口并携带对应配置 | 1.279 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 pd_separated + auto 提交到正确接口并携带对应配置 | 1.295 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 prefill + manual 提交到正确接口并携带对应配置 | 1.528 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 prefill + auto 提交到正确接口并携带对应配置 | 1.346 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 decode + manual 提交到正确接口并携带对应配置 | 1.392 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 decode + auto 提交到正确接口并携带对应配置 | 1.297 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 旧历史任务缺少部署字段时按阶段回填，且不沿用寻优状态 | 1.003 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 反复切换策略来源保留用户关闭的共享与 P/D 双流开关 | 1.871 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 非 DiT 模型不能通过浏览器历史恢复 Diffusion 场景 | 1.352 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 终止失败或尚未确认终态时不释放切换锁，确认后才允许新配置 | 2.406 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 离页后迟到的手动提交不能污染当前页面 URL 或继续旧轮询 | 1.333 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 V2 寻优切换硬件保留已编辑规格，并只提交所选硬件和可见 SLA | 3.835 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 V2 Diffusion 寻优显式编辑一个去噪步时延目标 | 0.969 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 K31 Decode 固定 DCP 在页面送出共享 TP 分片 | 1.436 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 V2 固定 decode 切换 DCP 时就地提示 ReplaySSM，不改写请求 | 1.259 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 V2 固定 pd_separated 切换 DCP 时就地提示 ReplaySSM，不改写请求 | 1.391 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 固定 Decode 显式关闭 ReplaySSM 后保持 DCP 与 false | 1.183 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 缺少线性注意力图证据时不显示 DCP 与 ReplaySSM 提示 | 0.961 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 K31 Decode 寻优按显式候选提交 | 1.461 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 K31 从分离切混布时清除容量卸载 | 1.209 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 V2 A5 POD 保留页面默认和同值手填的不同来源 | 3.299 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 V2 保留历史 FLOPs 曲线并允许只改插值方式 | 2.230 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 V2 算子类型搜索多选后提交独立利用率 | 5.494 |
| passed | `l1/inference/inference-workbench.spec.ts` | @L1 双流检测按需发起并保留等待期间选择的量化项 | 2.104 |
| passed | `l1/inference/linear-attention-parallel.spec.ts` | @L1 混合注意力独立并行仅 Prefill 可配置 CP，不改写主布局 | 4.275 |
| passed | `l1/inference/linear-attention-results.spec.ts` | @L1 模型任务回看同时显示主注意力与独立的 KDA/GDN 布局 | 0.957 |
| passed | `l1/inference/linear-attention-results.spec.ts` | @L1 模型任务分离部署独立展示 P 侧分层与 D 侧统一布局 | 0.971 |
| passed | `l1/inference/linear-attention-results.spec.ts` | @L1 寻优报告展示最优布局并按实际布局筛选候选 | 1.244 |
| passed | `l1/inference/op-backend-confidence.spec.ts` | @L1 专业工具展示置信度汇总和按算子切换的后端明细 | 1.957 |
| passed | `l1/inference/op-backend-confidence.spec.ts` | @L1 算子置信度只在输入前缀后显示联想 | 3.428 |
| passed | `l1/inference/op-backend-confidence.spec.ts` | @L1 置信度只按指标是否有效展示，兼容 database_baseline | 0.939 |
| passed | `l1/inference/op-backend-confidence.spec.ts` | @L1 置信度只按指标是否有效展示，兼容 mixed | 0.995 |
| passed | `l1/inference/op-backend-confidence.spec.ts` | @L1 置信度只按指标是否有效展示，兼容 空来源 | 0.925 |
| passed | `l1/inference/op-backend-confidence.spec.ts` | @L1 默认算子无有效结果时仍可切换算子并查看综合置信度 | 1.811 |
| passed | `l1/inference/op-backend-confidence.spec.ts` | @L1 置信度窗口滚动时清除旧选择并重新读取汇总 | 1.002 |
| passed | `l1/inference/op-backend-confidence.spec.ts` | @L1 指标说明与后端统计在算子置信度下方同步展开和收起 | 2.373 |
| passed | `l1/inference/op-backend-confidence.spec.ts` | @L1 置信度图表加载失败可重试且拒绝旧窗口统计 | 1.251 |
| passed | `l1/inference/op-backend-priority.spec.ts` | @L1 管理员查看分域规则，复制历史混合并编辑，确认前不修改任何生效规则 | 2.737 |
| passed | `l1/inference/op-backend-priority.spec.ts` | @L1 对比时当前方案规则缺失需重试读取，候选就绪不能单独解锁确认 | 1.034 |
| passed | `l1/inference/op-backend-priority.spec.ts` | @L1 新版推理预设缺失不能回读共享规则或解锁确认 | 1.014 |
| passed | `l1/inference/op-backend-priority.spec.ts` | @L1 旧配置纯原生时可只读查看含光规则，读取失败不展示其他方案顺序 | 1.348 |
| passed | `l1/inference/op-backend-priority.spec.ts` | @L1 只读自定义方案与编辑器共享通信目录，目录失败不误分到计算 | 1.207 |
| passed | `l1/inference/op-backend-priority.spec.ts` | @L1 旧混合规则刷新失败不可复制，重试后只能复制最新规则 | 1.049 |
| passed | `l1/inference/op-backend-priority.spec.ts` | @L1 进入系统设置时识别同一会话新获得的管理员角色 | 1.716 |
| passed | `l1/inference/op-backend-priority.spec.ts` | @L1 普通用户看不到优先级管理入口且无法直达 | 2.329 |
| passed | `l1/inference/op-backend-priority.spec.ts` | @L1 混合规则用分组按钮增删后端，两个 Roofline 可独立选择 | 2.371 |
| passed | `l1/inference/op-pricing-identity.spec.ts` | @L1 管理员身份切换立即作废两域旧确认，新身份重新查看才能启用 | 1.382 |
| passed | `l1/inference/operator-case-groups.spec.ts` | @L1 AddRmsNorm预览明确指出第二组权重约束，修正后恢复不同Shape预览 | 2.929 |
| passed | `l1/inference/operator-case-groups.spec.ts` | @L1 同算子两组Tensor和变量输入独立提交，参数默认折叠 | 1.990 |
| passed | `l1/inference/operator-case-groups.spec.ts` | @L1 取消卡住部署和删除档案使用受控接口及居中确认框 | 1.593 |
| passed | `l1/inference/operator-case-groups.spec.ts` | @L1 预览迟到响应不得覆盖新Shape，宽窄屏不产生横向溢出 | 2.780 |
| passed | `l1/inference/operator-case-results.spec.ts` | @L1 默认全选及单多Case查看不重提任务，取消全选不伪造零性能 | 4.946 |
| passed | `l1/inference/operator-case-results.spec.ts` | @L1 选择跨页保持，目录分页不缩小所选统计范围 | 5.041 |
| passed | `l1/inference/operator-case-results.spec.ts` | @L1 旧选择失败不能覆盖新空选择，也不能显示旧统计 | 4.603 |
| passed | `l1/inference/operator-case-results.spec.ts` | @L1 全局纵向滚动可达结果底部，版本和values行字体间距不互相覆盖 | 3.874 |
| passed | `l1/inference/operator-case-results.spec.ts` | @L1 同任务页签往返保留选择，切换历史任务恢复默认全选 | 4.340 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 当前部署目录与一次HTTP提交，携带加密身份，任务自动入库且终态停止查询 | 8.184 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 精确模板查询支持单type、nullable和列表输入，隐藏seed仍透传默认整数 | 4.522 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 首次模板失败可以原地重试，采集满额后仍须等待自动入库 | 3.990 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 候选不足、采集部分成功和入库失败按后端状态展示，无虚构取消与入库重试 | 12.493 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 网络受理不确定时冻结输入，同一键和请求重试确认，不重复生成意图 | 4.238 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 状态查询失败停止轮询，手动查询恢复并替换日志快照 | 6.844 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 无部署先读取本地配置，切换服务器丢弃迟到远端模板但保留草稿，不用旧部署提交 | 1.079 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 设备准备前可配置，切换未就绪服务器后输入保留，准备完成仅提交一次原参数 | 3.933 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 本地模板失败可重试，远端模板不兼容时保留配置并阻止任务 | 1.079 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 模板核验失败保留重试入口，恢复后按原草稿提交一次 | 3.977 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 后端mock来源明确，页签返回读取原任务，已有任务可按编号恢复查询 | 1.375 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 保持原布局与脚本选择，深色窄屏不溢出且高级配置默认折叠 | 4.004 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 高级配置单卡和零预热原样提交，折叠不重置，运行中冻结 | 4.208 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 高级配置多卡及5轮采集原样提交，折叠不重置，运行中冻结 | 4.193 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 非法高级参数收起后仍提示并阻止提交，恢复自动选卡后提交明确auto | 5.097 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 新模板默认Tensor输入，保留MNK切换，结果显示后端统计且配置与结果左右排列 | 4.102 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 顶部三步随就绪提交和终态标色，点击导航或编辑新参数不伪造完成 | 4.079 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 仅查询历史任务不将未准备设备和未恢复配置显示成已完成 | 1.165 |
| passed | `l1/inference/operator-collector.spec.ts` | @L1 状态随真实阶段改变颜色且两处加粗显示，浅深色主题均不溢出 | 4.173 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 默认不查数据，硬件及Shape/Dtype留空、PTA按需添加，手动查询与重置不暗中预选 | 7.506 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 候选失败不发送查询，用户点击重试成功后只执行一次所选查询 | 4.737 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 空硬件候选不自动查询或报错，手工输入后精确提交 | 4.075 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 候选失败后手动指定条件，重试不会覆盖用户选择 | 5.501 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 数据库只有一套查询表单，零值和缺失值保持可区分 | 5.905 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 HTTP查询响应式布局、环境多选、表头筛选排序、隐藏冻结和导出保持一致 | 14.885 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 全局排序后分页，修改条件后标记旧结果且禁止导出 | 10.106 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 未采集日期不伪造历史，库存分布与主题切换保持一致 | 7.208 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 HTTP 422 后保留纠错入口，重新查询不丢失隐藏冻结设置 | 8.958 |
| passed | `l1/inference/operator-database.spec.ts` | @L1 HTTP 503 后保留纠错入口，重新查询不丢失隐藏冻结设置 | 10.179 |
| passed | `l1/inference/operator-increment.spec.ts` | @L1 创建时间增量沿用服务端日期，单线图和区间明细不混入修改删除 | 8.201 |
| passed | `l1/inference/operator-increment.spec.ts` | @L1 增量失败或切换区间不会清除库存，也不能显示旧统计或假零值 | 7.209 |
| passed | `l1/inference/operator-increment.spec.ts` | @L1 旧增量迟到和页面离开不能覆盖当前区间或触发重复请求 | 6.535 |
| passed | `l1/inference/operator-increment.spec.ts` | @L1 仅支持更新日期时，表头可筛选更新日期且不暴露采集日期筛选 | 3.956 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 观察台历史结果只读，同任务恢复可编辑并重提，退出历史解锁目录 | 1.303 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 观察台实时目录故障、内核下架时仍可查看冻结签名与历史结果 | 1.058 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 观察台显式空输出不补张量，重提时保持空数组 | 1.082 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 观察台历史配置读取失败或硬件不可用时显示原因并禁止误提交 | 1.112 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 观察台切换同一任务的执行、停止等待或退出历史时拒绝迟到结果 | 1.520 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 经典输入可以保留源张量名并用采集模板切换自定义输入 | 1.969 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 只有输入协议的含光模板可手动补齐输出 | 3.292 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 观察台及算子库的旧书签保留查询参数和锚点 | 2.307 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 本地无账号仍可加载内核目录，切换算子族可查看无模板的内核 | 3.697 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 跨族搜索使用规范名称提交无模板的自定义输入 | 6.046 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 旧算子评估加载本地匿名资产 | 0.884 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 旧算子评估加载本地账号资产 | 0.881 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 旧算子评估加载登录会话资产 | 0.950 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 观察台保留原交互，并发含光方法且不使用错源或示例数值 | 4.630 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 资产硬件选择、方法来源、比较概括和双图保留 | 4.146 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 实时目录失败与空目录不补示例，重新进入恢复且示例模式不变 | 2.459 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 切换身份丢弃旧目录迟到响应（经过示例=false） | 1.831 |
| passed | `l1/inference/operator-observatory.spec.ts` | @L1 切换身份丢弃旧目录迟到响应（经过示例=true） | 2.072 |
| passed | `l1/inference/operator-query-initialization.spec.ts` | @L1 初始化延迟时显示预计耗时，只取四类轻量候选；完成后仍由用户触发查询 | 3.658 |
| passed | `l1/inference/operator-query-initialization.spec.ts` | @L1 芯片型号按需加载不阻塞查询，成功后移除再添加复用候选 | 5.084 |
| passed | `l1/inference/operator-query-initialization.spec.ts` | @L1 芯片型号失败独立重试，不清空默认算子、不阻塞查询或重复初始化 | 3.725 |
| passed | `l1/inference/operator-query-initialization.spec.ts` | @L1 移除在途芯片型号查询会取消原任务，再添加时读取新候选而不复用未完成请求 | 4.745 |
| passed | `l1/inference/operator-query-initialization.spec.ts` | @L1 初始化失败停止提示且不查询，手动重试仍只执行一次默认查询 | 4.728 |
| passed | `l1/inference/operator-query-initialization.spec.ts` | @L1 默认算子不覆盖故障后手动改选，重置恢复默认但不自动查询 | 6.512 |
| passed | `l1/inference/operator-query-initialization.spec.ts` | @L1 空候选不抹掉默认算子，不虚构结果或自动退回其他算子 | 3.643 |
| passed | `l1/inference/operator-query-tensors.spec.ts` | @L1 Dtype 和 Shape 各保留一个模糊片段，导出沿用同一条件 | 5.542 |
| passed | `l1/inference/operator-query-tensors.spec.ts` | @L1 查询按需取可筛选列候选，精确查询入口关闭且不产生请求 | 5.064 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 延迟删除服务器成功后清空选择与就绪状态 | 1.105 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 延迟删除服务器失败保留选择与原设置 | 1.088 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 环境失败与状态查询异常传到顶部步骤，恢复后保留原就绪守卫 | 1.074 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 一键连接和准备部署，就绪后一次提交采集到当前部署 | 6.838 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 选服务器读取当前部署，切换后清除旧编号，脚本选择只展示文件信息 | 0.994 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 设备请求未知结果冻结正文和幂等键，明确拒绝后允许修正，切页清除密码 | 1.909 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 登录账号格式不影响共享环境和部署复用 | 1.058 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 设备状态失败后只重试GET，不要求密码或触发SSH连接检查 | 1.033 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 就绪环境重新部署必须确认，确认后也要核验容器 | 1.677 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 一键检查失败立即中止，等待中锁定表单且不复用失败就绪 | 1.099 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 版本异步到达后停止补查且不触发重新部署 | 6.632 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 刷新部署POST响应丢失后仍以相同正文和幂等键重试 | 1.318 |
| passed | `l1/inference/operator-remote-device.spec.ts` | @L1 版本补查失败不撤销已有就绪，手动仅用GET恢复 | 3.940 |
| passed | `l1/inference/operator-tensor-input-usability.spec.ts` | @L1 模糊查询可选候选或创建 Dtype，按原文提交且不混入精确条件 | 4.304 |
| passed | `l1/inference/operator-tensor-input-usability.spec.ts` | @L1 采集 Tensor 输入框就近纠错和失焦整理保留数值，非法输入不发任务 | 1.144 |
| passed | `l1/inference/operator-tensor-input-usability.spec.ts` | @L1 输入模式单击切换且两组草稿独立，未声明能力不可选Tensor | 2.154 |
| passed | `l1/inference/pd-from-runs.spec.ts` | PD 从两个真实异构性能评估运行选择配比 | 10.890 |
| passed | `l1/operations-access-ready.spec.ts` | @L1 首次进入等待慢解密和慢管理员角色查询，不提前请求 access | 4.190 |
| passed | `l1/operations-access-ready.spec.ts` | @L1 普通用户首次进入不请求 access，不产生观测接口403 | 0.871 |
| passed | `l1/operations-access-ready.spec.ts` | @L1 真实后端管理员首次进入 access 成功，且角色查询先完成 | 0.738 |
| passed | `l1/shell/backup-access.spec.ts` | @L1 备份菜单和直达页均按已确认管理员角色加载 | 1.574 |
| passed | `l1/shell/backup-access.spec.ts` | @L1 恢复固定所选版本并在轮询到期后继续查询同一操作 | 5.324 |
| passed | `l1/shell/backup-access.spec.ts` | @L1 指定表恢复按整组确认，刷新后按原编号重试且不调用全量入口 | 2.490 |
| passed | `l1/shell/backup-access.spec.ts` | @L1 恢复受理响应断开后刷新页面可查回执，且仅提交一次 | 1.722 |
| passed | `l1/shell/backup-access.spec.ts` | @L1 恢复正常受理后刷新页面可查回执，且仅提交一次 | 1.781 |
| passed | `l1/shell/dev-workbench-theme.spec.ts` | @L1 dev 场景首页与统一工作台随主题切换保留入口、布局和部署选择 | 1.835 |
| passed | `l1/shell/dev-workbench-theme.spec.ts` | @L1 dev 硬件指标菜单选中项在深色可读且切换主题不改变硬件 | 1.180 |
| passed | `l1/shell/external-http-access.spec.ts` | @L1 普通 HTTP IP 完成测试登录并读取模型编辑资产 | 1.556 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 顶栏仅保留资产管理入口，进入后默认展示模型管理 | 0.892 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 V2 首页算子与模型分层，入口不串场景（1440px） | 1.133 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 V2 首页算子与模型分层，入口不串场景（390px） | 1.136 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 V2 算子层独立展示仍遵循原有访问权限 | 0.805 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 V2 推理建模卡片进入统一工作台并默认选择 Decode | 0.954 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 V2 推理建模选择首个有权限的 optimize 模式 | 0.914 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 V2 推理建模选择首个有权限的 pd-ratio 模式 | 0.904 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 V2 所有推理模式无权限时隐藏卡片且拦截直链 | 1.447 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 原首页保留路由并以推理建模标签进入统一工作台 | 0.981 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 V2 权限加载中点击推理建模会等待后选择首个授权模式 | 0.964 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 V2 等待权限时离页会取消旧的推理建模跳转 | 0.900 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 原首页 权限加载中点击推理建模会等待后选择首个授权模式 | 0.943 |
| passed | `l1/shell/home-workbench-entry.spec.ts` | @L1 原首页 等待权限时离页会取消旧的推理建模跳转 | 0.930 |
| passed | `l1/shell/log-viewer.spec.ts` | @L1 log search reveals the last match after window growth and switches nodes | 1.323 |
| passed | `l1/shell/model-innovation-theme.spec.ts` | @L1 模型创新工作台随主站主题切换并保留草稿 | 1.341 |
| passed | `l1/shell/model-theme-flow.spec.ts` | @L1 新增模型实际页面切换深色保留布局与输入 | 0.664 |
| passed | `l1/shell/model-theme-flow.spec.ts` | @L1 编辑模型实际页面切换深色保留布局与输入 | 0.645 |
| passed | `l1/shell/model-theme-styles.spec.ts` | @L1 模型编辑和扩充的真实 scoped 样式服从共享主题，浅色与打印保持原样 | 0.498 |
| passed | `l1/shell/operator-generation.spec.ts` | @L1 算子生成先连接设备，历史模板按轮次和用例切换 | 16.114 |
| passed | `l1/shell/operator-generation.spec.ts` | @L1 算子生成历史按页加载，定时刷新保留当前页，搜索覆盖其他页 | 1.384 |
| passed | `l1/shell/operator-generation.spec.ts` | @L1 恢复会话后继续同步当前任务，切换失败不丢进度，账号过期停止所有轮询 | 1.023 |
| passed | `l1/shell/operator-generation.spec.ts` | @L1 编辑模板时失效的参考式需重填，新建任务恢复验证规格默认值 | 1.336 |
| passed | `l1/shell/pdf-canvas-theme.spec.ts` | @L1 真实 html2canvas 导出解析模型节点变量回退，保留原始字色且隔离深色页面 | 0.732 |
| passed | `l1/shell/preferences-navigation.spec.ts` | @L1 基础导航常驻、保留 V2 创新入口及键盘菜单 | 0.933 |
| passed | `l1/shell/preferences-navigation.spec.ts` | @L1 首页切换后导航和独立页按所在标签页返回，新标签页继承账号选择 | 5.335 |
| passed | `l1/shell/preferences-navigation.spec.ts` | @L1 同一浏览器中的首页选择按账号区分 | 1.806 |
| passed | `l1/shell/preferences-navigation.spec.ts` | @L1 固定显示位置不覆盖菜单权限 | 1.551 |
| passed | `l1/shell/preferences-navigation.spec.ts` | @L1 主题独立按钮、重建浏览器上下文记忆及个人偏好保存 | 2.069 |
| passed | `l1/shell/preferences-navigation.spec.ts` | @L1 管理员在二级菜单进入管理功能且返回主页不被起始页重定向 | 1.664 |
| passed | `l1/shell/preferences-navigation.spec.ts` | @L1 偏好读取缓慢不会阻塞列表或迟到覆盖本次筛选 | 1.252 |
| passed | `l1/shell/release-info.spec.ts` | @L1 版本信息当前和历史读取 | 0.753 |
| passed | `l1/shell/release-info.spec.ts` | @L1 管理员版本信息 › 编辑版本信息并恢复 | 0.857 |
| passed | `l1/shell/system-announcements.spec.ts` | @L1 系统公告从管理发布到真实账号查看、独立已读和撤回 | 5.158 |
| passed | `l1/shell/system-management.spec.ts` | @L1 管理员可在系统设置切换算子耗时预测后端 | 3.852 |
| passed | `l1/shell/system-management.spec.ts` | @L1 管理员角色恒为全部可见，切回普通角色仍可保存规则 | 1.922 |
| passed | `l1/shell/system-management.spec.ts` | @L1 系统设置按角色加载，拒绝非整数并按服务端范围保存超时 | 2.390 |
| passed | `l1/shell/system-management.spec.ts` | @L1 超时与配额加载失败后可分别重试，成功读取前不能保存 | 1.283 |
| passed | `l1/shell/system-management.spec.ts` | @L1 角色设置读取失败时禁止覆盖，重试后保存期间锁定当前角色 | 1.385 |
| passed | `l1/shell/theme-consistency-dev.spec.ts` | @L1 train 算子输入与原生分组选项随主题切换并保持编辑值 | 0.954 |
| passed | `l1/shell/theme-consistency-dev.spec.ts` | @L1 recommend 算子输入与原生分组选项随主题切换并保持编辑值 | 0.962 |
| passed | `l1/shell/theme-consistency-dev.spec.ts` | @L1 infer 算子输入与原生分组选项随主题切换并保持编辑值 | 1.053 |
| passed | `l1/shell/theme-consistency-dev.spec.ts` | @L1 硬件浮层、选中项与主按钮使用同一主题且明暗别名一致 | 2.903 |
| passed | `l1/shell/theme-consistency-dev.spec.ts` | @L1 组网测算主按钮继承统一主色并保持计算结果 | 1.699 |
| passed | `l1/shell/theme-consistency-dev.spec.ts` | @L1 公共主题适配保留 V2 场景选中态、输入与打印浅色 | 1.206 |
| passed | `l1/shell/theme-operations.spec.ts` | @L1 用户管理的角色和 Key 弹窗随主题切换，保留浅色及打印样式 | 1.265 |
| passed | `l1/shell/theme-operations.spec.ts` | @L1 版本信息卡片和表头随主题切换，编辑草稿保持不变 | 0.978 |
| passed | `l1/shell/theme-operations.spec.ts` | @L1 校准工作台隐私提示与创建弹窗保持深色可读性和输入状态 | 1.708 |
| passed | `l1/shell/theme.spec.ts` | @L1 共享主题默认浅色、持久化、跨标签页与键盘切换 | 2.553 |
| passed | `l1/shell/theme.spec.ts` | @L1 推理主题切换保持模型、负载、量化与硬件编辑流程 | 1.564 |
| passed | `l1/shell/theme.spec.ts` | @L1 训练/资产/图表共用主题且切换只写入主题偏好 | 2.686 |
| passed | `l1/shell/theme.spec.ts` | @L1 独立模型编辑页和移动端复用主题入口 | 1.144 |
| passed | `l1/shell/theme.spec.ts` | 统计图打印 › @L1 深色统计图打印使用浅色画布且结束后恢复原偏好 | 2.056 |
| passed | `l1/shell/user-management-access.spec.ts` | @L1 用户管理仅接受明确的本地初始化许可，创建后重新检查本人角色 | 3.032 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 详细看板P95复用一位小数格式和未知状态 | 0.964 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 行为筛选不支持时不给全量表格并解释恢复路径 | 1.108 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 用户行为口径显示可理解类别且不冒充真实登录 | 0.941 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 下钻 MCP/API 标签和错误码继承筛选 | 1.283 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 下钻任务到执行逐层返回保留父主题 | 1.207 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 下钻用户会话返回后保留用户选择 | 1.147 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 个人会话权限撤销后不继续展示观测内容 | 1.050 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 产品运行与洞察真实接口或未启用路径 | 0.725 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 MCP服务健康展示调用趋势和工具拆分 | 1.045 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 无权限不得展示敏感内容和入口 | 0.870 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 闭环与页面行为只展示后端聚合事实 | 1.199 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 日期竞态、筛选与实时独立口径 | 3.079 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 主题分页、排序、标签保留与Escape恢复焦点 | 1.175 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 局部失败、新鲜度和未知Worker不冒充空闲 | 0.893 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 账号切换立即清空并拒绝旧权限响应 | 1.569 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 弹窗返回保持原滚动位置 | 1.010 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 后台暂停轮询且离页后只保留轻量权限 | 1.248 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 多部门默认全量，409回首页，403撤回全部数据 | 1.275 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 R1 live刷新和全局草稿不重置主题第二页 | 1.288 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 R1 直达主题Escape只移除topic保留其他query | 0.890 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 R1 跨上海午夜点击预设刷新服务端锚点而固定日期不漂移 | 1.155 |
| passed | `l1/statistics/operations-insights.spec.ts` | @L1 R1 排序实参和200无心跳Worker未知 | 1.185 |
| passed | `l1/statistics/statistics-edge.spec.ts` | @L1 信息统计空数据态展示暂无数据 | 0.889 |
| passed | `l1/statistics/statistics-edge.spec.ts` | @L1 信息统计部分子请求失败展示降级提示 | 0.948 |
| passed | `l1/statistics/statistics-edge.spec.ts` | @L1 信息统计导出失败展示错误提示 | 0.959 |
| passed | `l1/statistics/statistics.spec.ts` | @L1 信息统计访问与导出 | 0.953 |
| passed | `l1/tasks/delete-history.spec.ts` | @L1 管理员按日期清理历史任务，保护无效输入和重复提交 | 1.788 |
| passed | `l1/tasks/inference-task-entry-time.spec.ts` | @L1 任务详情在深浅主题下分别使用对应色板 | 1.092 |
| passed | `l1/tasks/inference-task-entry-time.spec.ts` | @L1 任务管理查看结果进入新版并保留任务创建时间而非重运行时间 | 1.058 |
| passed | `l1/tasks/inference-task-entry-time.spec.ts` | @L1 恢复编辑仍可提交新任务并清理历史参数及旧任务时间 | 1.423 |
| passed | `l1/tasks/inference-task-entry-time.spec.ts` | @L1 EP=1 历史评估未记录 EPLB 时可原样重提 | 1.365 |
| passed | `l1/tasks/inference-task-entry-time.spec.ts` | @L1 EP=1 历史评估仅在 EPLB 保持缺省时免于拓扑校验 | 1.546 |
| passed | `l1/tasks/inference-task-entry-time.spec.ts` | @L1 EP=1 历史 PD 分离寻优的 null EPLB 重提时仍省略 | 1.363 |
| passed | `l1/tasks/inference-task-entry-time.spec.ts` | @L1 EP=1 历史显式开启 EPLB 即使等于默认值也必须阻止提交 | 1.088 |
| passed | `l1/tasks/inference-task-entry-time.spec.ts` | @L1 历史任务缺少创建时间时显示未记录 | 0.939 |
| passed | `l1/tasks/inference-task-entry-time.spec.ts` | @L1 PD分离策略寻优历史按持久操作展示结果和恢复编辑，权限不误用配比范围 | 3.051 |
| passed | `l1/tasks/resource-quotas.spec.ts` | @L1 管理员角色配额与搜索页额度提示 | 2.113 |
| passed | `l1/tasks/resource-quotas.spec.ts` | @L1 本地普通用户遵守管理员配置的精度校准菜单禁用 | 0.757 |
| passed | `l1/tasks/task-failure-detail.spec.ts` | @L1 失败任务详情展示结构化错误卡片 | 0.943 |
| passed | `l1/tasks/task-failure-detail.spec.ts` | @L1 任务空列表态与筛选无结果 | 0.832 |
| passed | `l1/tasks/task-failure-detail.spec.ts` | @L1 进程启动失败展示后端异常原文 | 0.956 |
| passed | `l1/tasks/task-failure-detail.spec.ts` | @L1 历史遗留失败任务展示 legacy 错误信息 | 0.981 |
| passed | `l1/tasks/task-filter-history.spec.ts` | @L1 任务管理只请求业务任务列表 | 0.678 |
| passed | `l1/tasks/task-filter-history.spec.ts` | @L1 任务筛选、详情和历史 Run | 15.187 |
| passed | `l1/tasks/task-lifecycle.spec.ts` | @L1 重跑、单删和批删 | 53.321 |
| passed | `l1/tasks/task-run-history.spec.ts` | @L1 场景下拉与表头切换前同步清除旧类型并区分观察台 | 1.181 |
| passed | `l1/tasks/task-run-history.spec.ts` | @L1 详情固定展示最新运行的时间与耗时，不再提供运行切换 | 0.956 |
| passed | `l1/tasks/task-run-history.spec.ts` | @L1 详情下载最新运行的完整结果和工件 | 0.991 |
| passed | `l1/tasks/task-run-history.spec.ts` | @L1 详情不再展示用户校准证据 | 0.925 |
| passed | `l1/tasks/task-run-history.spec.ts` | @L1 PD分离实例配置按字段对照表展示 | 0.945 |
| passed | `l1/training/batch-role-limits.spec.ts` | @L1 train normal预算缺省继承角色，显式超额阻断后可修正 | 1.230 |
| passed | `l1/training/batch-role-limits.spec.ts` | @L1 train vip预算缺省继承角色，显式超额阻断后可修正 | 1.280 |
| passed | `l1/training/batch-role-limits.spec.ts` | @L1 train admin预算缺省继承角色，显式超额阻断后可修正 | 1.263 |
| passed | `l1/training/batch-role-limits.spec.ts` | @L1 infer normal预算缺省继承角色，显式超额阻断后可修正 | 2.076 |
| passed | `l1/training/batch-role-limits.spec.ts` | @L1 infer vip预算缺省继承角色，显式超额阻断后可修正 | 2.041 |
| passed | `l1/training/batch-role-limits.spec.ts` | @L1 infer admin预算缺省继承角色，显式超额阻断后可修正 | 2.067 |
| passed | `l1/training/report-frame-layout.spec.ts` | @L1 /train/performance/model 长报告填满结果卡片且保留报告内滚动 | 1.202 |
| passed | `l1/training/report-frame-layout.spec.ts` | @L1 /train/optimize/strategy 长报告填满结果卡片且保留报告内滚动 | 1.295 |
| passed | `l1/training/report-frame-layout.spec.ts` | @L1 /v2/train/modeling 长报告填满结果卡片且保留报告内滚动 | 1.173 |
| passed | `l1/training/report-frame-layout.spec.ts` | @L1 /train/optimize/hardware 长报告填满结果卡片且保留报告内滚动 | 1.141 |
| passed | `l1/training/report-frame-layout.spec.ts` | @L1 /train/performance/op 长报告填满结果卡片且保留报告内滚动 | 1.222 |
| passed | `l1/training/report-frame-layout.spec.ts` | @L1 /infer/performance/op 长报告填满结果卡片且保留报告内滚动 | 1.165 |
| passed | `l1/training/report-frame-layout.spec.ts` | @L1 /train/compare 无嵌入报告时结果列仍与配置列对齐 | 1.093 |
| passed | `l1/training/report-frame-layout.spec.ts` | @L1 /train/optimize/spec 无嵌入报告时结果列仍与配置列对齐 | 1.236 |
| passed | `l1/training/report-frame-theme.spec.ts` | @L1 训练结果调参仅提交指定运行的改动并保留原报告 | 1.594 |
| passed | `l1/training/report-frame-theme.spec.ts` | @L1 V2 训练结果调参仅提交指定运行的改动并保留原报告 | 1.626 |
| passed | `l1/training/report-frame-theme.spec.ts` | @L1 旧版训练历史快速切换时只展示当前运行，省略运行号则读取最新运行 | 1.297 |
| passed | `l1/training/report-frame-theme.spec.ts` | @L1 estimate 嵌入报告实时切换深色，展开和打印下载保留数据 | 1.350 |
| passed | `l1/training/report-frame-theme.spec.ts` | @L1 strategy_search 嵌入报告实时切换深色，展开和打印下载保留数据 | 1.346 |
| passed | `l1/training/report-frame-theme.spec.ts` | @L1 hardware_search 嵌入报告实时切换深色，展开和打印下载保留数据 | 1.373 |
| passed | `l1/training/report-frame-theme.spec.ts` | @L1 TileSim 官方 HTML 复用屏幕主题且离线加载不依赖 CDN | 1.159 |
| passed | `l1/training/task10-layout.spec.ts` | @L1 Task10 baseline renders server frames and hides failures | 9.747 |
| passed | `l1/training/task10-layout.spec.ts` | @L1 Task10 desktop columns and responsive quant controls | 0.911 |
| passed | `l1/training/training-analysis-progress.spec.ts` | @L1 真实训练分析 baseline 进度帧与持久化结果 | 21.673 |
| passed | `l1/training/training-analysis-progress.spec.ts` | @L1 真实训练分析 compare 进度帧与持久化结果 | 30.501 |
| passed | `l1/training/training-batch-cli.spec.ts` | @L1 普通训练 CLI 配置导入、预检、导出和运行 | 7.530 |
| passed | `l1/training/training-batch-cli.spec.ts` | @L1 DeepSeek 文本训练从空白表单提交可复现的 CLI 搜索空间 | 1235.265 |
| passed | `l1/training/training-batch-experiment.spec.ts` | @L1 批量训练实验服务闭环 | 13.170 |
| passed | `l1/training/training-compare.spec.ts` | @L1 训练多硬件性能对比 | 19.833 |
| passed | `l1/training/training-hardware-search.spec.ts` | @L1 hardware 寻优校验 Top N 的整数边界 | 0.965 |
| passed | `l1/training/training-hardware-search.spec.ts` | @L1 strategy 寻优校验 Top N 的整数边界 | 0.817 |
| passed | `l1/training/training-hardware-search.spec.ts` | @L1 训练硬件寻优 | 13.766 |
| passed | `l1/training/training-multimodal-pp-submit.spec.ts` | @L1 多模态训练 PP1 与 PP8 均能提交并完成评估 | 53.476 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training strategy recompute dense-full at 1440px | 1.116 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training strategy recompute dense-attention at 1440px | 1.078 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training strategy recompute legacy at 1440px | 1.057 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training strategy recompute dense-full at 390px | 1.121 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training strategy recompute dense-attention at 390px | 1.044 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training strategy recompute legacy at 390px | 1.044 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training hardware recompute dense-full at 1440px | 0.960 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training hardware recompute dense-attention at 1440px | 0.960 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training hardware recompute legacy at 1440px | 1.063 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training hardware recompute dense-full at 390px | 0.978 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training hardware recompute dense-attention at 390px | 0.994 |
| passed | `l1/training/training-recompute-label.spec.ts` | @L1 training hardware recompute legacy at 390px | 0.995 |
| passed | `l1/training/training-strategy-search.spec.ts` | @L1 训练策略自动寻优 | 12.837 |
| passed | `l1/training/training-task-progress.spec.ts` | @L1 训练strategy真实任务进度与结果 | 17.358 |
| passed | `l1/training/training-task-progress.spec.ts` | @L1 训练hardware真实任务进度与结果 | 18.625 |
| passed | `l1/training/training-theme.spec.ts` | @L1 train 批量实验四步深色适配保持输入、编排与打印外观 | 1.359 |
| passed | `l1/training/training-theme.spec.ts` | @L1 infer 批量实验四步深色适配保持输入、编排与打印外观 | 1.291 |
| passed | `l1/training/training-theme.spec.ts` | @L1 规格寻优保留高级卸载 JSON，不显示 DMA 快捷开关 | 0.907 |
| passed | `l1/training/training-theme.spec.ts` | @L1 规格分析基线结果、SVG、旋钮与打印复用同一份数据 | 2.647 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练结果显示含光子 CostModel 占比及可搜索内核统计 | 1.241 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2首页独立训练建模入口默认进入自定义评估 | 1.056 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2训练入口选择首个授权模式 | 0.965 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2所有训练模式无权限时隐藏训练入口并拦截直链 | 2.209 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2训练入口等待权限后再确定授权模式 | 0.960 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 等待训练权限时离开首页不会迟到跳转 | 0.940 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 独立训练工作台共享负载并保留两套策略草稿，不改旧入口 | 3.286 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 多模态固定评估用手工流水编号替代组件布局并禁用不支持的 FSDP2 | 1.338 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练工作台提交通信成本版本和 Muon 显式回退配置 | 1.416 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练工作台原生展示评估并保留原始报告，自身提交不触发历史恢复 | 1.146 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练工作台寻优保留接口与无可行候选反馈 | 0.988 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2 evaluate 训练搬运：提交单方向覆盖并展示模型返回的双向时间 | 1.106 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2 optimize 训练搬运：提交单方向覆盖并展示模型返回的双向时间 | 1.071 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2 历史寻优搬运报告识别旧卸载状态 modeled | 0.949 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2 历史寻优搬运报告识别旧卸载状态 no_memory_benefit | 0.943 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2 历史寻优搬运报告识别旧卸载状态 partial_failed | 0.939 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 V2 历史搬运报告根据双向记录计算服务量并优先使用顶层状态 | 0.964 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 历史任务以持久操作类型恢复，不受错误模式参数影响 | 1.036 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 退出历史与切换恢复意图时清理任务绑定并解除只读 | 1.225 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 同一个训练任务切换run会重新加载对应执行 | 1.175 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 多模态工作负载在模式间共享并按原合同提交 | 1.243 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练能力按解析类型开放，不把迟到的 Kimi 能力套给其他模型 | 1.543 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 历史冻结模型类型优先，编辑改选时不再发送旧结构 | 1.254 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 同名训练资产精确提交，目录缺失历史资产时不替换冻结模型 | 1.263 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 多模态历史筛选恢复并进入实际寻优请求，不冒充通用 Pareto 排序 | 1.202 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 历史寻优清空高级覆盖后不把旧模型候选补回请求 | 1.455 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练寻优空间选中项随主题高亮，取消后恢复普通样式 | 1.133 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 专家外层分片候选用实际模型能力和完整策略构造请求 | 1.607 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 后端失败结果仍可展示并返回修改配置 | 1.198 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 从历史评估切到寻优不能覆盖已有搜索草稿 | 1.365 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 过期FSDP模板需明确处理，禁止静默关闭 | 1.420 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 Kimi草稿恢复后切普通模型，仍执行原模型默认值清理 | 1.368 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 多模态寻优提交节省显存的默认轴 | 1.237 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 后端判定为文本时按文本默认轴提交同名目录模型 | 1.238 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 Kimi 关闭异构流水自动寻优后可提交手动分段 | 1.492 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 Kimi 的 KCP 不可用时仍使用专用寻优空间 | 1.295 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 仅 DP1 时默认采用 ZeRO-0，显式选择随用户保留 | 1.424 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 能力服务失败时不得静默丢弃草稿中的FSDP模板 | 1.323 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练工作台不会绕过旧寻优权限 | 1.657 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练任务运行期间不允许切换模式 | 1.245 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练工作台 evaluate 可切换默认通信档位 | 0.949 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 训练工作台 optimize 可切换默认通信档位 | 0.946 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 恢复历史通信表后按原表显示并重新提交 | 1.159 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 切换通信表后拦截冲突档位，重选后可提交 | 1.265 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 寻优切换通信表时核对继承的基本档位 | 1.157 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 清空高级覆盖切回默认表时拦截不兼容的基本档位 | 1.395 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 evaluate 切换模式保留基础页和卡数，实际提交采用新集群规模 | 1.204 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 optimize 切换模式保留基础页和卡数，实际提交采用新集群规模 | 1.208 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 逐键填写集群规模不按中间值永久缩减并行度 | 0.972 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 总览同时显示跨分区错误且每条只出现一次，修复一项保留其余错误 | 1.445 |
| passed | `l1/training/training-workbench.spec.ts` | @L1 硬件寻优同页切换历史任务后恢复 Top N，保留多模态模型与负载再提交 | 1.251 |
| skipped | `l2/shell/observability.spec.ts` | @L2 显式开启时首页发送受控浏览器采集批次 | 0.000 |
| skipped | `l2/shell/observability.spec.ts` | @L2 真实后端接受首页浏览器采集批次 | 0.000 |

## 接口响应时延观测（不阻断）

- 阈值：500ms
- 已记录接口请求：11535
- Warning：6

| 状态 | 方法 | 接口 | HTTP | 耗时（ms） | 用例 |
| --- | --- | --- | ---: | ---: | --- |
| warning | GET | `/api/calibrations/versions/851a642dc92c418997eae28e3ac5a716` | 200 | 3264.0 | @L1 Profiling迟到打开版本响应不覆盖较新的构建候选 |
| warning | GET | `/api/jobs/40-1` | 200 | 1278.0 | @L1 推理硬件性能对比 |
| warning | POST | `/api/infer/simulate` | 202 | 660.0 | @L1 MiniMax-H3 PP2 真实任务返回两个 stage 并展示去噪结果 |
| warning | GET | `/api/settings` | 200 | 646.0 | @L1 模型初始化完成前不可输入且加载后保存名称不丢失 |
| warning | GET | `/api/assets/models` | 200 | 645.0 | @L1 模型初始化完成前不可输入且加载后保存名称不丢失 |
| warning | GET | `/api/settings` | 200 | 643.0 | @L1 模型初始化完成前不可输入且加载后保存名称不丢失 |


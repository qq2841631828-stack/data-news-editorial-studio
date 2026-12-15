# Data News Output Schema

根据本次委托选择需要的审核内容和交付证据。审核记录放草稿或独立清单，正文只讲选题。不要为了填表给用户追加审批环节。调试图默认仅供内部验证，不进用户预览。

## 通用审核稿

### A. 项目摘要

- 主题与作品形态
- 目标读者与发布场景
- 一句话中心判断
- 当前状态：`RESEARCH`、`DRAFT`、`NEEDS_REVIEW`、`READY` 或 `DELIVERED`

### B. 选题与叙事

- 选题价值与信息增量
- 沿用已指定标题，选题阶段按实际需要提供有明显区分的候选
- 文章结构与各模块职责
- 完整文案或用户指定深度的文案版本

### 原稿与改动对照（有原稿或修改任务时）

内部逐项记录，交付时只突出影响用户判断的变化。表格可与图表目录合用。

| 原稿位置或配图编号 | 必保事实、例子或意图 | 处理方式与理由 | 最终位置或对象 | 核对结果 |
|---|---|---|---|---|
| 章节、段落或图号 | 区分实测数据、定性描述与建议 | 沿用、润色、合并、定性替代、待核或按授权删减 | 标题、纵向区间或对象 ID | 已核对或缺口 |

同一画面可承接多条建议，保留原编号。合并后逐条反查，未采集的数据不能填零。改稿记录内容基准、视觉基准、用户要求、保留项、联动调整原因及前后对照位置。缩略构图稿和跨段截图归入项目草稿。

### C. 数据来源总表

每条关键数据列出：

| 字段 | 内容 |
|---|---|
| data_id | 唯一编号 |
| claim | 支撑的结论 |
| value | 数值与单位 |
| period | 数据时间 |
| geography | 地域范围 |
| sample | 样本与对象 |
| definition | 统计口径 |
| source | 来源机构与原始标题 |
| published_at | 发布时间 |
| source_url | 原始链接 |
| freshness | 新鲜度状态 |
| usability | `CONFIRMED`、`NEEDS_REVIEW`、`SOURCE_CONFLICT` 或 `REJECTED` |

### D. 一图一口径映射

按图号列出结论、数据、口径、来源、是否跨来源、可比性判断和限制。不可比的数据不得被标记为 `READY`。

### E. 图表目录与单图设计卡

每张图包含：

- 图号与所属模块
- 结论式标题与口径副标题
- 图表类型与视觉母版
- 完整锁定数据
- 重点数字与编辑动作
- 来源备注
- Image-2 视觉资产需求
- 数据核验状态与视觉核验状态

### F. Visual Style Lock

完整列出画布、网格、背景、配色、字体、图表语法、插画、装饰、来源样式、参考图使用范围和禁用项。

### G. 质检结果

- 数据与口径检查
- 文案与结论检查
- 视觉层次、题材辨识度、叙事连续性和系列一致性，独立于对象编辑和尺寸检查
- 尺寸、清晰度与导出检查
- 未解决问题和需要用户决定的事项

## 长图型交付规范

用户选择长图型或超长数据新闻时，本节为强制规范。

### 1. 必交成品

1. **一张完整长图母版**：优先 PNG，建议宽度 2160px，高度按内容自适应，作为 2× 高清母版。
2. **发布副本**：需要平台发布时，从母版高质量缩放为 1080px 宽；不得用发布副本反向放大生成母版。
3. **交付清单与 QA 记录**：写明尺寸、格式、文件大小、数据核验、100% 检查、200% 检查、接缝检查和视觉一致性结果。

各内部模块和单独视觉资产属于过程件，除非用户要求，不作为最终长图分开交付。最终成品必须是一张连续图片。

### 2. 母版要求

- `format`: 默认 `PNG`；除非用户明确要求，不以有损 JPEG 作为唯一母版。
- `width`: 优先 `2160px`。
- `height` 由实际文案、图表和过渡决定，不为凑固定高度压缩字号。
- `scale`: `2x_master`。
- `color`: 全篇采用同一色彩空间，同一背景区域保持相同色值，保留设计指定的转场。
- `text`: 标题、正文、关键数字、标签和来源在最终画布中以真实文字排版后再栅格导出。
- `seams`: 无可见拼接缝、色差、边距跳变、字体跳变或内容截断。

### 3. 明确禁止的交付路径

- 不交付 Word 排版长图。
- 不把 Word 当作长图源文件或母版。
- 不采用“Word → PDF → 渲染页面 → 拼成长图 PNG”。
- **PDF 路径当前搁置**：不作为长图中间件，不作为默认交付物，也不把 PDF 页面拼接结果作为长图方案。
- 不把 4–6 张模块图、分页文件或多张截图冒充“一张完整长图”。
- 不把“已导入可画”或“可画页数正确”当成交付完成；默认采用可画前先通过代表模块的编辑能力、正式导出与清晰度实测。

若用户另外要求 DOCX，它是独立报告交付物，不参与长图生产。若用户以后重新要求 PDF，先把它作为独立实验项验证稳定性，再决定是否恢复相关交付规范。

### 4. 长图交付清单模板

```yaml
output_mode: long_infographic
status: NEEDS_REVIEW
master:
  file: <name>_long_infographic_2x.png
  format: PNG
  width_px: 2160
  height_px: <actual>
  scale: 2x_master
publish_copy:
  file: <name>_long_infographic_1080.png
  width_px: 1080
  height_px: <actual>
  status: PROVIDED | NOT_REQUESTED
modules:
  count: <actual>
  delivery_role: INTERNAL_ONLY
source_canvas:
  format: <actual editable format>
  status: PROVIDED | RETAINED | NOT_AVAILABLE
layout_tool:
  name: <actual tool or workflow>
  long_canvas_validation: NOT_TESTED
  note: Canva target; record tested import route and actual object editability
qa:
  source_coverage: NOT_TESTED
  revision_scope: NOT_TESTED
  narrative_continuity: NOT_TESTED
  asset_edges: NOT_TESTED
  edit_groups: NOT_TESTED
  locked_data_check: NOT_TESTED
  style_lock_check: NOT_TESTED
  full_overview_check: NOT_TESTED
  original_100_percent_check: NOT_TESTED
  zoom_200_percent_check: NOT_TESTED
  seam_check: NOT_TESTED
  source_legibility_check: NOT_TESTED
```

### 5. 长图 QA 证据

只对已核实且有证据的项目标记 `PASS`。无对应任务才可写 `NOT_APPLICABLE` 并注明原因。必需项未测、失败或原稿缺口未解决时不标记 `READY`。

交付说明必须明确记录：

- 实际像素尺寸与文件格式。
- 全图概览是否存在节奏、密度或风格断裂。
- 100% 原尺寸下，标题、正文、关键数字、标签、单位和来源是否逐项清晰。
- 200% 放大下，是否出现文字锯齿、生成式错字、压缩伪影、色差或拼接缝。
- 锁定数值、单位和图形比例是否按实际图表逐项复核。
- 参考图是否仅按声明范围使用，未污染 `Visual Style Lock`。

任何一项失败，总状态改为 `NEEDS_REVIEW`。数据和视觉失败分别在对应质检记录中标注 `IMAGE_DATA_VALIDATION_FAILED` 或 `VISUAL_QA_FAILED`。返工后重新导出；不得只在说明中承认问题后仍标记 `READY`。

## SVG / 可画交付补充

用户选择 AI → SVG → 可画时，以下内容与对应作品形态的交付要求同时适用：

- `source_svg`：保留真实文字和精确几何的完整 SVG 母版、必要的模块 SVG。
- `assets`：独立 AI 插画、照片与纹理素材；标明混合母版中的位图部分。
- `objects`：对象清单、锁定文案、图表原始数据以及对应可画对象 id（取得后填写）。
- `canva_design`：目标平台、可访问设计链接、实际尺寸与模块顺序；用户要求进入可画时必交。
- `import_adapter`：实际使用 `direct_svg`、`svg_assets_native_text` 或 `svg_native_pptx`；使用 PPTX 适配时提供该文件。
- `editability`：分别说明文字、独立图形、插画移动和原生图表数据联动的实测能力，不笼统写“全部可编辑”。
- `preview_and_export`：导出代表模块与最终完整长图，记录尺寸、文件大小和全图/100%/200% QA。

```yaml
workflow: ai_visual_svg_canva
status: NOT_REQUESTED | SOURCE_READY | AWAITING_CANVA_VALIDATION | READY | DELIVERED
svg_master:
  file: <actual file>
  text_objects: true
  data_geometry: VERIFIED
  raster_layers: <actual layer list or none>
canva:
  platform: canva.cn | canva.com
  design_url: <actual URL or not yet available>
  canvas_px: <actual width x height>
  downloaded_png_px: <measured width x height or NOT_TESTED>
  compared_to_master: NOT_TESTED
  restored_after_test: NOT_TESTED
  import_route: direct_svg | svg_assets_native_text | svg_native_pptx
  validation_date: <actual date or not tested>
editability:
  native_text_edit: PASS | FAIL | NOT_TESTED
  independent_shape_edit: PASS | FAIL | NOT_TESTED | NOT_REQUESTED
  image_layer_move: PASS | FAIL | NOT_TESTED | NOT_REQUESTED
  native_chart_data_update: PASS | FAIL | NOT_TESTED | NOT_REQUESTED
export:
  dimensions_check: PASS | FAIL | NOT_TESTED
  original_100_percent_check: PASS | FAIL | NOT_TESTED
  zoom_200_percent_check: PASS | FAIL | NOT_TESTED
  seam_check: PASS | FAIL | NOT_TESTED | NOT_REQUESTED
```

母版可编辑、PPTX 对象可编辑和可画对象可编辑是三项独立事实，不能互相替代。只交付 PNG 不算完成 SVG / 可画可编辑交付；只交付多张模块也不算完成连续长图。只要求本地文件时平台状态记为 `NOT_REQUESTED`。要求可画且账号或平台验证尚未完成时，保留源文件，报告 `AWAITING_CANVA_VALIDATION` 及具体待测项。

## 其他形态的最小交付

### 一张大海报型

- 单一完整画布母版与发布副本。
- 数据来源、口径映射、Visual Style Lock 和原尺寸检查结果。
- 不拆成交付多张指标卡。

### 链接型

- 可访问链接或本地可运行成品。
- 页面结构、交互说明、数据来源和设备适配范围。
- 对关键交互、移动端阅读、加载失败和数据准确性进行实际检查。

## 文件命名

建议使用稳定、可识别的命名：

- `<topic>_long_infographic_2x.png`
- `<topic>_long_infographic_1080.png`
- `<topic>_data_sources.md` 或用户指定格式
- `<topic>_review_manifest.md`

不要用 `final_final`、`new2` 等不可追踪命名。

## 完整 AI 设计稿与排版验收证据

新建长图/海报的制作记录至少包含实际生图工具/模型依据、提示输入、逐模块完整设计稿、清理后素材、对应重建结果及必要的构图调整说明。设计稿、SVG母版和目标编辑器最终导出按文件哈希绑定，历史小样不代替当前成品。

排版记录逐项列出 `PASS`、`FAIL`、`NOT_TESTED` 或 `NOT_APPLICABLE`：共同对齐线、单位并排基线、图旁注释、环图标题居中、环内边距、遮挡/贴边、水平线/圆形/数据比例、设计稿构图保留。没有对应对象时填写 `NOT_APPLICABLE` 并说明原因；不得用它掩盖未完成测试。`NOT_TESTED`不能当作通过；有失败项不得进入`READY`。只读审核、单纯改文案或已有对象的位置修改不强制重新生图。

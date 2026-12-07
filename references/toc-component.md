# 目录导航自动创建（2026-12-07 实测）

## 能力与适用时机

普通直播、高净值直播和活动文字稿共用。正文 H1/H2 整理好后，在文档标题下、正文第一块的位置创建一个原生「目录导航」组件。标题修改后组件自动同步，无需删除重建。

`docs +fetch --detail full` 把它显示为 `<readonly-block type="isv">`，但原生 Docx API 返回的是 `block_type: 40` 的 `add_ons`。这是 XML 编辑能力与原生接口的差异，不是目录无法自动创建。

## 先查重，再创建

1. 以 `--as user` 读取目标文档。扫描 `docs +fetch --detail full` 中已有的 `readonly-block type="isv"`，对候选块调用下方 GET 核对；也可通过原生块列表接口分页读全后筛选。只有 `add_ons.component_type_id` 等于下面的目录组件类型才算已有目录，其他小组件不能算。
2. 已有目录时复用，不再 POST。位置不对可用 `docs +update --command block_move_after` 定点移动，保留正文、图片和批注；不做全文 overwrite。
3. 没有目录时，在文档根块下新增，`index: 0` 表示正文最前面（不替换文档标题）。以下组件类型与配置取自 396 期已有目录，并已在独立文档中实际验证。`record` 必须是 JSON **字符串**，不能是对象；`ignoreCataLogRecordIds` 保持空数组，不能复用其他文档隐藏标题的 ID。

```bash
# doc_id 为当前目标文档 token；根 block_id 与 doc_id 相同。
lark-cli api POST "/open-apis/docx/v1/documents/${doc_id}/blocks/${doc_id}/children" \
  --as user --data '{"index":0,"children":[{"block_type":40,"add_ons":{"component_type_id":"blk_637dcc698597401c1a8fd711","record":"{\"ignoreCataLogRecordIds\":[],\"isShowAllLevel\":true,\"showCataLogLevel\":3,\"viewType\":\"normal\"}"}}]}'
```

上述配置采用普通目录视图、显示全部标题层级。`isShowAllLevel: true` 时不要把 `showCataLogLevel: 3` 误解为只显示三级。

## 回读与失败处理

- 检查 `ok == true`，记录返回的 `data.children[0].block_id`；再 GET 核对 `block_type`、组件类型及配置，随后 fetch 确认它在正文开头且没有重复目录。

```bash
lark-cli api GET "/open-apis/docx/v1/documents/${doc_id}/blocks/${toc_block_id}" --as user
lark-cli docs +fetch --doc "$doc_id" --detail full --as user
```

- 首次接入、新环境或组件配置变化时，用浏览器确认正文中的目录能展示实际 H1/H2，不能把左侧大纲或一个空白块当作组件验证成功。浏览器检查可使用 `tabbit`；不要仅因页面初次加载为空就重建组件。
- 本次已验证标题变更自动同步。日常处理反馈只修改正文标题，保留目录块；不需要为同步目录重建正文。
- POST 超时或响应不明确时，先回读目标文档查重，不能直接重发。权限不足、组件不可用或验证失败时，保留已完成的文字稿，在私聊知会中说明具体错误和“目录待补”，再提示手动添加。

## 实测依据

- 测试环境：`lark-cli 1.0.88`，当前用户身份；无需升级 CLI。
- [独立测试文档](https://epndqwwg0a.feishu.cn/docx/G1zGdLFuNovQpRx8WBLcb3fLnkc)，目录块 `doxcn6aGybaDhnsU2nipH1Y7wxf`。这是验证记录，后续任务不能向它写正式文字稿。
- POST 创建成功（revision 4），GET 回读成功；浏览器确认正文顶部显示三个 H1 及一个 H2。
- 通过 `str_replace` 修改 H2 后（revision 5），浏览器读取目录组件 iframe，已自动出现新标题“1. 目录创建及标题同步已验证”。点击目录项已执行，但本次未充分验证滚动落点，不把点击执行成功当作跳转验证通过。
- [官方创建块接口](https://open.feishu.cn/document/server-docs/docs/docs/docx-v1/document-block/create)；[官方块数据结构](https://open.feishu.cn/document/docs/docs/data-structure/block)。CLI 未注册 `docx` service 时，用这些官方规范核对参数后走 `lark-cli api`，不虚构 schema 命令。

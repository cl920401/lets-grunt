# Lite-CRMA: from one sentence to a signed APK

1. In a fresh project, start Plan with `$lg-plan 我想做个小工具，把客户拜访记录存进 Excel。`
2. Answer the real trade-offs in one batch. This run clarified whether to append or export, who uses it, and which fields belong in the sheet. The proposal was one user, one Android phone, no network or sharing. Date, customer and notes were required; a next action could be blank.
3. Review the proposal and authorize the intended build. The implementation used one app-private workbook and a read-only handoff to an offline spreadsheet viewer. There was no import, shared directory picker or speech feature. Begin with a known delivery toolchain, not a promise that every environment can build.
4. Verify the actual signed artifact. An initial set of eight host checks missed a false-success defect: the previous save receipt could be mistaken for a new save. The independent review reproduced it, the fix passed a targeted regression, and the emulator repeated the affected recovery path.
5. In the actual Android app while offline, save a synthetic visit, close and reopen the app, submit a second with the optional field empty, then choose View Workbook and open it in LibreOffice Viewer. Check four headers and exactly two data rows. The first row remains intact; the second row's last cell is empty; reopening or viewing does not append another row. An independent XLSX readback verifies literal values and the same file hash before and after the viewer. The signed APK tested in this run was `7594789e5e951daca9d01d7da5896b80774afd4f790cf7c7b605173ebaadf9a4`.

This is evidence from an isolated Android API 36 ARM64 emulator, not a claim about physical devices, Microsoft Excel, all Android versions, arbitrary workbook formats, or speech recognition. The raw private session and APK are not distributed with this repository.

## 中文

1. 在一个新项目里输入：`$lg-plan 我想做个小工具，把客户拜访记录存进 Excel。` 不喂完整规格，也不需要一个额外的 bot。
2. 一轮问答就三个取舍：直接追加还是汇总导出、谁用、记录哪些字段。确认首版是一个人在 Android 手机上离线使用，不共享；日期、客户、沟通要点必填，下一步行动可空。
3. 看完方案再授权写代码。产物是应用私有的单个工作簿，可交给离线表格应用只读打开，不做原表导入、系统选目录或语音。先核对交付环境，再承诺可跑的范围。
4. 独立复验不只看测试全绿。第一版八个宿主检查全绿，但实测复现了旧回执把下一笔误报成已保存。修完补针对性回归，并在 Android 上复验受影响的恢复路径。
5. 从最终签名 APK 断网录入，保存第一笔后退出重开，再追加第二笔并留空最后一列。点「查看工作簿」，用 LibreOffice Viewer 离线打开同一个文件。检查四个表头、两行、原记录保留、第二行末项为空，重开和查看不增行。另独立回读 XLSX，确认精确文本和查看前后文件哈希一致。

范围：Android API 36 ARM64 隔离模拟器。未验证实体机、微软 Excel 客户端、任意工作簿导入或语音。公开仓库不含原始私聊和 APK。

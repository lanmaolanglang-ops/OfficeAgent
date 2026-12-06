# OfficeAgent 项目进度

更新于 2026-12-06。

## 当前版本

- **0.52.0** 已在 2026-09-16 发布 Windows x64 安装包。此版本加入自定义语言模型及图像提供者、动态模型发现、指令型 Skills 和桌面原生下载。[GitHub Release](https://github.com/lanmaolanglang-ops/OfficeAgent/releases/tag/officeagent-rc-release-chain-eac0296-20260907)
- `main` 上的最新代码修复是 `e29f2d4`，用于改善 0.52.0 全新安装时的持久化稳定性，并补充原子写入回归测试。同步前已核对本机与 GitHub 的代码提交一致。
- 已发布版本的 GitHub 标签指向 `eac0296`，早于 `main` 上的上述修复。本次同步仅核对源码与发布记录，安装包仍使用现有 Release 的附件。

## 待推进

- GitHub CI 的 Python 3.12 `mypy` 检查报告了四处缺少类型标注，涉及两份数据库迁移和健康检查路由。Windows 发布链检查随后跳过。[CI 记录](https://github.com/lanmaolanglang-ops/OfficeAgent/actions/runs/47602928694)
- 完善 Windows 安装包签名与分发流程。
- 改进复杂 PPT 排版和长表格续页，继续扩充已验证的模型提供者与配置模板。

详见 [README](../README.md) 中的已知限制和路线图。

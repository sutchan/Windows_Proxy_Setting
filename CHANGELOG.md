# Changelog

本项目所有重要变更均记录于此文件。

格式参考 [Keep a Changelog](https://keepachangelog.com/)，版本号遵循 [SemVer](https://semver.org/)。

## [Unreleased]

### 文档
- 重写 README 中英文文档，统一脚本文件名并补全功能说明
- 新增菜单说明、使用示例与排错章节
- 新增 MIT LICENSE 文件

## [2.0] - 2026-08-13

### 新增
- 分协议代理设置（HTTP / HTTPS / SOCKS）
- 一键重置代理（清除全部配置）
- 查看当前设置（代理状态、地址、PAC、例外）
- 操作日志记录（`%SCRIPT_NAME%.log`）
- 语言自动检测（基于系统 LCID 切换中英文）
- 管理员权限检查（未通过则提示退出）

### 变更
- 切换为 UTF-8 编码（`chcp 65001`）以支持中文显示

## [1.0] - 初始版本

### 新增
- 基础的启用/关闭系统代理功能
- 刷新 DNS 缓存
- 简单命令行交互

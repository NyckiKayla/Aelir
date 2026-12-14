# Aelir

Aelir 项目聚合索引仓。本仓只登记各子仓的位置、角色与固定指针，**不存放源码本体**；源码在各自独立子仓，以 git submodule 挂到对应路径。

- 机器可读注册表：[`registry.json`](registry.json)（权威来源）
- 索引规范：[`docs/REGISTRY-SPEC.md`](docs/REGISTRY-SPEC.md)
- 下表由 `registry.json` 派生，不手写额外条目。

## 子仓索引

| 路径 | 角色 | 名称 | 语言 | 许可 | 状态 | 测试 | 远端 |
|---|---|---|---|---|---|---|---|
| `stage0` | compiler | 一级编译器（S0 手写汇编） | asm | AL-2.6 | passing | 13 通过 / 0 失败 | [Aelir-Stage0](https://github.com/NyckiKayla/Aelir-Stage0) |

## 克隆

```sh
git clone --recursive git@github.com:NyckiKayla/Aelir.git
```

未带 `--recursive` 时，补拉子模块：

```sh
git submodule update --init --recursive
```

# pairwise-image-superres-restore

## 领域

应用开发

## 主题

图像超分与老照片修复

## 说明

人脸按身份、放大按目标、取消按原图保护。

## 目录

- `ai/__init__.py`
- `ai/superres.py`：15 个待实现函数，当前全部抛出 `NotImplementedError`
- `tests/test_superres.py`：15 个参数化用例
- `conftest.py`：把仓库根目录加入 `sys.path`

## 运行

```bash
python -m pytest -q
```

初始状态：15 个用例全部失败。

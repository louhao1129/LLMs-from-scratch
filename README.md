# 下载

**nvidia-smi**：查看驱动和cuda版本

其中， `Driver Version`后面是驱动版本，这个当然越高越好，越高的版本有可能支持更高的CUDA版本；`CUDA Version`后面是支持的最高CUDA版本。也就是说本机安装的CUDA版本不能高于此版本。

torch 已经自带适配的cuda版本，所以关键是驱动器要支持，通过下面的网址查看驱动器支持的最高cuda版本，然后下载对应的torch库

对于cuda121使用

`pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu121`

[CUDA Toolkit 13.0 更新 1 - 发布说明 — Release Notes 13.0 文档 --- CUDA Toolkit 13.0 Update 1 - Release Notes — Release Notes 13.0 documentation](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html)


注意下载之前先开启代理

```
source /data/share/nas1/clks/config/proxy/clash-local.proxyrc
```

# 测试深度学习库

1. 在本虚拟环境中，使用 `python`命令进入python控制台
2. 导入pytorch包，并验证cuda是否可用

```python

import torch
print(torch.__version__)
print(torch.cuda.is_available())  # 检查 GPU 支持

```

3. python控制台输出 `True`，则GPU可用，环境安装完毕

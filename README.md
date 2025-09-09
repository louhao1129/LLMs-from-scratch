# 下载

**nvidia-smi**：查看驱动和cuda版本

其中， `Driver Version`后面是驱动版本，这个当然越高越好，越高的版本有可能支持更高的CUDA版本；`CUDA Version`后面是支持的最高CUDA版本。也就是说本机安装的CUDA版本不能高于此版本。

```
source /data/share/nas1/clks/config/proxy/clash-pub.proxyrc
```

# 测试GPU是否可用

1. 在本虚拟环境中，使用 `python`命令进入python控制台
2. 导入pytorch包，并验证cuda是否可用

```python

import torch
torch.cuda.is_available()

```

3. python控制台输出 `True`，则GPU可用，环境安装完毕

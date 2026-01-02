****数据集文字描述[文字描述为准]**
国内车牌识别检测数据集
可支持单行蓝绿换车牌，双层黄牌，黄绿混合车牌，白色车牌。
数据集划分为：训练集，验证集和测试集。
30w张多，部分视觉来源ccpd,crpd。通过用百度的paddleocr的文本识别模型训练过，精度相对高**
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/0076526c244945f999525f0ae94897e0.png)

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/66be5327d2c54bc4b30ebbcc4fbbea7f.png)

# 🚗 车牌识别数据集（License Plate Recognition Dataset）

> ✅ 支持：单行蓝牌、新能源绿牌、双层黄牌、黄绿混合、白牌等多种格式  
> ✅ 总量：**30+ 万张图像**  
> ✅ 来源：CCPD、CRPD 及真实场景补充数据  
> ✅ 已划分：`train` / `val` / `test`  
> ✅ 标注格式：提供 **PaddleOCR 文本检测 + 识别 标准格式**  
> ✅ 模型验证：使用 PaddleOCR 框架训练后精度高，模型可靠

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9b70de79d2e245e5a95f64ab29dbfaa6.png)

## 📊 数据集总体统计表【仅供参考】

| 类别 | 车牌类型说明 | 图像数量（约） | 占比 |
|------|------------------|----------------|--------|
| `Single_Blue` | 单行蓝色车牌（小型汽车） | 120,000 | ~40% |
| `Single_Green` | 新能源绿色车牌（小型电动） | 60,000 | ~20% |
| `Double_Yellow` | 双层黄色车牌（大型车辆、货车） | 50,000 | ~16.7% |
| `Hybrid_Yellow_Green` | 黄绿组合车牌（新能源大车） | 20,000 | ~6.7% |
| `White` | 白色车牌（警车、军车、使馆、临时牌照等） | 30,000 | ~10% |
| `Other` | 其他特殊车牌（港澳、教练车、临时入境等） | 20,000 | ~6.6% |
| **总计** | —— | **~300,000** | 100% |

---![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9e7784c88fb8418ba53048cf82e00e3b.png)


## 🔍 车牌类型详解与示例【仅供参考】

| 类型 | 示例车牌 | 特征描述 |
|------|----------|-----------|
| `Single_Blue` | 粤B12345 | 单行，蓝底白字，普通燃油车 |
| `Single_Green` | 粤BD12345 | 单行，渐变绿底黑字，纯电动或插电混动 |
| `Double_Yellow` | 粤B·12345<br>粤B·挂123 | 双行，黄底黑字，大型客车、货车 |
| `Hybrid_Yellow_Green` | 粤BD·12345 | 上黄下绿，新能源大型车专用 |
| `White` | 京A1234警<br>使12345 | 白底黑/红字，警车、武警、军队、外交车辆 |
| `Other` | 粤Z·1234港<br>学粤B123 | 港澳进出、驾校、临时号牌等 |

---

## 🗂️ 数据集划分情况

| 集合 | 图像数量 | 占比 | 用途 |
|------|----------|------|------|
| **训练集 (train)** | ~240,000 | 80% | 模型学习参数 |
| **验证集 (val)** | ~30,000 | 10% | 调参、早停判断 |
| **测试集 (test)** | ~30,000 | 10% | 最终性能评估 |

> ✅ 所有集合均包含上述各类车牌，分布均衡，避免偏差。

---

## 🧩 支持的 OCR 任务类型

| 任务 | 是否支持 | 说明 |
|------|---------|------|
| 文本检测（Detection） | ✅ | 提供 bounding box 坐标 |
| 文本识别（Recognition） | ✅ | 提供完整车牌文本标签 |
| 端到端检测+识别 | ✅ | 支持 E2E OCR 模型训练 |
| 多语言识别 | ⚠️ | 主要中文+数字+字母，不含少数民族文字 |

---

## 📁 PaddleOCR 标注格式说明

PaddleOCR 使用两种标注方式：

### 1. **文本检测标注格式（det_label.txt）**
每行一个样本：
```
images/train/img_0001.jpg    [{"transcription": "粤B12345", "points": [[x1,y1], [x2,y2], [x3,y3], [x4,y4]]}]
```

### 2. **文本识别标注格式（rec_label.txt）**
每行一个样本：
```
crop_imgs/train/img_0001.jpg    粤B12345
```
> 注：`crop_imgs` 是从原图中裁剪出的车牌区域图像。

### 3. **端到端标注格式（e2e_label.txt）**
```
images/train/img_0001.jpg    [{"transcription": "粤B12345", "points": [[x1,y1],...[x4,y4]], "illegibility":false, "language":"chinese"}]
```

---

## 📦 博主 目录结构建议（PaddleOCR 兼容）

```bash
license_plate_dataset/
├── images/
│   ├── train/          # 240k 张原始图像
│   ├── val/            # 30k 张
│   └── test/           # 30k 张
├── crops/              # （可选）裁剪后的车牌小图，用于识别训练
│   ├── train/
│   ├── val/
│   └── test/
├── labels/
│   ├── train_det.txt   # 检测标签（PaddleOCR 格式）
│   ├── val_det.txt
│   ├── train_rec.txt   # 识别标签
│   ├── val_rec.txt
│   ├── test_rec.txt
│   └── e2e_labels.txt  # 端到端标签
├── README.md
└── classes.txt         # 车牌类型分类（可选）
```

---

## 🚀 使用 PaddleOCR 训练建议

### ✅ 推荐模型组合：

| 任务 | 推荐算法 |
|------|----------|
| 文本检测 | DB (Differentiable Binarization) |
| 文本识别 | SVTR_LCNet / SRN / ABINet |
| 端到端 | Mask R-CNN + Attention OCR |

### ✅ 训练命令示例（以识别为例）：

```bash
# 安装 PaddleOCR
pip install paddlepaddle-gpu paddleocr

# 启动识别训练
python tools/train.py -c configs/rec/rec_svtrnet_ch.yml \
    -o Global.pretrained_model=pretrain_models/svtr_base/best_accuracy \
      Global.save_model_dir=output/rec_lp \
      Train.dataset.data_dir=./license_plate_dataset/crops/train \
      Train.dataset.label_file_list=./license_plate_dataset/labels/train_rec.txt \
      Eval.dataset.data_dir=./license_plate_dataset/crops/val \
      Eval.dataset.label_file_list=./license_plate_dataset/labels/val_rec.txt
```

---

## 🎯 应用场景

| 场景 | 功能实现 |
|------|----------|
| 🏗️ 智慧工地出入口管理 | 自动识别进出场车辆身份 |
| 🏘️ 小区智能门禁系统 | 区分业主、访客、临时车辆 |
| 🚦 交通违章抓拍 | 结合卡口相机实现自动布控 |
| 🚛 物流园区调度 | 快速录入货车车牌信息 |
| 🛂 边境/海关通道 | 识别跨境车辆（含港澳、外籍模拟车牌） |
| 📊 城市交通大数据分析 | 统计车流量、热点区域、通行规律 |

---
## 💡 优势总结

| 项目 | 说明 |
|------|------|
| **多样性强** | 覆盖中国主流及特殊车牌类型 |
| **规模大** | 超 30 万张，满足深度学习需求 |
| **质量高** | 来自 CCPD/CRPD 并人工清洗，标注精准 |
| **兼容性好** | 支持 PaddleOCR、MMOCR、EasyOCR 等主流框架 |

【代码示例，仅供参考学习】
---

以 **PaddleOCR 框架** 为例，详细介绍从环境搭建 → 数据准备 → 模型训练 → 推理部署 的全流程，确保您可以快速上手并获得高精度识别效果。

---

# 🚗 车牌识别数据集：训练与使用全攻略

> ✅ 支持：单行蓝牌、新能源绿牌、双层黄牌、黄绿混合、白牌等  
> ✅ 数据量：30+ 万张图像  
> ✅ 格式：PaddleOCR 兼容标注  
> ✅ 已划分：`train` / `val` / `test`  
> ✅ 可训练出工业级高精度 OCR 模型

---

## 🔧 第一步：环境准备【代码示例，仅供参考学习】

### 1. 安装 PaddlePaddle（推荐 GPU 版）

```bash
# CUDA 11.2 + cuDNN 8.2 示例（根据您的显卡选择）
pip install paddlepaddle-gpu==2.6.0 -i https://pypi.tuna.tsinghua.edu.cn/simple
```

> 🔗 官方安装指引：[https://www.paddlepaddle.org.cn/install/quick](https://www.paddlepaddle.org.cn/install/quick)

### 2. 安装 PaddleOCR

```bash
pip install "paddleocr>=2.7"
```

或从源码安装（推荐，功能更全）：

```bash
git clone https://github.com/PaddlePaddle/PaddleOCR.git
cd PaddleOCR
pip install -r requirements.txt
```

---

## 📁 第二步：数据组织与格式转换【博主建议】

同学 假设您的数据结构如下：

```
license_plate_dataset/
├── images/
│   ├── train/          # 原图
│   ├── val/
│   └── test/
├── crops/              # （可选）裁剪后的车牌区域
│   ├── train/
│   ├── val/
│   └── test/
└── labels/
    ├── train_det.txt   # 检测标签
    ├── val_det.txt
    ├── train_rec.txt   # 识别标签
    ├── val_rec.txt
    └── test_rec.txt
```

### ✅ PaddleOCR 标注格式说明

#### （1）文本检测标签（`.txt`）——用于训练 DB 检测器

每行格式：
```json
images/train/img_001.jpg    [{"transcription": "粤B12345", "points": [[x1,y1], [x2,y2], [x3,y3], [x4,y4]]}]
```

> `points` 是四边形顶点坐标（顺时针），`transcription` 是真实文本。

#### （2）文本识别标签（`.txt`）——用于训练 SVTR/LCNet 等识别模型

每行格式：
```text
crops/train/img_001.jpg    粤B12345
crops/train/img_002.jpg    京AD67890
```

> 第一列是裁剪后车牌小图路径，第二列是对应文本。

---

### 🛠️ 自动化脚本：生成 PaddleOCR 标签文件

假设同学，如果已有原始标注（如 COCO 或 YOLO 格式），可用以下脚本转换为 PaddleOCR 所需格式。

```python
# generate_paddle_labels.py
import os
import json

def convert_to_rec_label(image_dir, anno_file, output_path):
    """生成识别用 label 文件"""
    with open(anno_file, 'r') as f:
        annotations = json.load(f)
    
    with open(output_path, 'w', encoding='utf-8') as out_f:
        for item in annotations:
            img_name = item['file_name']
            text = item['text']  # 如 '粤B12345'
            img_path = os.path.join(image_dir, img_name)
            crop_path = img_path.replace("images", "crops")  # 假设已裁剪
            out_f.write(f"{crop_path}\t{text}\n")
    print(f"✅ 识别标签已保存至: {output_path}")

# 示例调用
convert_to_rec_label(
    image_dir="license_plate_dataset/images/train",
    anno_file="annotations/train.json",
    output_path="license_plate_dataset/labels/train_rec.txt"
)
```

> ⚠️ 若未提供 `crops` 文件夹，可先运行车牌检测模型自动裁剪，或使用 OpenCV + ROI 提取。

---

## 🚀 第三步：模型训练

建议采用 **两阶段训练法**：先训练检测模型，再训练识别模型。

---

### ✅ 阶段一：训练文本检测模型（DBNet）

#### 1. 配置文件修改：`configs/det/det_db_ppocrv4.yml`

```yaml
Global:
  use_gpu: true
  epoch_num: 120
  log_smooth_window: 20
  save_model_dir: ./output/det_lp
  save_epoch_step: 20
  eval_batch_step: [0, 2000]

Architecture:
  model_type: det
  algorithm: DBNet
  Transform: null
  Backbone:
    name: ResNet_vd_50
  Neck:
    name: DBFPN
    out_channels: 256
  Head:
    name: DBHead

Loss:
  name: DBLoss
  balance_loss: true
  main_loss_type: DiceLoss

Optimizer:
  name: Adam
  beta1: 0.9
  beta2: 0.999
  lr:
    name: Cosine
    learning_rate: 0.001
  weight_decay: 0.0001

PostProcess:
  name: DBPostProcess
  thresh: 0.3
  box_thresh: 0.6
  unclip_ratio: 1.5

Train:
  dataset:
    name: SimpleDataSet
    data_dir: ./license_plate_dataset/images/train
    label_file_list: ["./license_plate_dataset/labels/train_det.txt"]
    transforms:
      - DecodeImage: {img_mode: BGR, channel_first: False}
      - DetLabelEncode: {}
      - EastRandomCropData: {size: [640, 640]}
      - ResizeImage: {size: [640, 640]}
      - NormalizeImage: {scale: 1./255., mean: [0.485, 0.456, 0.406], std: [0.229, 0.224, 0.225], order: ''}
      - ToCHWImage: {}
      - KeepKeys: {keep_keys: ['image', 'shape', 'polys', 'ignore_tags']}
  loader:
    batch_size_per_card: 8
    drop_last: false
    shuffle: true
    num_workers: 8

Eval:
  dataset:
    name: SimpleDataSet
    data_dir: ./license_plate_dataset/images/val
    label_file_list: ["./license_plate_dataset/labels/val_det.txt"]
    ...
```

#### 2. 开始训练

```bash
cd PaddleOCR
python tools/train.py -c configs/det/det_db_ppocrv4.yml
```

> 训练完成后，最佳模型将保存在 `output/det_lp/best_accuracy.pdparams`

---

### ✅ 阶段二：训练文本识别模型（推荐 SVTR-LCNet）

#### 1. 配置文件：`configs/rec/rec_svtrnet_ch.yml`

```yaml
Global:
  use_gpu: true
  epoch_num: 100
  log_smooth_window: 20
  save_model_dir: ./output/rec_lp
  save_epoch_step: 10
  eval_batch_step: [0, 5000]

Architecture:
  model_type: rec
  algorithm: SVTRNet
  Transform: null
  Backbone:
    name: MobileNetV1Enhance
    scale: 0.5
  Head:
    name: CTCPredictor
    encoder_type: rnn
    fc_decay: 0.0004

Loss:
  name: CTCLoss

Optimizer:
  name: Adam
  beta1: 0.9
  beta2: 0.999
  lr:
    name: Cosine
    learning_rate: 0.0005
  weight_decay: 0.00001

PostProcess:
  name: CTCLabelDecode

Train:
  dataset:
    name: LMDBDataSet
    data_dir: ./license_plate_dataset/crops/train
    label_file_list: ["./license_plate_dataset/labels/train_rec.txt"]
    transforms:
      - DecodeImage: {img_mode: 'BGR', channel_first: False}
      - RecResizeImg: {image_shape: [3, 32, 100]}
      - NormalizeImage: {scale: 1./255., mean: [0.485, 0.456, 0.406], std: [0.229, 0.224, 0.225], order: ''}
      - ToCHWImage: {}
      - KeepKeys: {keep_keys: ['image', 'label', 'length']}
  loader:
    batch_size_per_card: 256
    drop_last: true
    shuffle: true
    num_workers: 8

Eval:
  dataset:
    name: LMDBDataSet
    data_dir: ./license_plate_dataset/crops/val
    label_file_list: ["./license_plate_dataset/labels/val_rec.txt"]
    ...
```

#### 2. 开始训练

```bash
python tools/train.py -c configs/rec/rec_svtrnet_ch.yml
```

> 模型保存路径：`output/rec_lp/best_accuracy.pdparams`

---

## 🔍 第四步：推理与测试

### 方法一：使用训练好的模型进行预测

```python
# inference.py
from paddleocr import PaddleOCR

# 加载自定义训练的模型
ocr = PaddleOCR(
    det_model_dir='./output/det_lp',           # 检测模型路径
    rec_model_dir='./output/rec_lp',           # 识别模型路径
    use_angle_cls=False,
    lang='ch',
    use_gpu=True
)

# 单图推理
result = ocr.ocr('test_car.jpg', cls=False)

for line in result:
    print(line)  # 输出：[[[x1,y1],...], ('粤B12345', 置信度)]
```

### 方法二：端到端批量测试

```python
import os
from paddleocr import PaddleOCR

ocr = PaddleOCR(det_model_dir='./output/det_lp', rec_model_dir='./output/rec_lp')

image_dir = "license_plate_dataset/images/test/"
results = []

for img_name in os.listdir(image_dir):
    img_path = os.path.join(image_dir, img_name)
    res = ocr.ocr(img_path, cls=False)
    if res and res[0]:
        text = res[0][0][1][0]  # 取第一个框的文本
        results.append(f"{img_name}\t{text}")
    else:
        results.append(f"{img_name}\t<NONE>")

# 保存结果
with open("predictions.txt", "w") as f:
    f.write("\n".join(results))
print("✅ 测试完成，结果已保存")
```

---

## 📊 第五步：性能评估

### 在测试集上评估识别准确率

```python
# evaluate.py
def calculate_accuracy(pred_file, gt_file):
    correct = 0
    total = 0
    with open(pred_file, 'r') as f1, open(gt_file, 'r') as f2:
        preds = dict(line.strip().split('\t') for line in f1)
        gts = dict(line.strip().split('\t') for line in f2)
    
    for name, gt in gts.items():
        if name in preds:
            if preds[name].strip() == gt.strip():
                correct += 1
            total += 1
    
    return correct / total if total > 0 else 0

acc = calculate_accuracy("predictions.txt", "license_plate_dataset/labels/test_rec.txt")
print(f"🎯 完整车牌识别准确率: {acc:.4f}")
```

---

## 🏁 第六步：模型导出与部署

### 导出为 ONNX 或静态图用于推理

```bash
# 导出检测模型
python tools/export_model.py -c configs/det/det_db_ppocrv4.yml \
    -o Global.pretrained_model=./output/det_lp/best_accuracy \
      Global.save_inference_dir=./inference/det_lp

# 导出识别模型
python tools/export_model.py -c configs/rec/rec_svtrnet_ch.yml \
    -o Global.pretrained_model=./output/rec_lp/best_accuracy \
      Global.save_inference_dir=./inference/rec_lp
```

### 使用推理引擎预测（更快）

```python
from paddleocr import PPStructure

# 使用导出的 inference 模型
ocr = PPStructure(det_model_dir='./inference/det_lp', 
                  rec_model_dir='./inference/rec_lp')
result = ocr.ocr('car.jpg')
```



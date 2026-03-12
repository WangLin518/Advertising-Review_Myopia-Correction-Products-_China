---
name: vision-ad-compliance
description: 审查视力矫正类医疗器械广告是否符合中国法规，并自动输出修复后的合规图片。当用户上传广告图片、广告文案、宣传海报需要合规审查时，必须使用此技能。使用前必须要求用户上传医疗器械注册证。输出：违规项清单 + 合规版文案 + 修复后的合规图片文件。
---

# 视力矫正类医疗器械广告合规审查 + 自动修图技能

---

## ⚠️ 使用前提：必须上传注册证

**在开始任何审查之前，必须先要求用户提供以下材料：**

1. **医疗器械注册证**（或备案凭证）- 必须提供
2. 广告批准文号（如已取得）- 有则提供
3. 待审查的广告图片

**核心原则（来自北京市海淀区市场监督管理局广告科实操反馈）：**
> 广告中宣传的所有功能，必须在注册证适应症中有明确记载，有什么写什么，没有的一概不能写。包括"控轴""防控""改善视力"等所有功能性表述，均以注册证为唯一依据。

**如用户未上传注册证，拒绝审查，并提示：**
> "请先上传您的医疗器械注册证，审查结论必须以注册证适应症为准，缺少注册证无法进行有效审查。"

---

## 审查依据体系

审查时综合参考以下三类依据，并在报告中标注来源类型：

### 【法规层】硬性法律条款
| 法规 | 核心要求 |
|------|----------|
| 《中华人民共和国广告法》（2021修订）| 禁止虚假宣传、绝对化用语、患者推荐；禁止使用国家机关及其工作人员的名义或形象 |
| 《药品、医疗器械、保健食品、特殊医学用途配方食品广告审查管理暂行办法》（市监总局第21号令）| 广告内容须与注册证一致，须取得批文方可发布 |
| 《医疗器械监督管理条例》（国务院第739号令）| 广告内容不得超出注册证批准范围 |
| 《医疗器械说明书和标签管理规定》 | 标注信息规范要求 |

### 【北京地方层】北京市市场监督管理局规定
| 文件 | 核心要求 |
|------|----------|
| 《北京市药品、医疗器械、保健食品、特殊医学用途配方食品广告合规指引》（2023年）| 19项合规标准+15项负面清单；广告内容审查通过后不得剪辑、拼接、修改；如需改动须重新申请审查 |
| 北京市市场监管局执法重点（2024-2025）| 重点打击：制造健康焦虑、虚假夸大宣传、违背公序良俗 |
| 北京市针对未成年人广告的特殊规定 | 禁止在针对未成年人的媒介、教育场所、教育用品中发布医疗器械广告 |

### 【审核惯例层】北京市市场监督管理局广告科审核习惯
> ⚠️ 以下内容来自实际审核反馈，不是正式法条，但反映实操口径，具有重要参考价值

- **功能宣称零容差**：所有功能词（含"控轴""防控""矫正""改善"等）必须在注册证适应症中逐字对应，审查员会逐条比对注册证原文
- **数字承诺高度敏感**：如"3个月控轴X度""有效率XX%"，即使有临床数据，也须同时标注数据来源、研究机构、样本量及个体差异说明，否则倾向不予通过
- **儿童/青少年形象从严**：广告中出现未成年人形象，审查员会额外关注是否有诱导消费、制造焦虑的内容
- **已审查内容不得改动**：取得批文后，哪怕改一个字、换一张图，都须重新申请审查
- **院内推广≠免审**：院内海报、宣传册若超出纯产品名称范畴，同样适用广告法规，不可随意发布

### 【行业惯例层】视力矫正类行业普遍口径
- "近视防控"作为行业通用词，实操中可用，但需注意不要与"预防近视"混用
- 临床研究招募信息原则上不纳入广告监管范畴（北京合规指引明确）
- 学术会议、医生培训材料通常不视为商业广告，但不得流向消费者渠道

---

## 审查流程

### 第一步：读取注册证信息

从用户上传的注册证中提取并确认：
- 产品名称（注册证上的标准名称）
- 注册证编号（格式：×械注准XXXXXXXX）
- **适应症全文**（这是所有功能宣称的唯一合法来源）
- 预期用途/禁忌症
- 注册证有效期（确认是否在有效期内）
- 注册人名称

### 第二步：逐项检查

#### A. 功能宣称合规性（最核心）
对广告中每一个功能性词语，逐一比对注册证适应症原文：

- [ ] "控轴"——注册证适应症中是否有明确记载？
- [ ] "防控"/"近视防控"——注册证适应症中是否有对应表述？
- [ ] "矫正视力"——是否在注册证适应症范围内？
- [ ] "改善视力"——是否在注册证适应症范围内？
- [ ] 其他所有功能词——逐一比对

**判断标准**：注册证有→可用；注册证没有→不可用，无论措辞多么"温和"。

#### B. 绝对禁止内容（《广告法》硬规定）
- [ ] 是否含有"最""第一""唯一""根治""彻底治愈"等绝对化用语
- [ ] 是否宣称"治愈近视""逆转近视""永久有效"等不实疗效
- [ ] 是否有患者现身说法（医疗器械广告明确禁止）
- [ ] 是否有与其他产品的对比贬低内容
- [ ] 是否有数字化效果承诺且未注明来源和个体差异
- [ ] **是否使用了国家机关及其工作人员的名义或形象**（《广告法》第9条第2款，绝对禁止）
- [ ] **是否使用了国家级荣誉、官方认证标志**（如"国家推荐""卫生部认证"等）

#### C. 法定必标信息完整性
- [ ] 医疗器械注册证编号（格式：×械注准XXXXXXXX）
- [ ] 广告批准文号（如需，格式：×械广审（视/声/文）第XXXXXX号）
- [ ] 注册人/备案人名称
- [ ] 注意事项提示语："请仔细阅读产品说明书或在医务人员指导下购买和使用"
- [ ] 禁忌内容或不适宜人群说明（如注册证中有规定）

#### D. 北京地方特殊要求
- [ ] 是否存在制造健康/容貌焦虑的表述
- [ ] 是否在针对未成年人的媒介上发布（如是，需特别审查）
- [ ] 广告是否具有可识别性（须标注"广告"字样）
- [ ] 如已取得批文，确认广告内容与批准内容完全一致，无任何改动

#### E. 儿童/青少年相关内容
- [ ] 涉及未成年人形象，是否有引导家长就医的表述
- [ ] 是否符合《未成年人保护法》相关规定
- [ ] 是否有诱导儿童/青少年自主消费的内容

### 第三步：生成修复指令（供脚本使用）

审查完成后，在内部生成以下两类 JSON 指令，作为调用修图脚本的输入：

**文字替换指令**（处理违规文案）：
```json
{
  "text_replacements": [
    {
      "original": "根治近视",
      "replacement": "控制近视发展"
    },
    {
      "original": "最好的",
      "replacement": ""
    }
  ]
}
```

**图片区域处理指令**（处理违规视觉内容，如国家机关人员形象、患者现身说法照片等）：
```json
{
  "image_patches": [
    {
      "description": "国家机关工作人员形象",
      "region_hint": "左上角人物头像区域",
      "x_ratio": 0.02,
      "y_ratio": 0.05,
      "w_ratio": 0.20,
      "h_ratio": 0.30,
      "method": "blur"
    }
  ]
}
```

> `method` 支持三种：
> - `blur`：高斯模糊（适合人物面部）
> - `fill_bg`：用周围背景色填充（适合小面积文字/徽章）
> - `mosaic`：马赛克（适合需要明显遮盖的场景）
>
> 坐标使用比例值（0~1），而非像素值，以适配不同分辨率的图片。

---

### 第四步：将脚本写入磁盘并执行

**在执行修图前，必须先将以下脚本内容完整写入 `/tmp/fix_ad.py`**，然后再调用。用户不需要单独上传任何脚本文件，脚本已内嵌在本 Skill 中。

将以下内容写入 `/tmp/fix_ad.py`：

```python
#!/usr/bin/env python3
import sys, os, json, urllib.request
import numpy as np
from PIL import Image, ImageDraw, ImageFont, ImageFilter

FONT_CACHE_PATH = "/tmp/wqy_font.ttc"
FONT_DOWNLOAD_URL = "https://github.com/anthonyfok/fonts-wqy-microhei/raw/master/wqy-microhei.ttc"
SYSTEM_FONT_CANDIDATES = [
    "/usr/share/fonts/truetype/wqy/wqy-microhei.ttc",
    "/usr/share/fonts/truetype/wqy/wqy-zenhei.ttc",
    "/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc",
    "/usr/share/fonts/noto-cjk/NotoSansCJKsc-Regular.otf",
    "/System/Library/Fonts/PingFang.ttc",
    "/System/Library/Fonts/STHeiti Light.ttc",
    "C:/Windows/Fonts/msyh.ttc",
    "C:/Windows/Fonts/simhei.ttf",
]

def get_chinese_font_path():
    for path in SYSTEM_FONT_CANDIDATES:
        if os.path.exists(path):
            return path
    if os.path.exists(FONT_CACHE_PATH):
        return FONT_CACHE_PATH
    try:
        urllib.request.urlretrieve(FONT_DOWNLOAD_URL, FONT_CACHE_PATH)
        return FONT_CACHE_PATH
    except Exception as e:
        raise RuntimeError(f"无法获取中文字体: {e}")

def ocr_detect(image_path):
    try:
        import easyocr
    except ImportError:
        raise RuntimeError("请先安装: pip install easyocr --break-system-packages")
    reader = easyocr.Reader(["ch_sim", "en"], gpu=False, verbose=False)
    raw = reader.readtext(image_path)
    results = []
    for (bbox_pts, text, conf) in raw:
        xs = [p[0] for p in bbox_pts]; ys = [p[1] for p in bbox_pts]
        x, y = int(min(xs)), int(min(ys))
        w = int(max(xs) - min(xs)); h = int(max(ys) - min(ys))
        results.append({"text": text, "bbox": (x, y, w, h), "confidence": conf})
    return results

def sample_background_color(arr, x, y, w, h):
    img_h, img_w = arr.shape[:2]
    s = max(4, int(h * 0.3))
    r = arr[max(0,y-s):max(0,y), max(0,x):min(img_w,x+w)]
    if r.size == 0:
        r = arr[min(img_h,y+h):min(img_h,y+h+s), max(0,x):min(img_w,x+w)]
    if r.size == 0: return (255,255,255)
    return tuple(np.median(r.reshape(-1,arr.shape[2]),axis=0).astype(int)[:3])

def sample_text_color(arr, x, y, w, h):
    region = arr[y:y+h, x:x+w]
    flat = region.reshape(-1, region.shape[2])[:,:3]
    brightness = flat.mean(axis=1)
    dark = flat[brightness < 100]
    if len(dark) >= 5: return tuple(np.median(dark,axis=0).astype(int))
    t = np.percentile(brightness, 10)
    d2 = flat[brightness <= t]
    return tuple(np.median(d2,axis=0).astype(int)) if len(d2)>0 else (30,30,30)

def apply_blur(img, x, y, w, h, radius=18):
    region = img.crop((x, y, x+w, y+h))
    img.paste(region.filter(ImageFilter.GaussianBlur(radius=radius)), (x, y))
    return img

def apply_mosaic(img, x, y, w, h, block_size=16):
    region = img.crop((x, y, x+w, y+h))
    sw, sh = max(1, w//block_size), max(1, h//block_size)
    img.paste(region.resize((sw,sh),Image.NEAREST).resize((w,h),Image.NEAREST),(x,y))
    return img

def apply_fill_bg(img, arr, x, y, w, h):
    img_h, img_w = arr.shape[:2]
    pad = max(5, min(20, min(w,h)//4))
    regions = [
        arr[max(0,y-pad):y, max(0,x):min(img_w,x+w)],
        arr[min(img_h,y+h):min(img_h,y+h+pad), max(0,x):min(img_w,x+w)],
        arr[max(0,y):min(img_h,y+h), max(0,x-pad):x],
        arr[max(0,y):min(img_h,y+h), min(img_w,x+w):min(img_w,x+w+pad)],
    ]
    pixels = [r.reshape(-1,r.shape[2]) for r in regions if r.size > 0]
    fill = tuple(np.median(np.vstack(pixels),axis=0).astype(int)[:3]) if pixels else (255,255,255)
    ImageDraw.Draw(img).rectangle([x,y,x+w,y+h], fill=fill)
    return img

def process_image_patches(img, patches):
    img_w, img_h = img.size
    arr = np.array(img)
    done, skipped = [], []
    for p in patches:
        desc = p.get("description","未命名区域")
        method = p.get("method","blur")
        x,y = int(p["x_ratio"]*img_w), int(p["y_ratio"]*img_h)
        w,h = int(p["w_ratio"]*img_w), int(p["h_ratio"]*img_h)
        x,y = max(0,min(x,img_w-1)), max(0,min(y,img_h-1))
        w,h = max(1,min(w,img_w-x)), max(1,min(h,img_h-y))
        if method == "blur": img = apply_blur(img,x,y,w,h)
        elif method == "mosaic": img = apply_mosaic(img,x,y,w,h)
        elif method == "fill_bg": img = apply_fill_bg(img,arr,x,y,w,h)
        else: skipped.append(f"{desc}（不支持的method:{method}）"); continue
        done.append(desc)
    return img, done, skipped

def process_text_replacements(img, arr, replacements, font_path, ocr_results):
    draw = ImageDraw.Draw(img)
    count, skipped = 0, []
    for rule in replacements:
        original = rule.get("original","").strip()
        new_text = rule.get("replacement","").strip()
        if not original: continue
        matched = False
        for item in ocr_results:
            if original not in item["text"] or item["confidence"] < 0.25: continue
            x,y,w,h = item["bbox"]
            bg = sample_background_color(arr,x,y,w,h)
            fg = sample_text_color(arr,x,y,w,h)
            draw.rectangle([x-2,y-2,x+w+2,y+h+2], fill=bg)
            display = item["text"].replace(original, new_text)
            if display.strip():
                fs = max(10, int(h*0.82))
                try: font = ImageFont.truetype(font_path, fs)
                except: font = ImageFont.load_default()
                draw.text((x,y), display, fill=fg, font=font)
            count += 1; matched = True; break
        if not matched: skipped.append(original)
    return img, count, skipped

def fix_ad_image(image_path, instructions, output_path):
    text_replacements = instructions.get("text_replacements", [])
    image_patches = instructions.get("image_patches", [])
    img = Image.open(image_path).convert("RGB")
    arr = np.array(img)
    patch_done, patch_skipped = [], []
    if image_patches:
        img, patch_done, patch_skipped = process_image_patches(img, image_patches)
        arr = np.array(img)
    text_done, text_skipped = 0, []
    if text_replacements:
        font_path = get_chinese_font_path()
        ocr_results = ocr_detect(image_path)
        img, text_done, text_skipped = process_text_replacements(img, arr, text_replacements, font_path, ocr_results)
    os.makedirs(os.path.dirname(os.path.abspath(output_path)), exist_ok=True)
    img.save(output_path, quality=95)
    print(f"✅ 图片区域处理: {len(patch_done)}处完成 {patch_skipped and '⚠️未处理:'+str(patch_skipped) or ''}")
    print(f"✅ 文字替换: {text_done}处完成 {text_skipped and '⚠️未找到:'+str(text_skipped) or ''}")
    print(f"✅ 输出文件: {output_path}")
    return output_path

def main():
    if len(sys.argv) < 3: print("用法: python /tmp/fix_ad.py <图片路径> '<JSON指令>'"); sys.exit(1)
    input_path, instructions_json = sys.argv[1], sys.argv[2]
    output_path = sys.argv[3] if len(sys.argv)>3 else os.path.splitext(input_path)[0]+"_合规版"+os.path.splitext(input_path)[1]
    if not os.path.exists(input_path): print(f"错误：文件不存在: {input_path}"); sys.exit(1)
    instructions = json.loads(instructions_json)
    if isinstance(instructions, list): instructions = {"text_replacements": instructions, "image_patches": []}
    fix_ad_image(input_path, instructions, output_path)

if __name__ == "__main__":
    main()
```

写入脚本的命令（让 Manus 执行）：
```bash
# 脚本已通过上方代码块写入，直接安装依赖
pip install easyocr pillow numpy --break-system-packages -q
```

然后调用修图：
```bash
python /tmp/fix_ad.py <图片路径> '<完整JSON指令>'
```

完整 JSON 指令格式（将第三步两个 JSON 合并）：
```json
{
  "text_replacements": [...],
  "image_patches": [...]
}
```

---

### 第五步：输出给用户

修复完成后，向用户提供：

1. **合规审核报告**（见下方格式）
2. **修复后的合规图片文件**（直接可下载）
3. **人工处理清单**：如有无法自动处理的项目（如整体构图违规、产品形象需重新设计），明确列出并说明原因

---

## 输出格式

### 📋 广告合规审查报告

**产品名称**：[从注册证提取]
**注册证编号**：[从注册证提取]
**注册证适应症**：[原文摘录，作为所有判断依据]
**审查日期**：[当前日期]
**风险等级**：🔴 高风险 / 🟡 中风险 / 🟢 低风险

---

### 一、违规项清单

| 序号 | 违规类型 | 违规内容 | 原文/原图描述 | 判断依据 | 依据类型 | 风险程度 | 处理方式 |
|------|----------|----------|--------------|----------|----------|----------|----------|
| 1 | 文字违规 | [说明] | 「[原文]」 | [具体依据] | 法规条款/北京地方规定/审核惯例 | 高/中/低 | 自动替换 |
| 2 | 视觉违规 | 国家机关人员形象 | [位置描述] | 《广告法》第9条第2款 | 法规条款 | 高 | 自动模糊处理 |

> 依据类型说明：
> - **法规条款**：有明确法律条文支撑，属于硬性要求
> - **北京地方规定**：北京市市场监管局发布的合规指引或规定
> - **审核惯例**：来自广告科实操反馈，无明确法条但具有实际审查效力

---

### 二、合规版文案

在以下约束条件下，提供直接可用的合规版本：
- 所有功能宣称严格限定在注册证适应症范围内
- 删除/替换所有违规表述
- 补充所有法定必标信息
- 保留原文案核心营销意图，语言自然流畅

```
[合规版文案全文]
```

---

### 三、图片修复说明

列出对图片做了哪些修改：
- ✅ 自动处理项：[描述每一处修改]
- ⚠️ 需人工处理项：[描述无法自动处理的内容及原因]

---

### 四、特别提示

1. **本次审查以上传的注册证为唯一功能依据**，如注册证信息有变更，须重新审查
2. 本报告基于国家法规+北京地方规定，**其他省市投放须另行确认当地口径**
3. 取得广告批文后，如需修改任何内容（含文字、图片），须重新申请广告审查
4. 本报告为自查参考，不构成法律意见，正式广审申报前建议与主管部门确认

---

## 附：常见问题速查

### "控轴"能用吗？
**取决于注册证**。注册证适应症中有明确记载→可用；没有→不可用。这是海淀区广告科明确反馈的口径。

### "近视防控"能用吗？
行业通用表述，实操中可用，但须与注册证适应症对应，且不得等同于"预防近视"（预防近视属于更强的功效宣称，须有更强依据）。

### 有临床数据，可以写"有效率XX%"吗？
可以，但须同时标注：研究机构名称、发表期刊/来源、样本量、研究时间，以及"个体差异，结果可能不同"的说明。缺少任何一项，北京广告科审查员倾向不予通过。

### 广告里有医生形象可以用吗？
医疗器械广告中，医生形象须谨慎。不得以医生名义做推荐（属于变相患者/专业人士推荐），但可以使用不带推荐语的医疗场景图。

### 院内海报需要审查吗？
若内容超出纯产品名称，且面向消费者，适用广告法规，需审查。纯学术/医生培训材料通常不视为商业广告。

### 图片里有国家机关工作人员形象怎么办？
属于《广告法》第9条第2款明确禁止内容，必须处理。脚本会对该区域执行高斯模糊处理。如整张广告的核心视觉就是该人物，需要告知用户重新设计素材，脚本无法自动完整解决。

---

## 重要原则

⚠️ **修图只处理违规部分** —— 绝对不能用 AI 绘图工具重新生成图片，避免产品变形和中文乱码。只用 Python 脚本精确处理违规区域。

⚠️ **只改违规内容，不改其他** —— 产品图、整体排版、合规的视觉元素一律不动。

⚠️ **保留必要合规信息** —— 注册证号、注意事项等法定必标内容如原图缺失，在报告中提示用户补充，脚本不伪造添加。

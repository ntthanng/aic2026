# KẾ HOẠCH THI AIC 2026 – VÒNG SƠ TUYỂN 1
> **Mục tiêu: TOP 1 – Maximize Final Score (trung bình R@1, R@5, R@20, R@50, R@100)**

---

## 0. Phân tích đề bài nhanh

### Bộ câu hỏi vòng sơ tuyển 1 (15 câu)

| ID | Loại | Nội dung tóm tắt |
|----|------|-----------------|
| query-p1-1-kis | KIS | Nhóm >5 người tập thể dục, 2 tay chạm mũi chân, 1 người đeo kính, 3 người đội nón đỏ |
| query-p1-2-kis | KIS | Clip bắt đầu bằng bản đồ → đập thủy lợi xuất hiện 4 lần → cảnh đập từ trên cao → cận đập dưới mưa |
| query-p1-3-qa | Q&A | Cá đặt lên cân → cá khác cùng loại bị cầm đuôi. **Hỏi: Số cuối cùng hiển thị trên cân?** |
| query-p1-4-kis | KIS | Sư tử nghỉ ngơi/leo trèo tại London Zoo + 2 nhân viên áo xanh cân động vật |
| query-p1-5-kis | KIS | Đậu hà lan + mực xào chảo, bên cạnh hành tây+ớt đỏ → kết thúc: slow motion lắc chảo trên bếp lửa |
| query-p1-6-kis | KIS | Đàn ông vest xanh+cà vạt cầm đá quý thô, phụ nữ áo đen khăn hồng tím + cảnh mỏ đá quý lộ thiên từ trên cao |
| query-p1-7-kis | KIS | Cà rốt cắt hình sao luộc trong rổ lưới + đĩa rau củ đẹp: đậu bắp, súp lơ, cà rốt sao, bí xanh, chén nước chấm hồng, đũa hồng nhạt |
| query-p1-8-kis | KIS | Đầu bếp đặt nguyên liệu dạng thanh + hình hoa vào đĩa hấp trong nồi + múc nguyên liệu mềm từ tô thủy tinh |
| query-p1-9-qa | Q&A | Xe ô tô lội nước: vàng, đỏ, đen chuẩn bị qua cầu. **Hỏi: Số trên biển báo bên trái cầu?** |
| query-p1-10-kis | KIS | Cắt chùm nho bằng kéo đen, có sợi dây xanh dương buộc vào cuống nho trước khi cắt |
| query-p1-11-kis | KIS | Slow motion tại vạch đích đua xe đạp: nhất-áo vàng quần đen, nhì-áo xanh quần đen, ba-áo xanh quần đỏ |
| query-p1-12-kis | KIS | 4 tài xế xe ôm công nghệ ở trạm xăng (3 đứng, 1 đang lái), trước đó đậy nắp bình xăng + thông tin giá dầu mazut |
| query-p1-13-kis | KIS | Người đứng dưới nước rọi đèn → kéo lưới cá lúc bình minh → nhóm người đến quay phim |
| query-p1-14-kis | KIS | (Trùng nội dung với query-p1-8-kis) – Đầu bếp đặt nguyên liệu thanh+hoa, múc nguyên liệu mềm tô thủy tinh |
| query-p1-15-qa | Q&A | Bản đồ phân bố động đất, bảng chú giải màu bên trái. **Hỏi: Bao nhiêu vị trí động đất cấp độ 4?** |

> **Lưu ý quan trọng**: query-p1-8-kis và query-p1-14-kis có nội dung **gần như giống nhau** → có thể cùng video hoặc 2 video khác nhau. Cần kiểm tra kỹ khi truy xuất.

---

## 1. Dữ liệu và Tải xuống

### 1.1. Danh sách file cần tải (Google Colab)

```python
import os, subprocess

BASE_URL = "https://aic-data.ledo.io.vn"
DATA_DIR = "/content/AIC2026"
os.makedirs(DATA_DIR, exist_ok=True)

files = [
    # Keyframes (dùng trực tiếp cho embedding search)
    "Keyframes_L21.zip", "Keyframes_L22.zip", "Keyframes_L23.zip",
    "Keyframes_L24.zip", "Keyframes_L25.zip",
    "Keyframes_L26_a.zip", "Keyframes_L26_b.zip", "Keyframes_L26_c.zip",
    "Keyframes_L26_d.zip", "Keyframes_L26_e.zip",
    "Keyframes_L27.zip", "Keyframes_L28.zip", "Keyframes_L29.zip", "Keyframes_L30.zip",
    # CLIP features (vector search)
    "clip-features-32-aic25-b1.zip",
    # Map keyframes (mapping keyframe index -> frame_id)
    "map-keyframes-aic25-b1.zip",
    # Media info (fps, duration, frame count)
    "media-info-aic25-b1.zip",
    # Objects detection (Faster R-CNN)
    "objects-aic25-b1.zip",
]

for f in files:
    dest = os.path.join(DATA_DIR, f)
    extract_dir = dest.replace(".zip", "")
    if not os.path.exists(extract_dir):
        print(f"Downloading {f}...")
        subprocess.run(["wget", "-q", "-O", dest, f"{BASE_URL}/{f}"], check=True)
        subprocess.run(["unzip", "-q", dest, "-d", DATA_DIR], check=True)
        os.remove(dest)
    else:
        print(f"Already exists: {f}, skipping.")
```

> **Ưu tiên tải trước**: `clip-features-32-aic25-b1.zip`, `map-keyframes-aic25-b1.zip`, `media-info-aic25-b1.zip`, `objects-aic25-b1.zip`
> **Tải sau / nếu cần**: Videos (rất nặng, chỉ tải khi cần OCR/caption trực tiếp từ video)

---

## 2. Pipeline Kiến trúc

```
Query Text (Vietnamese)
      |
[Buoc 1] Dich & Lam giau query -> English (GPT/Gemini translation)
      |
[Buoc 2] CLIP Text Embedding (ViT-B/32)
      |
[Buoc 3] Faiss ANN Search -> Top-500 keyframes
      |
[Buoc 4] Multi-signal Reranking:
         - CLIP similarity score
         - Object detection matching (Faster R-CNN labels)
         - OCR text matching (PaddleOCR / EasyOCR)
         - Color/scene descriptor
         - Temporal coherence bonus
      |
[Buoc 5] Temporal Refinement (map keyframe -> actual frame_id via map-keyframes)
      |
[Buoc 6] Deduplication (loai bo trung video neu can)
      |
[Buoc 7] Top-100 candidates -> Format output
      |
[Buoc 8] Q&A: VQA model (LLaVA / Gemini Vision) de tra loi cau hoi tu anh keyframe
```

---

## 3. Chi tiết kỹ thuật từng bước

### 3.1. Query Enrichment (Làm giàu câu truy vấn)

**Vấn đề**: CLIP ViT-B/32 hoạt động tốt hơn với tiếng Anh.

**Giải pháp**:
1. Dịch query tiếng Việt → tiếng Anh (dùng `googletrans` hoặc `deep_translator` hoặc Gemini API)
2. Tạo nhiều phiên bản query:
   - Query gốc (Vietnamese)
   - Query dịch (English)
   - Query ngắn tập trung vào đặc trưng nổi bật nhất
   - Query focus vào objects quan trọng
3. CLIP encode tất cả → lấy trung bình (ensemble embedding)

```python
# Vi du cho query-p1-1-kis:
queries_en = [
    "A group of more than 5 people in a line doing exercise, touching their toes with both hands",
    "Group exercise with one person wearing glasses and three people wearing red hats",
    "People doing toe-touch exercise outdoors, red hats, glasses",
]
```

### 3.2. CLIP Vector Search với Faiss

**Chiến lược**:
- Load tất cả CLIP features từ `.npy` files (theo video)
- Build **Faiss IVF index** (cho ~1M+ keyframes)
- Normalize vectors (cosine similarity = inner product trên normalized)
- Search top-500, lấy cả score

```python
import faiss
import numpy as np

# Build index (chi can lam 1 lan, save/load)
d = 512  # CLIP ViT-B/32 dimension
index = faiss.IndexFlatIP(d)  # Inner Product = cosine if normalized

# Hoac dung IVF cho toc do:
nlist = 1000
index = faiss.IndexIVFFlat(faiss.IndexFlatIP(d), d, nlist, faiss.METRIC_INNER_PRODUCT)
index.train(all_embeddings)
index.add(all_embeddings)
index.nprobe = 50
```

### 3.3. Multi-signal Reranking

#### 3.3.1. Object Detection Matching
- Trích xuất keywords từ query (VD: "glasses", "red hat", "lion", "scale")
- Map sang OpenImages V4 labels
- Tính tỉ lệ objects match trong keyframe
- Cộng điểm bonus

```python
# Object keyword mapping (Vietnamese -> English OpenImages labels)
OBJECT_MAP = {
    "kinh": ["Glasses", "Sunglasses", "Goggles"],
    "non do": ["Hat", "Cap"],
    "su tu": ["Lion"],
    "can": ["Scale", "Weighing scale"],
    "luoi": ["Net"],
    "nho": ["Grape"],
    "xe dap": ["Bicycle"],
    "xe may": ["Motorcycle", "Moped"],
    "xe o to": ["Car", "Automobile"],
}
```

#### 3.3.2. OCR Matching (quan trọng cho Q&A)
- Cho query-p1-9-qa (biển báo cầu), query-p1-12-kis (giá dầu mazut)
- Dùng **EasyOCR** hoặc **PaddleOCR** trên keyframes đã filter
- Trích xuất số/text → match với query keywords

```python
import easyocr
reader = easyocr.Reader(['vi', 'en'])

# Chi chay OCR tren top-50 candidates (khong chay toan bo)
def ocr_match_score(image_path, query_keywords):
    results = reader.readtext(image_path)
    text = " ".join([r[1] for r in results]).lower()
    score = sum(1 for kw in query_keywords if kw.lower() in text)
    return score
```

#### 3.3.3. Color/Scene Matching
- Cho các query có đặc trưng màu sắc rõ ràng: "ao vang", "ao xanh", "quan do"
- Dùng color histogram matching trên ROI hoặc segmentation thô

### 3.4. Keyframe → Frame ID Mapping

```python
import json

# Load map-keyframes
def load_map_keyframes(map_dir):
    mapping = {}
    for f in os.listdir(map_dir):
        if f.endswith('.json'):
            video_id = f.replace('.json', '')
            with open(os.path.join(map_dir, f)) as fp:
                mapping[video_id] = json.load(fp)
    return mapping

# Lay frame_id tu keyframe index
def get_frame_id(video_id, keyframe_name, mapping):
    return mapping.get(video_id, {}).get(keyframe_name, None)
```

### 3.5. Q&A Pipeline

Cho 3 câu Q&A:
- **query-p1-3-qa**: Số cuối cùng trên cân → cần OCR + visual reading
- **query-p1-9-qa**: Số trên biển báo cầu → cần OCR
- **query-p1-15-qa**: Đếm điểm động đất cấp độ 4 → cần counting + OCR/VQA

**Chiến lược**:
1. Dùng CLIP search → tìm video + keyframe đúng
2. Dùng **LLaVA 1.5 / Gemini Vision / GPT-4V** để đọc frame và trả lời câu hỏi
3. Normalize answer (số → đảm bảo format đúng)

```python
# Su dung Gemini Vision API (Google Colab co the dung)
import google.generativeai as genai
from PIL import Image

def answer_question(image_path, question_vi, question_en):
    model = genai.GenerativeModel('gemini-1.5-flash')
    img = Image.open(image_path)
    prompt = f"{question_en}\nAlso in Vietnamese: {question_vi}\nAnswer with just the number or short answer."
    response = model.generate_content([prompt, img])
    return response.text.strip()
```

---

## 4. Phân tích từng câu và chiến lược cụ thể

### KIS Queries

| Query | Đặc trưng nổi bật | Strategy chính | Signals phụ |
|-------|------------------|----------------|-------------|
| p1-1 | Nhóm người tập, nón đỏ, kính | CLIP (exercise group) | Object: hat, glasses |
| p1-2 | Bản đồ → đập nước | CLIP multi-query | Scene: dam, map |
| p1-4 | London Zoo, sư tử, nhân viên áo xanh cân động vật | CLIP (zoo, lion) | Object: lion, scale; OCR: "London Zoo" |
| p1-5 | Mực xào, đậu hà lan, slow motion lắc chảo | CLIP (cooking, squid) | Object: food, wok |
| p1-6 | Người cầm đá quý, mỏ đá lộ thiên từ cao | CLIP (gemstone, mine) | Object: crystal; Scene: aerial mine |
| p1-7 | Cà rốt sao luộc, đĩa rau củ trình bày đẹp | CLIP (star carrot, vegetable dish) | Color: pink chopsticks |
| p1-8/14 | Đầu bếp xếp nguyên liệu thanh+hoa trong đĩa hấp | CLIP (chef steaming dish) | Object: chopsticks, bowl |
| p1-10 | Cắt nho bằng kéo đen, dây xanh buộc cuống | CLIP (grape cutting, scissors) | Object: grape, scissors, string |
| p1-11 | Cuộc đua xe đạp, slow motion, 3 áo màu khác nhau | CLIP (bicycle race finish line) | Color: yellow+blue+red jerseys |
| p1-12 | 4 tài xế xe ôm, trạm xăng, giá dầu mazut | CLIP (gas station, motorbike) | OCR: "mazut" or fuel prices |
| p1-13 | Người dưới nước rọi đèn → kéo lưới cá bình minh | CLIP (fisherman dawn, net) | Scene: water, net, dawn |

### Q&A Queries

| Query | Câu hỏi | Strategy |
|-------|---------|---------|
| p1-3 | Số cuối trên cân | CLIP (fish weighing) → Top-5 frames → Gemini Vision OCR |
| p1-9 | Số trên biển báo cầu | CLIP (cars crossing bridge) → Top-5 → EasyOCR + Gemini |
| p1-15 | Đếm điểm động đất cấp 4 | CLIP (earthquake map) → Gemini Vision counting |

---

## 5. Notebook Structure (Google Colab)

```
Cell 0:  Setup & Install (pip install)
Cell 1:  Data Download (kiem tra + tai neu thieu)
Cell 2:  Load Map-Keyframes & Media Info
Cell 3:  Build CLIP Faiss Index (load embeddings + build/save index)
Cell 4:  Query Definition & Enrichment (dich queries)
Cell 5:  CLIP Retrieval (search top-500 per query)
Cell 6:  Object Detection Reranking
Cell 7:  OCR Pipeline (chay tren top-50 candidates)
Cell 8:  Q&A Pipeline (Gemini Vision / LLaVA)
Cell 9:  Final Scoring & Output Formatting
Cell 10: Submission File Generation
```

---

## 6. Dependencies

```
pip install faiss-gpu  # hoac faiss-cpu neu khong co GPU
pip install torch torchvision
pip install open_clip_torch  # OpenCLIP (nhieu model hon)
pip install easyocr
pip install paddlepaddle paddleocr  # backup OCR
pip install Pillow opencv-python-headless
pip install deep-translator
pip install google-generativeai  # Gemini API
pip install tqdm numpy pandas
```

---

## 7. Output Format

### KIS
```
video_id, frame_id
L21_V001, 1234
L21_V003, 567
```

### Q&A
```
video_id, frame_id, answer
L25_V010, 890, 3.5
L28_V002, 1200, 5
```

**Submission**: Mỗi câu query → tối đa 100 dòng, xếp theo thứ tự confidence giảm dần.

---

## 8. Chiến lược xếp hạng Top-100

**Mục tiêu**: Đưa câu trả lời đúng lên R@1 (vị trí 1), bảo vệ recall đến R@100.

```
Slot 1-5   : Candidates có điểm CLIP + Object + Scene cao nhất
Slot 6-20  : Candidates từ alternative queries (phiên bản query khác)
Slot 21-50 : Candidates từ neighboring keyframes cùng video (temporal neighbors)
Slot 51-100: Candidates từ các video có CLIP score cao nhưng chưa xuất hiện
```

**Temporal neighbor expansion**: Khi tìm được keyframe tốt, thêm keyframes lân cận
(±2-5 keyframes) để tăng khả năng khớp frame interval.

---

## 9. Đặc biệt: Xử lý query-p1-8 vs query-p1-14

Hai query này có **nội dung giống hệt nhau**. Có thể:
- Là **cùng một video** (nộp giống nhau)
- Là **2 video khác nhau** với cảnh tương tự (nộp top-100 khác nhau)

**Hướng xử lý**: Tìm video khớp nhất, nếu chỉ có 1 video → dùng temporal diversity để
fill 100 slots khác nhau cho 2 query. Nếu có 2 video khác nhau → nộp chéo (video A cho
query-8, video B cho query-14, và ngược lại ở slot sau).

---

## 10. Risk Management

| Rủi ro | Xác suất | Phòng tránh |
|--------|----------|-------------|
| CLIP không đủ để phân biệt query p1-8 vs p1-14 | Cao | OCR + object detail matching |
| Câu Q&A có số đọc sai | Trung bình | Chạy VQA model nhiều lần, vote |
| Missing metadata crash pipeline | Thấp | Try/except + fallback |
| OOM khi load toàn bộ embeddings | Trung bình | Load từng batch, dùng memmap |
| Frame ID off-by-one | Trung bình | Validate với map-keyframes |

---

## 11. Kế hoạch thực thi (Timeline)

### Phase A – Setup & Data (1-2h)
- [ ] Tạo notebook mới trên Google Colab
- [ ] Tải và giải nén: clip-features, map-keyframes, media-info, objects
- [ ] Tải Keyframes (ưu tiên những video matching queries theo CLIP search thô)

### Phase B – CLIP Index (1h)
- [ ] Load tất cả CLIP `.npy` embeddings
- [ ] Build Faiss index, lưu vào file
- [ ] Test search với 1 query

### Phase C – Query Processing (2h)
- [ ] Dịch và làm giàu tất cả 15 queries
- [ ] Chạy CLIP search → top-500 candidates
- [ ] Áp dụng object matching reranking

### Phase D – Q&A (1-2h)
- [ ] Setup Gemini Vision API
- [ ] Chạy VQA cho 3 câu Q&A
- [ ] Validate answers

### Phase E – Final Submission (1h)
- [ ] Format output đúng chuẩn
- [ ] Double-check frame IDs
- [ ] Generate top-100 cho mỗi query
- [ ] Submit

---

## 12. Cải tiến nâng cao (nếu có thời gian)

1. **Sử dụng CLIP ViT-L/14 hoặc ViT-H/14 để verify**:
   - Features cung cấp là ViT-B/32, nhưng có thể dùng ViT-L để re-rank top-20
   - Encode lại top-20 keyframe images với ViT-L → re-score với query embedding ViT-L

2. **BLIP-2 Caption matching**: Generate caption cho keyframes → full-text search

3. **Cross-modal verification**: Dùng LLaVA để xác nhận top-5 candidates trước khi rank cuối

4. **Multi-query fusion**: Tạo 5-10 biến thể query, search tất cả, merge và deduplicate

5. **SigLIP / OpenCLIP models**: Tốt hơn ViT-B/32 cho multi-lingual retrieval

---

## 13. Thông tin kỹ thuật về dữ liệu

- **Keyframes**: Lưu theo thư mục `{video_id}/` → file `.jpg`
- **CLIP features**: File `.npy` per video, thứ tự = sorted keyframe names
- **map-keyframes**: JSON mapping keyframe_name → actual frame_id trong video gốc
- **Objects**: JSON per keyframe, format Faster R-CNN OpenImages V4
- **Media-info**: JSON per video (fps, duration, frame_count)
- **Videos**: L21–L30, một số L26 được chia thành a/b/c/d/e do kích thước lớn

---

## 14. Ghi chú đặc biệt

> **CAUTION – Query Duplicate**: query-p1-8-kis và query-p1-14-kis có nội dung GIỐNG HỆT NHAU. Cần xác nhận lại với BTC hoặc chấp nhận có thể là duplicate query → nộp giống nhau hoặc nộp với diversity cao.

> **NOTE – Dữ liệu**: Đây là dữ liệu Batch 1 của AIC 2025. Có thể tìm được các giải pháp tham khảo từ các đội năm 2025.

> **TIP – Gemini API trên Colab**: Sử dụng `google.generativeai` với API key miễn phí (Gemini Flash) để chạy VQA và translation.

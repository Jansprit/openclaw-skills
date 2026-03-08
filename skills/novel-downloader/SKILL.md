# novel-downloader

下載長篇小說章節並轉換為 PDF 的技能。適用於類似「黃金屋中文」(tw.hjwzw.com) 這類中文小說網站。

## 使用情境

- 需要離線閱讀小說
- 備份喜歡的小說章節
- 將小說轉換為 PDF 方便閱讀

## 網站範例

- **網站**：https://tw.hjwzw.com/
- **小說範例**：仙逆 (Book ID: 1661)
- **章節總數**：2088 章

## 前置需求

```bash
# 安裝 Python 依賴
pip install requests beautifulsoup4 weasyprint

# 安裝中文字型 (Linux)
sudo apt install fonts-arphic-uming fonts-wqy-zenhei
```

## 工作流程

### 1. 取得章節 ID 對應表

網站的章節 URL 格式為：`/Book/Read/{book_id},{chapter_id}`

chapter_id 並非依序遞增，需要從目錄頁解析。

```python
import requests
from bs4 import BeautifulSoup
import re
import json

def cn_to_num(cn):
    """將中文數字轉為阿拉伯數字"""
    if not cn:
        return 0
    if cn.isdigit():
        return int(cn)
    
    cn_to_arabic = {
        '零':0, '一':1, '二':2, '三':3, '四':4, '五':5, '六':6, '七':7, '八':8, '九':9,
        '十':10, '百':100, '千':1000
    }
    
    cn = cn.replace('零', '')
    hundred = ten = one = 0
    
    if '千' in cn:
        parts = cn.split('千')
        hundred += cn_to_arabic.get(parts[0] if parts[0] else '一', 1) * 1000
        cn = parts[1] if len(parts) > 1 else ''
    
    if '百' in cn:
        parts = cn.split('百')
        hundred += cn_to_arabic.get(parts[0] if parts[0] else '一', 1) * 100
        cn = parts[1] if len(parts) > 1 else ''
    
    if '十' in cn:
        parts = cn.split('十')
        ten += cn_to_arabic.get(parts[0] if parts[0] else '一', 1) * 10
        cn = parts[1] if len(parts) > 1 else ''
    
    one = cn_to_arabic.get(cn, 0)
    return hundred + ten + one

def get_chapter_map(book_id):
    url = f"https://tw.hjwzw.com/Book/Chapter/{book_id}"
    resp = requests.get(url, headers={'User-Agent': 'Mozilla/5.0'}, timeout=30)
    resp.encoding = 'utf-8'
    soup = BeautifulSoup(resp.text, 'html.parser')
    
    chapter_map = {}
    
    for link in soup.find_all('a', href=re.compile(rf'/Book/Read/{book_id},\d+')):
        href = link.get('href', '')
        title = link.get_text(strip=True)
        
        match = re.search(rf'/Book/Read/{book_id},(\d+)', href)
        if match:
            chapter_id = int(match.group(1))
            
            # 嘗試解析章節編號
            arabic_match = re.search(r'第(\d+)章', title)
            if arabic_match:
                ch_num = int(arabic_match.group(1))
            else:
                ch_match = re.search(r'第([一二三四五六七八九十百千0-9]+)章', title)
                ch_num = cn_to_num(ch_match.group(1)) if ch_match else 0
            
            if 0 < ch_num <= 2500:
                chapter_map[ch_num] = chapter_id
    
    return dict(sorted(chapter_map.items()))

# 使用範例
CHAPTER_MAP = get_chapter_map(1661)  # 仙逆
print(f"取得 {len(CHAPTER_MAP)} 章")
```

### 2. 下載章節內容

```python
import requests
from bs4 import BeautifulSoup
import re

def download_chapter(book_id, chapter_num, chapter_map):
    """下載單一章節內容"""
    if chapter_num not in chapter_map:
        return None
    
    chapter_id = chapter_map[chapter_num]
    url = f"https://tw.hjwzw.com/Book/Read/{book_id},{chapter_id}"
    
    headers = {"User-Agent": "Mozilla/5.0"}
    resp = requests.get(url, headers=headers, timeout=15)
    resp.encoding = 'utf-8'
    soup = BeautifulSoup(resp.text, 'html.parser')
    
    # 找標題
    title_elem = soup.find('h1')
    title = title_elem.get_text(strip=True) if title_elem else f"第{chapter_num}章"
    
    # 找內文 - 網站結構：<div style="font-size: 20px; line-height: 30px; ...">
    content_div = None
    max_len = 0
    for div in soup.find_all('div'):
        style = div.get('style', '')
        if 'font-size: 20px' in style and 'line-height: 30px' in style:
            text = div.get_text(strip=True)
            if len(text) > max_len:
                max_len = len(text)
                content_div = div
    
    # 斷句處理
    paragraphs = []
    if content_div and max_len > 100:
        full_text = content_div.get_text(strip=True)
        full_text = re.sub(r'^請記住本站域名:黃金屋', '', full_text)
        
        parts = re.split(r'([。！？])', full_text)
        current_para = ""
        for part in parts:
            current_para += part
            if part in '。！？':
                if len(current_para.strip()) > 3:
                    paragraphs.append(current_para.strip())
                current_para = ""
        if current_para.strip():
            paragraphs.append(current_para.strip())
    
    return title, paragraphs
```

### 3. 產生 PDF

```python
from weasyprint import HTML, CSS

def create_pdf(chapters_data, output_path, title_range):
    """將多章節合併為 PDF"""
    html_content = """<!DOCTYPE html>
<html><head><meta charset="UTF-8"><style>
@page { size: A4; margin: 2cm; }
body { font-family: "AR PL UMing TW", "WenQuanYi Zen Hei", sans-serif; font-size: 11pt; line-height: 1.8; }
h1 { text-align: center; font-size: 16pt; margin-top: 15pt; margin-bottom: 10pt; page-break-before: always; }
h1.first { page-break-before: auto; }
p { text-indent: 2em; margin-bottom: 6pt; }
.book-title { text-align: center; font-size: 20pt; font-weight: bold; margin-bottom: 20pt; }
</style></head><body>
<div class="book-title">小說標題 ({title_range})</div>
"""
    
    for i, (title, paragraphs) in enumerate(chapters_data):
        first_class = "first" if i == 0 else ""
        html_content += f'<h1 class="{first_class}">{title}</h1>\n'
        for para in paragraphs:
            if len(para) > 2:
                para = para.replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')
                html_content += f"<p>{para}</p>\n"
    
    html_content += "</body></html>"
    
    html = HTML(string=html_content)
    html.write_pdf(output_path, stylesheets=[
        CSS(string='@page { size: A4; margin: 2cm }')
    ])
```

## 已知問題與解決方案

### 問題 1：章節 ID 跳號

**現象**：網站章節 ID 不是依序遞增，在某個點會大幅跳號。

**原因**：網站章節 ID 來自資料庫，非簡單數學計算。

**解決**：必須從目錄頁解析正確的章節 ID 對應表，不能用公式計算。

### 問題 2：部分章節內容為空

**現象**：下載時某些章節（例如第 312、314 章）沒有內容。

**原因**：這是源網站的問題，網站本身該章節就是空白的。

**解決**：無法從下游解決，這是網站資料問題。

### 問題 3：PDF 字體顯示問題

**現象**：PDF 中文字無法顯示或顯示方塊。

**解決**：
1. 安裝中文字型：`sudo apt install fonts-arphic-uming fonts-wqy-zenhei`
2. 使用 WeasyPrint 產生 PDF，它對 Unicode 支援較好
3. PDF reader 需支援嵌入的字型

### 問題 4：章節編號解析失敗

**現象**：某些章節（如第 53-61 章）無法解析出正確編號。

**原因**：網站章節標題格式不一致，有些沒有「章」字。

**解決**：手動檢查並補充章節映射表，或使用更靈活的正規表達式。

## 輸出範例

```
/home/jansprit/Downloads/xianni/
├── 仙逆_第0001-0050章.pdf   (972 KB)
├── 仙逆_第0051-0100章.pdf   (892 KB)
├── ...
└── 仙逆_第2051-2088章.pdf   (972 KB)  # 含大結局
```

## 相關檔案

- 下載腳本：`/home/jansprit/.openclaw/workspace/download_xianni.py`
- 章節映射表：`/home/jansprit/.openclaw/workspace/chapter_map.json`

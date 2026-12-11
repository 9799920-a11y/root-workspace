# 本机搜索与 OCR 能力盘点（研究记录）

实测时间：2026-12-11，分支 `research/search-ocr-capabilities`，对应 issue #4。

## 已确认
- OS: Linux localhost 5.15.180-android13-8-o-01178-g721d9de77b80 #1 SMP PREEMPT Sun May 10 02:24:38 UTC 2026 aarch64 aarch64 aarch64 GNU/Linux;
- OS 24.04.5 LTS
- find: /usr/bin/find（可列举 /sdcard/DCIM 和 /sdcard/Download）
- python3: 3.12.15, sqlite3 stdlib=True (验证：CREATE TABLE / INSERT / SELECT (1,))
- 存储: / = 457G, 160G used 35%
- /sdcard 目录列表存在: 123云盘, Android, Audiobooks, DCIM, Documents, Download, Movies, Music, My Documents, Pictures, Recordings, BaiduNetdisk 等
- 路径可达: /sdcard/DCIM, /sdcard/Download, /sdcard/Pictures, /sdcard/Documents
- /sdcard/DCIM find 采样 (maxdepth 2) 返回样图: /sdcard/DCIM/Camera/.trashed-*.jpg/heic, share_*.mp4
- /sdcard/Download 采样文件: dsh-our-free-model-3.0.3.tgz, 杂鱼工具箱3.5.sh, keybox.xml, orms_core_config.xml
- git remote: https://github.com/9799920-a11y/root-workspace.git

## 未确认 / 未安装（apt candidates 可安装）
- rg (ripgrep) MISSING; apt Candidate: 14.1.0-1
- fd/fdfind MISSING; apt Candidate: 9.0.0-1
- locate/updatedb MISSING
- tesseract MISSING; apt Candidate: 5.3.4-1build5
- ocrmypdf MISSING; apt Candidate: 15.2.0+dfsg1-1
- pdftotext/poppler-utils MISSING; apt Candidate: 24.02.0-1ubuntu9.11
- exiftool/exiv2 MISSING; apt Candidate: 12.76+dfsg-1 (libimage-exiftool-perl); ImageMagick 6.9.12.98+dfsg1-5.2build2
- sqlite3 CLI MISSING (Python sqlite3 模块可用); apt Candidate: 3.45.1-1ubuntu2.12
- ffmpeg MISSING; convert/magick MISSING
- python packages: PIL=False, pytesseract=False, easyocr=False, paddleocr=False, fitz=False, pypdf=False, PyPDF2=False, pdfplumber=False, docx=False, openpyxl=False, pptx=False, tinydb=False, whoosh=False, rank_bm25=False

## 关键限制
- 递归计数 find 需要 timeout；本机文件量较大需增量索引而非全盘扫描。
- 影像文件（.jpg/.heic/.mp4）未验证 OCR/EXIF 工具链；heic 需额外解码支持。
- /root/research search-ocr-capabilities.md 之前不存在；本笔记为首次落盘。

## 下游依赖
- #3 确定可搜索数据边界与索引生命周期：基于上述 find/python sqlite 可行、rg/OCR/Exif 需安装的事实做决策。
- #5 确定文件修改确认与交付契约：部分依赖搜索/OCR 盘点。

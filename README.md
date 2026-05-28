# Hermes Integration Backend

独立后端接入层：

- 对话接口转发到 Hermes
- 上传、预览、下载、文件信息接口转发到 Mamage

## 启动

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --host 0.0.0.0 --port 8090 --reload
```

## 配置

```env
HERMES_API_URL=http://localhost:8642
HERMES_API_KEY=hermes-server
HERMES_MODEL=hermes-agent

MAMAGE_API_URL=http://localhost:8080
MAMAGE_API_KEY=
```

## 接口

### 对话

```bash
curl -X POST http://localhost:8090/api/chat/send \
  -H "Content-Type: application/json" \
  -d '{"message":"你好","conversation":"demo","stream":false}'
```

### 上传文件

```bash
curl -X POST http://localhost:8090/api/files/upload \
  -F "file=@/path/to/report.pdf" \
  -F "directory=external-project" \
  -F "use_timestamp_dir=true"
```

### 获取文件内容或预览类型

```bash
curl "http://localhost:8090/api/files/content?source=upload&path=external-project/20260527_120000/report.pdf"
```

### 预览文件

```bash
curl "http://localhost:8090/api/files/preview?source=upload&path=external-project/20260527_120000/report.pdf"
```

### 下载文件

```bash
curl -OJ "http://localhost:8090/api/files/download?source=upload&path=external-project/20260527_120000/report.pdf"
```

### 文件信息

```bash
curl "http://localhost:8090/api/files/info?source=upload&path=external-project/20260527_120000/report.pdf"
```

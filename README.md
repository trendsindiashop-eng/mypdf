# QuickPDF

## Setup

```bash
npm install
copy .env.example .env
npm run dev
```

## Production

```bash
npm run build
npm start
```

## API Examples

```bash
curl -X POST http://localhost:5000/api/merge-pdf ^
  -F "files=@C:\path\one.pdf" ^
  -F "files=@C:\path\two.pdf"
```

```bash
curl -X POST http://localhost:5000/api/compress-pdf ^
  -F "files=@C:\path\input.pdf" ^
  -F "quality=medium"
```

```bash
curl -X POST http://localhost:5000/api/summarize-pdf ^
  -F "files=@C:\path\input.pdf"
```

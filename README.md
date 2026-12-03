# Таны алгассан бүх математик (Quarto Book)

Томас А. Гаррити (Thomas A. Garrity)-ийн *All the Math You Missed (But Need to Know for Graduate School)* (2 дахь хэвлэл) номын монгол хэл дээрх Quarto цахим номын эх.

## Хөрвүүлэх

```bash
quarto preview
quarto render --to html
```

## GitHub Pages дээр хэвлэх

`.github/workflows/publish.yml` нь `main` branch рүү push хийх бүрд Quarto номыг HTML хэлбэрээр хөрвүүлж GitHub Pages дээр автоматаар нийтэлнэ. GitHub repository-ийн **Settings → Pages → Build and deployment → Source** хэсгийг **GitHub Actions** болгон тохируулна уу.

# Al-Hikmah Books Catalog (আল-হিকমাহ ক্যাটালগ)

Maintained by **AM Core Studio** — 100% free & ad-free Islamic & History e-library (`com.amcorestudio.alhikmah`).

## Live URLs (GitHub Pages)
- **Catalog JSON API:** `https://frerfree556677-cpu.github.io/al-hikmah-books-catalog/books.json`
- **Privacy Policy (Play Store):** `https://frerfree556677-cpu.github.io/al-hikmah-books-catalog/privacy.html`
- **CDN Fallback (`jsDelivr`):** `https://cdn.jsdelivr.net/gh/frerfree556677-cpu/al-hikmah-books-catalog@main/books.json`

## How to Add a New Book (Without Updating the APK)
1. Upload the compressed PDF as a Release asset inside its category repo:
   - `al-hikmah-books-history`
   - `al-hikmah-books-qaomi`
   - `al-hikmah-books-aliya`
   - `al-hikmah-books-hadith`
2. Upload the `.webp` cover image to `covers/` in this repo.
3. Add an entry to `books` in `books.json`:
```json
{
  "id": "history_001",
  "title": "বইয়ের নাম",
  "arabicTitle": "العنوان بالعربية",
  "author": "লেখকের নাম",
  "cat": "history",
  "sub": "বাগদাদ যুগ",
  "pages": 320,
  "size": "8.4 MB",
  "coverUrl": "https://frerfree556677-cpu.github.io/al-hikmah-books-catalog/covers/history_001.webp",
  "pdfUrl": "https://github.com/frerfree556677-cpu/al-hikmah-books-history/releases/download/v1.0/history_001.pdf",
  "backupUrl": "https://archive.org/download/YOUR_ITEM_ID/history_001.pdf"
}
```
4. Commit to `main`. The app picks it up automatically via Firebase Remote Config.

## Copyright Policy
Only public-domain, open-license, or explicitly authorized books should be listed here. For takedown requests, contact **AM Core Studio** (`frerfree556677@gmail.com` or WhatsApp `+8801647242544`).

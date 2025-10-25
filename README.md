# 🧾 Image to PDF Converter (Browser Script)

This JavaScript utility scans all `blob:` images on a webpage and generates a PDF using [jsPDF](https://github.com/parallax/jsPDF).  
It automatically scales images, preserves aspect ratio, and attempts to use the original filename.

## 🚀 How to Use

1. Open the webpage where your images (with `blob:` URLs) are displayed.
2. Open the **browser console** (Ctrl+Shift+I → Console tab).
3. Copy and paste the script from [`generate-pdf.js`](./generate-pdf.js) into the console.
4. A PDF file will automatically download containing all blob images.

## 🧠 Features
- ✅ Automatically loads `jsPDF` securely via Trusted Types.
- ✅ Converts all `blob:` images on the page to a single PDF.
- ✅ Maintains aspect ratio of each image.
- ✅ Tries to infer the original filename from blob metadata.
- ✅ Pure client-side — no backend required.

## 🧩 Requirements
- Modern browser (Chrome, Edge, or Firefox).
- Internet access (for loading jsPDF).

## 📄 License
MIT License

# ShieldGuard AI — upgraded project

A React + Vite cyber-safety dashboard with screenshot OCR, browser speech recognition, URL and message heuristics, learning quizzes, emergency guidance, a local evidence vault, and a cybercrime report draft assistant.

## Requirements
- Windows 10/11, macOS or Linux
- Node.js 20 LTS or newer (Node 22 LTS recommended)
- Internet connection for the first dependency install and Tesseract language data download
- Chrome or Edge recommended for browser speech recognition

## Run locally (beginner steps)
1. Extract `ShieldGuard-AI-Modern.zip` to a folder you can find easily, such as `Desktop\ShieldGuard-AI`.
2. Install Node.js from https://nodejs.org/ if it is not already installed. Choose the LTS version.
3. Open the extracted folder in VS Code: **File → Open Folder**.
4. Open **Terminal → New Terminal** in VS Code.
5. Check Node and npm:
   ```powershell
   node -v
   npm -v
   ```
6. Install the project packages:
   ```powershell
   npm install
   ```
7. Start the development server:
   ```powershell
   npm run dev
   ```
8. Open the local address shown in the terminal, usually `http://localhost:5173`.
9. To stop the server, click the terminal and press `Ctrl + C`.

## Create a production build
```powershell
npm run build
npm run preview
```
The production files are created in the `dist` folder.

## Features and limitations
- **Screenshot scanner:** Tesseract.js OCR extracts English text in the browser. Review OCR output because image quality, language and layout can affect accuracy.
- **Voice recognition:** Uses the browser Web Speech API. Support varies by browser and device; some browser implementations send audio to their speech service. Do not speak or submit passwords, OTPs, PINs or other private information. Obtain consent before analysing another person's voice.
- **URL and message analysis:** Uses local heuristic rules, not a live threat-intelligence database. A low score is not a guarantee of safety.
- **Learning zone:** Includes short safety lessons and a four-question quiz.
- **Emergency assistant:** Gives general guidance. It cannot call a bank, block a payment, contact police or submit a complaint.
- **Evidence vault:** Stores selected files in this browser's IndexedDB on this device. It is not cloud backup; clearing browser data can remove evidence. Keep original copies separately.
- **Cybercrime report assistant:** Downloads a text draft only. It does not file the complaint. Review details and submit through https://cybercrime.gov.in/ . For financial cyber fraud in India, contact your bank immediately and call 1930 promptly.

## Privacy and safe use
Use only information and recordings you are authorised to process. Do not upload or paste credentials, OTPs, UPI PINs, passwords or highly sensitive personal information. This project is a decision-support demonstration, not a certified security product or legal service.

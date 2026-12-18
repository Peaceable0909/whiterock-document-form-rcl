# WhiteRock document form

The page students use to send their application documents to WhiteRock Educational Services. One static file (`index.html`). Every push to `main` publishes it in three places: GitHub Pages (`.github/workflows/static.yml`), Netlify (site `applicationswr`, https://applicationswr.netlify.app) and Vercel (project `whiterock-document-form-rcl`). Check which address is printed on flyers and QR codes before changing the page. Pull requests get a preview on each host.

## What is here

- `index.html`: the page (markup, styles and script in one file).
- `assets/`: the WhiteRock logo, icons and the three fonts (Bricolage Grotesque, Figtree, IBM Plex Mono). Fonts are served from here, not from Google.
- `privacy.html`: the privacy policy, linked from the footer and beside the Send button. It describes what the form and the portal really do (what is collected, who sees it, which services are used). If the form starts collecting something new, or the systems behind it change, update the policy in the same change.
- `whiterock-admissions-form (1).html`: an older copy of the form from before the rebrand. Nothing links to it.

## What must not change without changing the Apps Script and the portal too

- **Where it posts.** One `POST` to `SCRIPT_URL` (the Apps Script web app) with a `FormData` field `data` holding JSON. It is sent once and never repeated: the script has already made the Drive folder, the sheet row and the email by the time it answers, so a second request would double them. The page does not read the answer.
- **The JSON keys, in this order:** `name, email, phone, country, city, gender, dob, age, counselor, applicationStatus, notes, source, school, program, files`. `files` is a list of `{ name, base64 }`, every file as a PDF, named `<Student name> - <document type>.pdf`.
- **The document types** (`DOC_TYPES`) end up in file names, and the portal matches on them. The spellings (including `REFRENCE`) are part of that contract.
- **"Other" document type.** Choosing `Other` opens a text box for the student to type the document name, which is required before sending. The typed name (with `/ \ : * ? " < > |` removed) replaces `Other` in the file name, so the portal will not match it to a known type.
- **School names** are the visible text of the school options, for example `Regent College London (RCL)`.
- **Lead source.** The answer to "How did you hear about WhiteRock?" is sent as `source` and as `Lead source: Instagram` in `notes`. A link ending in `?src=instagram` pre-selects it (`prefillLeadSource`).
- **Counselor.** "I don't have a counselor yet" means no owner yet; the portal treats it as such.

## How it works

- The helper libraries (jsPDF, mammoth, pdf.js, from cdnjs) load only when a file needs them, so the page itself shows straight away. A download that has not finished after 30 seconds ends with a clear message instead of an endless spinner.
- PDFs are sent as they are. Images, `.docx` and `.txt` are turned into PDFs in the browser. A `.docx` is drawn the way Word shows it (docx-preview + html2canvas, from jsDelivr and cdnjs), page by page, so layout, tables and pictures survive. The PDF is made of page images, so its text cannot be selected. If a `.docx` cannot be drawn, its plain text is sent instead. Where Word did not record its page breaks, the page is cut into page-sized pieces at a blank line.
- Word `.doc`, RTF, PowerPoint and Excel files are refused with a message asking the student to save as PDF or `.docx`. Reading them as text produced scrambled, damaged PDFs.
- **Add more pages.** Each document has an "Add more pages" button. The extra files (PDF, image, `.docx`, `.txt`) are converted and joined after the first file into one PDF (pdf-lib), so the portal still gets one file per document, named as before.
- Progress (the side steps, the ring in the seal and the thin line across the top) follows the same seven required answers plus whether every file has a type.
- The page says only that WhiteRock has received the documents. It does not mention Google Drive or the email address, on purpose.
- Everything that moves uses `transform` and `opacity`, and `prefers-reduced-motion` switches all of it off (the confetti, the bursts and the count-ups included). Keep it that way when adding more.

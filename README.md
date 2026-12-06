# EVI

Job-application portal prototype that checks uploaded documents automatically. Applicants register, upload a resume and certificates (EWS, caste, GATE scorecard), and each file is read and matched against the applicant's name.

## How verification works

1. PDFs are converted to text with `pdf-parse`; images are run through Tesseract OCR (`tesseract.js`; the English model downloads on first run).
2. A file passes if any part of the applicant's name appears in the extracted text.
3. Passing files are kept in `uploads/`; failing files are deleted. The result is shown per document and can be exported as a PDF (`html2pdf.js`).

## Stack

Node.js, Express, EJS, MongoDB (Mongoose), multer, Tesseract.js, pdf-parse, bcrypt

## Run

Needs MongoDB (local by default, or set `MONGODB_URI`).

```sh
cp .env.example .env   # set SESSION_SECRET
npm install
npm start              # http://localhost:3000
```

Passwords are hashed with bcrypt (cost 12), and the session secret and database URI come from the environment.

## Limitations

- Name matching is loose: one matching word is enough, and the content check is a placeholder.
- Documents are linked to users by a filename prefix built from the user's name, so two users with the same name would see each other's files.

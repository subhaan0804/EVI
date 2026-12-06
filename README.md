# EVI

Job-application portal prototype that checks uploaded documents automatically. Applicants register, upload a resume and certificates (EWS, caste, GATE scorecard), and each file is read and matched against the applicant's name.

## How verification works

1. PDFs are converted to text with `pdf-parse`; images are run through Tesseract OCR (`tesseract.js`, English model `eng.traineddata`).
2. A file passes if any part of the applicant's name appears in the extracted text.
3. Passing files are kept in `uploads/`; failing files are deleted. The result is shown per document and can be exported as a PDF (`html2pdf.js`).

## Stack

Node.js, Express, EJS, MongoDB (Mongoose), multer, Tesseract.js, pdf-parse

## Run

Needs MongoDB running locally on `mongodb://localhost:27017`.

```sh
npm install
npx nodemon index.js   # http://localhost:3000
```

## Limitations

This is a prototype, not for real applicant data:

- passwords are stored in plain text and the session secret is hard-coded
- name matching is loose (one matching word is enough) and the content check is a placeholder

# Changelog

## 0.1.4 (released 23 December 2026)

- Excel support is now included by default. `pip install swatva` reads Excel, CSV and SQLite files, with nothing extra to add. The older `pip install "swatva[excel]"` still works.

## 0.1.3 (released 23 December 2026)

- **On PyPI.** Install with `pip install "swatva[excel]"`. No git needed.
- New releases are published to PyPI automatically from GitHub, with no passwords or tokens stored anywhere.
- Tests now run on every Python version from 3.10 to 3.14.
- Five starter issues for new contributors: voter ID, ABHA health ID and passport detectors, Marathi column names, and a Gujarati quick start. See the [good first issues](https://github.com/nirmalpatel008/swatva/labels/good%20first%20issue).
- A one-click GitHub Action that sets up the project's labels and starter issues.

## 0.1.2 (released 23 December 2026)

First tagged release on GitHub: [v0.1.2](https://github.com/nirmalpatel008/swatva/releases/tag/v0.1.2).

- A redesigned report: a short written summary at the top, one table of what was found with advice for each kind of data, and a cleaner section for every table. It reads well on phones, in dark mode and when printed, and still makes no network requests.
- Confidence is shown only when it is not high, so the tables stay quiet.
- swatva.org: links to the DPDP Act and Rules, a questions section, one consistent layout across the page, and a preview card when the site is shared on LinkedIn, WhatsApp or X.
- A contributing guide, issue forms that remind people never to share real data, and a pull request checklist.
- Sponsorship through [GitHub Sponsors](https://github.com/sponsors/nirmalpatel008). Swatva stays free.

## 0.1.1 (November 2026)

- **Try it in your browser** at [swatva.org/try.html](https://swatva.org/try.html): choose an Excel, CSV or SQLite file and get the report on the page. Nothing is uploaded.
- Reads files the way college offices really keep them: title rows above the headers, column names in Gujarati or Hindi, phone and ID numbers stored as numbers, and Excel's UTF-16 "Unicode text" exports.
- A clear message for old `.xls` files instead of skipping them silently.
- A real-world style Excel example (`examples/student_list_sem3.xlsx`) and a downloadable sample data bundle.
- Install straight from GitHub: `pip install git+https://github.com/nirmalpatel008/swatva.git openpyxl`.
- Tests run on Python 3.10, 3.12 and 3.14.

## 0.1.0 (November 2026)

- First release of the **Find** step: scans SQLite databases, CSV and Excel files for Indian personal data (Aadhaar with checksum, APAAR, PAN, mobile, email, bank account and IFSC, date of birth with under-18 count, caste or category, income, disability, gender, address, names in English, Gujarati and Hindi) and identifiers typed into notes fields.
- Writes a masked personal data map as Markdown, HTML and JSON.
- A fake college dataset for trying it safely.
- Website at [swatva.org](https://swatva.org).

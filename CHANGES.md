# Changelog

## v0.1.2 (2026-12-03)

- Credits are now sold as packs on the Moodle Marketplace page; messages and docs that pointed to buying credits on ai-tutor.ai now point there.

## v0.1.1 (2026-10-23)

- Adds `db/upgrade.php`, which the Moodle Marketplace requires for activity modules. No other changes; v0.1.0 was not published.

## v0.1.0 (2026-10-22)

- First release. A course activity where students ask an AI tutor questions and get answers from a document the teacher adds (PDF, DOCX or TXT).
- The tutor answers in the language of the student's question.
- One conversation per student, so the tutor remembers earlier questions. A new document starts new conversations.
- Teachers can switch the tutor off and set a daily number of questions per student (20 by default), and see how many questions were asked.
- Activity completion on view, logs, and backup and restore (conversations only with user data).
- Students' names and email addresses are never sent to the API.
- Uses the Lumination AI Provider's API key. English and Spanish.

# Identity and professional verification

This is LAXORA’s internal platform review checklist, not a claim that it covers every jurisdiction’s licensing obligations. Administrators assess the submitted evidence; the application does not query government, bar council or university databases.

## Required for clients and lawyers

- Account: full name, phone, city, address and uploaded profile picture.
- Application: legal name, country, identity document type (national ID or passport).
- Identity document upload; accuracy declaration and consent to administrator review.

## Additional lawyer information

Complete the professional profile: practice area, biography, education, experience, jurisdiction and location. The application asks for bar council/licensing body, enrollment number and date, bar association, practicing courts, chamber name/address/phone, law degree, university and graduation year. Upload the bar enrollment/license and law degree certificate. If higher-court practice is declared, upload the applicable permission document. Association certificate is optional. Future enrollment dates and graduation years are rejected at submission.

The platform does not require separate identity-document-number text storage; administrators review the private identity evidence. No submitted identity or credential document is exposed on public profiles.

## Workflow

New registration → account listed under admin User management. Saving details or uploading verification documents creates a draft application. Once the saved checklist is complete, the owner submits it. Submission creates a pending admin review and an in-app notification. An admin reviews all fields/files, chooses verified or rejected and writes notes visible to the applicant. Approval updates the lawyer’s public badge and enables booking under the existing booking rules. Client approval is visible in their verification page and the admin record.

Changes to personal/professional details, pictures or documents reset the application to draft and lawyer badge to pending. Owners must resubmit. Rejected applications can be corrected and resubmitted. Review requests include an application version, and stale decisions are refused. Verification application mutations acquire row locks on PostgreSQL. Password changes do not reset verification.

## Files and access

Photos: JPG, PNG or WebP, at most 5 MB and 20 megapixels, decoded with Pillow and saved as a metadata-free JPEG up to 900×900 pixels. All roles can upload/remove their picture. Active public lawyers have public pictures; client/admin pictures are restricted to owner and admins.

Documents: PDF, PNG or JPEG, 10 MB each, maximum 20 combined legacy/new documents per applicant. Media signatures are checked; this is not malware scanning or authenticity analysis. Files are served as downloads to owner/admin only. A production service should add malware scanning, retention policy, monitoring, and operational review procedures suited to its deployment.

Photos/documents use the existing private uploads volume and are included in the supplied backup process. Admin account detail access is logged. Verification decisions and submissions are logged. No document approval occurs automatically.

## Acceptance checklist on your local installation

1. Visit `/`, check the original logo and animation, use client/lawyer/admin entry points.
2. Register a new client or lawyer; confirm they appear under User management without reseeding.
3. Upload a picture on each role’s settings page; check header avatar and Logout on mobile and desktop.
4. Fill verification details, save, upload required evidence and submit. Check missing-item feedback.
5. Admin opens pending application, reviews full information/downloads, rejects with a note; owner sees the note.
6. Correct and resubmit, then approve; confirm client status/lawyer badge changes.
7. Replace a picture or document, confirm draft status and resubmission requirement.
8. Confirm another client cannot download these files. Test client/lawyer direct messages and a booking with an approved lawyer.

# Hijaa, Feature List

Version 3.16, December 20, 2026

Web platform for Arabic reading practice for children aged 7 to 12 who struggle with reading, with parent follow up, Specialist support, and read-only Specialist review.

| Feature | What it does | Priority |
|---|---|---|
| Google sign in | Parents, Specialists, and admins sign in with Google only, with a 30 day session. | Must have |
| Parent PIN | A PIN locks parent areas. Elevation expires after 15 minutes of inactivity. Entry locks for 15 minutes after 5 consecutive wrong attempts with progressive backoff, and a PIN reset needs full account re-authentication. | Must have |
| Child profiles and consent | A parent adds up to 5 children, each with separate consent and data. | Must have |
| Consent withdrawal | A parent withdraws consent for one child from settings after re-authentication. Practice stops immediately, no new processing takes place, the child becomes inaccessible to the Specialist and Support, pending invitations cancel, and the existing Child → Specialist assignment remains stored but inactive for access. Deletion remains available. Withdrawal does not delete data; data stays unprocessed on the same profile until the parent deletes it or gives consent again. The Parent may still request a Data Copy for that child while consent is withdrawn without re-consenting. | Must have |
| Questionnaire | A parent answers 6 questions and sees a plain result with no diagnosis. | Must have |
| Background questions | Optional parent questions that never block exercises and are not shared with Specialists. | Must have |
| Initial assessment | Fixed short tasks show the child level before practice starts. | Must have |
| Levels 0 to 6 and stories | Reading practice from sounds and letters to sentences and stories. | Must have |
| AI generated practice and tests | After the assessment, practice and test questions are generated for the child level and skill, with automated checks before display. | Must have |
| Backup questions | If generation fails, the child gets approved bank questions first, then fixed backup questions. | Must have |
| Speech exercises | The child practises sounds and reading aloud with speech feedback. | Must have |
| De crowding tools | Word spacing, word cards and a reading ruler make text easier to follow. | Must have |
| Hint ladder and stars | Wrong tries bring more help, and stars are never removed. | Must have |
| Mascot customiser | Stars unlock accessories for the child mascot. | Must have |
| Progress tracking | Parents see skill results, stars, attempts, last played and active minutes. | Must have |
| Bi weekly summary | Every 14 days, parents see active minutes and completed exercises. | Must have |
| Daily reminder | A parent can opt in to a daily practice reminder. | Must have |
| Parent audio praise | A parent records praise that stays on the device only. | Must have |
| Long session notice | After 30 minutes of continuous play, the parent gets one notice per session and cannot stop the session from the platform. | Must have |
| Local storage and sync | Answers are saved on the device and synced when internet returns. | Must have |
| Web notifications | Parents who agree get web notices, with a copy inside the platform. | Must have |
| Specialist admission | Specialist is the single external reviewer role. No Specialist enters the platform before their documents are reviewed and they are admitted by an admin. | Must have |
| Specialist search and parent assignment | Parents search admitted Specialists and assign one specific child to one Specialist. Parent is the only actor who creates a Child → Specialist assignment; Admin does not assign children, and Specialist cannot create or remove assignments. There is no all-children or global Specialist scope. | Must have |
| Specialist review access | A Specialist reads only children currently assigned to them by their Parent and with active consent, including individual questionnaire answers labelled as parent answers, with no edit or delete. Background B3 to B8 stay hidden. Specialist access requires both an active Parent-created assignment and active consent. | Must have |
| Consent-scoped access | Consent withdrawal makes the child inaccessible to the Specialist and Support immediately. The existing assignment remains stored and inactive; it is not deleted or recreated solely because consent was withdrawn. Re-consent resumes the same child profile and allows access to resume using the existing assignment; a new invitation or assignment is not required solely because consent was withdrawn. | Must have |
| Specialist invitations | A Specialist invites a known parent by phone number, 10 per day, ending after 14 days, inside the website only. An invitation does not create a child assignment; the Parent assigns a specific child separately. | Must have |
| Chat | A parent and a Specialist assigned to that parent's child exchange text messages only, scoped to the valid Specialist–Parent relationship created by the Child → Specialist assignment. Specialists cannot open chats with unrelated parents or access unrelated parent conversations. | Must have |
| Chat and assignment lifetime | New chat messages require an active Parent-created assignment and active consent. While consent is withdrawn, the Specialist loses chat access and the chat closes, staying readable to the parent while the parent account exists. When an assignment ends by parent revoke or Specialist self-deletion, the chat closes and stays readable to the parent while the parent account exists. Chat is deleted only when the parent deletes the child or account. | Must have |
| Ratings | Parents rate Specialists with stars and an optional comment. | Must have |
| Report and block | A parent or Specialist can report and block harmful contact within an assigned parent–Specialist communication scope. | Must have |
| Specialist account deletion | A Specialist deletes their own account after re-authentication. Their access ends immediately, chats close and stay readable to the parent while the parent account exists, affected parents are notified in the platform, and child data is untouched. | Must have |
| Free price display | Prices show struck through with FREE and مجاني لفترة محدودة: 99 EGP per month, 249 EGP for 3 months, and 899 EGP per year, as configuration values changeable before any paid launch, with no payment, card, or automatic renewal. | Must have |
| Admin review | Admins review Specialists, reports and child progress for support while consent is active; withdrawn-consent child data is inaccessible to Support, which cannot access, inspect, prepare, or expose it during normal support handling, while general account and product assistance may continue without exposing it and Support may explain the Data Copy process generally. Data Copy preparation and release remain the separate authorized workflow for a specific child and requesting parent. Admins see grouped success measures with no child names. | Must have |
| Parent data copy | A parent authorized for a specific child requests a copy from settings after re-authentication, including while that child's consent is withdrawn and without re-consenting. The authorized Admin-controlled workflow prepares the copy using only data the parent is entitled to receive and releases it inside the platform after re-authentication; no email is sent. If the child is re-consented before release, the pending request remains valid without a new request. If the child is deleted before release, no copy containing deleted child data is released. Requesting or receiving a copy does not resume processing or Specialist access. | Must have |
| Question bank review | Admins approve, edit or reject generated questions for backup use. | Must have |
| Generation controls | Admins can stop generation and cap its monthly spend. | Must have |
| Data deletion | A parent can delete one child independently or delete the parent account. Single-child deletion deletes only that child's personal and application data from active systems, including the child profile, consent, questionnaire and background answers, assessments, practice data, progress, skill and exercise performance, speech results, Specialist assignments, invitations, chats related to that child, reports and report evidence related to that child, uploaded files and copies, notifications, summaries, and child-specific attempt logs; the parent account and other children remain active. Deleting a parent account deletes all parent and child personal and application data from active systems, including parent account and profile, child profiles, consent, questionnaire and background answers, assessments, practice data, progress, skill and exercise performance, speech results, Specialist assignments, pending invitations, chat messages, reports and report evidence, uploaded files, notifications, summaries, and data copies. Child-specific attempt logs are deleted, not anonymized. Specialist credential documents and review records, permanent bank questions, grouped counts without child identifiers, and system-level aggregated AI token usage by model (input tokens, output tokens, requests) with no user or child identifiers are retained. Withdrawal of consent does not delete data by itself and does not end the assignment. | Must have |
| Deletion on devices | When a parent deletes one child or the parent account, the server deletes the authoritative data first and invalidates active sessions for the affected parent account. Online devices clear affected local data. An offline device cannot be wiped remotely while offline; when it next opens or reconnects, it checks current account and child state, clears affected IndexedDB data, locally stored praise audio, and pending outbox events, and never uploads old outbox events for the deleted child or account. No device inventory is required. | Must have |

## Out of the MVP

| Feature | What it does | Priority |
|---|---|---|
| Flutter mobile app | The same platform as a mobile app. | Won't have now |
| Actual payment | Parents pay for a subscription. | Won't have now |
| Specialist edited plans and exports | Specialists edit plans, export reports, or use multi clinic tools. | Won't have now |
| Adult content | Reading practice made for adults. | Won't have now |
| Keyboard shortcuts | Desktop keyboard control. | Won't have now |
| Video calls | Live video between Specialist and parent. | Won't have now |
| Diagnosis and treatment | Medical diagnosis or treatment claims. | Won't have now |
| Operational backup and restore | No backup or restore system in the MVP; post-MVP and TBD. | Won't have now |

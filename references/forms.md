# MyInfoVault forms and quirks (version 5.7.1, December 2026)

Base: `https://myinfovault.ucdavis.edu`. Check the version in the page footer; if it has
changed, read a form's fields before trusting the ids below.

## List pages
`/miv/ItemList?type=<type>` and, for publications, `&recordClass=publication`.

| Section | type |
|---|---|
| Journals | `journal` (publication) |
| Preprints | `preprints` (publication) |
| Presentations (publication type) | `presentation` (publication) |
| Abstracts | `abstract` (publication) |
| Grants and contracts | `grant` |
| Committees (service) | `committee` |
| Administrative activities | `administrativeactivity` |
| Advisory boards | `advisoryboard` |
| Thesis committees | `thesis` |
| Trainees / mentees | `trainee`, `mentee` |
| Courses | `course` |
| Workshops, conferences, presentations, short courses | `knowledge-gathering` |
| Honors | `honor` |
| Education, employment | `education`, `employment` |
| Patents, position, interests | `patent`, `position`, `interest` |

Each record is a `div.entry` with `.year`, `.author`, `.title`, `.journal` spans, an Edit
button `#E<recordId>` and a Delete button `#D<recordId>`. "Add a New Record" is `#E0000`.
New and imported records show "Added Today" / "Imported Today".

Many people keep talks under `knowledge-gathering`, not under Presentations. Read both
before deciding something is missing.

## Form field ids
Every form saves with `#save` and cancels with `#popupformcancel`.

- **Journal / preprint:** `year`, `statusid`, `typeid` (13 = preprint; 2 is what Add by DOI
  sets), `title`, `journal`, `author`, `editor`, `publisher`, `city`, `volume`, `issue`,
  `pages`, `doi`, `link`, `contribution`, `significance`. There is no PubMed ID field.
- **Grant:** `typeid` (1 Research), `statusid` (1 Active, 2 Submitted, 3 Completed,
  4 Not Awarded), `title`, `source`, `number`, `amount`, `oncampusamount`,
  `offcampusamount`, `startdate`, `enddate`, `submitdate`, `effort` (percent), `roleid`
  (1 PI, 7 Co-PI, 2 Co-I, 4 Collaborator, 8 Other), `picount`, `principalinvestigator`,
  `pilist`, `link`, `description`, `contribution`. **`pilist` is required when status is
  Active**; without it the save fails quietly. There is no subaward role.
- **Committee:** `typeid` (1 Department, 2 School/College, 3 Campus, 4 Systemwide, 5 Other
  University, 6 Other Non-University), `year`, `role`, `description`.
- **Administrative activity:** `title`, `startyear`, `endyear`, `percenteffort`.
- **Thesis committee:** `startyear`, `endyear`, `studentname`, `committeeposition`
  (MEMBER, CHAIR, COCHAIR), `degreetype` (MASTERS, DOCTORATE, PHD), `degreestatus`
  (INPROGRESS, AWARDED), `degreeyear`, `position`, `positionyear`. No place for qualifying
  exams or external examinations; those fit under Committees.
- **Workshops/talks:** `datespan`, `title`, `gatheringroleid` (4 Invited Speaker, 6 Keynote,
  1 Organizer, 2 Presenter, 3 Participant, 5 Other), `audience`, `location`, `headcount`,
  `link`.

Other sections were read but not written in the trial; list the form's inputs first.

## Ways to add papers
- **PubMed Download** (link on the Journals page): name search plus year range, tick boxes,
  Save. It removes duplicates only against entries that already have PubMed IDs, and the
  name search returns other people with the same surname and initial. Choose by hand.
- **Add by DOI** (box on Journals, Preprints, Presentations): it runs when focus leaves the
  box (Tab), not on Enter. It opens a prefilled Add form. Before saving, rewrite authors
  (Crossref gives `Last, First`), fix `&amp;` in journal names, and for preprints set
  `typeid` to 13 and `journal` to the server name. It stores no PubMed ID, so PubMed
  Download will offer the same paper again later; tell the person.
- **Import Publications** (`/miv/import/publications`): EndNote XML or RIS files.
- **Import Grants** (`/miv/import/grants`): from Aggie Experts by date. Returned 403 in the
  trial.

## Editing efficiently
Typing field by field takes about 90 seconds a record. Opening the form and setting values
by script takes about 10:

```js
// on the list page
document.getElementById('E<id>').click();
// on the form, after it loads
const g=i=>document.getElementById(i);
if(!g('title').value.includes('<words from the expected title>')) 'ABORT';
else { g('volume').value='23'; /* ... */ g('save').click(); 'saved' }
```

Always keep the title guard. Wait two to four seconds after each click or save.

## Quirks
- **Delete uses a browser `confirm()` box**, which freezes the Chrome extension. After the
  person has approved the deletions in chat, set `window.confirm = () => true` on the list
  page, click `#D<id>` one at a time with a pause, reload, and check. One delete in the
  trial needed a second attempt.
- Element references go stale after a save or reload. Re-find before clicking; a stale
  click once landed on "Resequence".
- Script results that contain URLs or query strings are blocked by the extension, and long
  results are cut near 1,000 characters. Strip URLs and return compact text, or store the
  result on `window` and read it in slices.
- A long page can make a screenshot time out; wait and retry.

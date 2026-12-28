# Open Source Contributions

Welcome to my open-source contribution portfolio! This repository documents my contributions to open-source projects and my journey as a developer.

---

## 1. Sotto Access

**Project:** Sotto Access

**Repository:** https://github.com/getsotto/sotto-access

**Pull Request:** [#222 – Include organisation in notifications page title](https://github.com/getsotto/sotto-access/pull/222)

**Issue:** [#212](https://github.com/getsotto/sotto-access/issues/212)

**Status:** Merged

**Branch:** `fix/notification-organisation-title`

### Contribution Details
- Updated the notifications page title to dynamically include the organisation name.
- Added automated tests using `NotificationViewTest`.
- Covered successful, service-unavailable and access-denied scenarios.

### Technologies Used
- Java
- Spring Boot
- JUnit
- Git
- GitHub

---

## 2. OpenELIS Global

**Project:** OpenELIS Global

**Repository:** https://github.com/DIGI-UW/OpenELIS-Global-2

### PR #5591 – Correct Dashboard Search Filters

**Pull Request:** [#5591](https://github.com/DIGI-UW/OpenELIS-Global-2/pull/5591)

**Issue:** [#5348 – Notebook dashboard search results can belong to other filters](https://github.com/DIGI-UW/OpenELIS-Global-2/issues/5348)

**Status:** Merged

**Branch:** `fix/notebook-dashboard-search-filters-5348`

#### Contribution Details
- Fixed tag filter encoding using `encodeURIComponent()` to handle special characters.
- Implemented request cancellation using `AbortController` to prevent stale search results.
- Fixed the All Entries action to clear tag and date filters correctly.
- Added regression tests covering all three reported issues.

### PR #5721 – Fix Patient Search Race Condition

**Pull Request:** [#5721 – Ignore stale patient selection responses](https://github.com/DIGI-UW/OpenELIS-Global-2/pull/5721)

**Issue:** [#5339 – Patient search race condition](https://github.com/DIGI-UW/OpenELIS-Global-2/issues/5339)

**Status:** Merged

**Branch:** `fix/patient-search-race-5339`

#### Contribution Details
- Implemented request ID tracking to identify the latest patient-selection request.
- Prevented outdated asynchronous patient-selection responses from overwriting the currently selected patient.
- Added cleanup to prevent stale responses from updating the component after unmounting.
- Added regression tests covering patient-selection race conditions and component unmounting.

### Technologies Used
- JavaScript
- React
- TypeScript
- Vitest / Jest
- Git
- GitHub

---

## 3. BharatBox

**Repository:** [itspsr/bharatbox](https://github.com/itspsr/bharatbox)

**Issue:** [#92 – Add a test for unavailable language storage](https://github.com/itspsr/bharatbox/issues/92)

**Pull Request:** [#138 – Test language switching without localStorage](https://github.com/itspsr/bharatbox/pull/138)

**Branch:** `test/language-without-localstorage-92`

**Status:** Merged

### Contribution Details
- Added a browser regression test for language switching when browser `localStorage` is unavailable.
- Simulated a `SecurityError` when accessing browser localStorage.
- Verified that selecting Hindi navigates successfully to `/hi/`.
- Verified that the HTML `lang` attribute is correctly set to `hi`.
- Tested responsive setup pages at 360px, 768px and 1440px.

### Technologies Used
- Python
- Playwright
- Docker
- Git
- GitHub

---

## 4. Annapurna

**Project:** Annapurna

**Repository:** https://github.com/ShashankS1011/Annapurna

**Pull Request:** [#367 – Refactor: Centralize notification channel constants](https://github.com/ShashankS1011/Annapurna/pull/367)

**Issue:** [#326 – Centralize notification channel constants](https://github.com/ShashankS1011/Annapurna/issues/326)

**Status:** Merged

**Branch:** `fix/326-centralize-notification-channel-names`

### Contribution Details
- Centralized notification channel IDs and channel name resource references in `AnnapurnaApp.java`.
- Eliminated duplicated notification channel constants.
- Established a single source of truth for notification channel configuration.

### Technologies Used
- Java
- Android
- Gradle
- Git
- GitHub

---

*More contributions coming soon!*

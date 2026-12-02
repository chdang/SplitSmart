# Project 2.4 Testing: User & Group Management

**Author:** Darius
**Area:** user sign-up and login (R1–R3) and group creation, editing, and ownership (R8, R18, R19)

## How to run

All commands run from the project root. Gradle 8.7 needs JDK 21 (it fails on JDK 25):

```sh
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
export ANDROID_HOME="$HOME/Library/Android/sdk"
```

| What | Gradle command | Android Studio |
|---|---|---|
| My white-box tests | `./gradlew :app:testDebugUnitTest --tests '*UserGroupManagementUnitTest'` | Open `app/src/test/java/edu/usc/splitsmart/logic/UserGroupManagementUnitTest.java` and click the green ▶ next to the class or a method. |
| My black-box tests (emulator must be running) | `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=edu.usc.splitsmart.UserGroupManagementEspressoTest` | Open `app/src/androidTest/java/edu/usc/splitsmart/UserGroupManagementEspressoTest.java` and click the green ▶ next to the class or a method. |
| All unit tests / all instrumented tests | `./gradlew test` / `./gradlew connectedAndroidTest` | Right-click `app/src/test/java` or `app/src/androidTest/java` and choose **Run 'All Tests'**. |

Every Espresso test resets the app before it starts: it logs out, deletes `splitsmart.db`, and calls `AppServices.init` again, so it starts from the seeded sample data on the login screen. The seeded accounts are `tommy@`, `alex@`, `sam@`, `jordan@`, and `priya@usc.edu`, all with the password `password`. Seeded group "Apartment 4B" is owned by Tommy, and Alex, Sam, and Jordan are members.

---

## Black-box tests (Espresso)

**Location (all five):** folder `app/src/androidTest/java/edu/usc/splitsmart/`, file `UserGroupManagementEspressoTest.java`

### BB-1: `signUpWithNonUscEmailIsRejectedAndCreatesNoAccount`
- **Author:** Darius
- **Description:** On the sign-up screen, fills a form where every field is valid except the email, `test@gmail.com`, and taps Create account. It checks that the email field shows "Use an @usc.edu email address" and the screen stays open. It then goes back and tries to log in with that email, and checks that login fails with "Wrong email or password", which shows no account was created. To run it, click ▶ next to the method or use the class command above.
- **Rationale:** Equivalence partitioning on the email field. The classes are a valid USC email, a well-formed email from another domain, and a malformed email. This test uses the middle class, which an app checking only the format would accept wrongly. All other fields are valid so the email is the only thing that can cause the rejection. The login step confirms the account wasn't saved, not just that an error appeared.
- **Bug found:** None

### BB-2: `signUpWithTakenEmailOrUscIdShowsErrorOnThatField`
- **Author:** Darius
- **Description:** Signs up with Tommy's email typed in a different case (`TOMMY@usc.edu`) and a new USC ID, and checks the email field shows "An account with this email already exists". It then changes to a new email with Tommy's USC ID (`1234567890`), checks the USC ID field shows "An account with this USC ID already exists", and checks the email error has cleared. To run it, click ▶ next to the method.
- **Rationale:** R2 says email and USC ID are unique. This test covers both duplicate classes separately, so each error is shown to land on the right field. The email is in a different case on purpose, because an app that compares emails case-sensitively would let a second account through.
- **Bug found:** None

### BB-3: `signUpBoundaryValuesRejectJustOutsideAndAcceptJustInside`
- **Author:** Darius
- **Description:** First submits a 9-digit USC ID and a 7-character password, and checks both fields show their errors ("Enter your 10-digit USC ID" and "Use at least 8 characters"). Then it types an 11-digit ID and checks the field keeps only the first 10 digits. Finally it submits `0000000000` with the password `12345678`, checks the app returns to the login screen with the new email filled in, logs in, and checks the new user lands on an empty group list. To run it, click ▶ next to the method.
- **Rationale:** Boundary value analysis. The USC ID must be exactly 10 digits, so the test uses 9, 10, and 11. The password must be at least 8 characters, so it uses 7 and 8. The all-zeros ID checks that the app counts digits instead of treating the ID as a number. Logging in at the end shows the boundary values produce a working account.
- **Bug found:** None. My first draft expected an error for 11 digits, but the field has `maxLength="10"`, so an 11th digit can't be typed at all. That is correct behavior, so I changed the test to match.

### BB-4: `createGroupWithInvalidInputIsRejectedAndNotSaved`
- **Author:** Darius
- **Description:** Logs in as Tommy and opens New group. Adding `not-an-email` shows "Enter a valid email address", and adding Tommy's own email shows "You're already in the group". Then it adds `alex@usc.edu` and `ghost@usc.edu`. Tapping Create with a blank name shows "Required". After entering the name "Trip", tapping Create shows "No SplitSmart account for: ghost@usc.edu". Finally it goes back and checks that "Trip" is not on the group list. To run it, click ▶ next to the method.
- **Rationale:** Equivalence partitioning of the member email (malformed, the creator's own email, has an account, has no account) and the group name (blank or non-blank). One invalid class is introduced at a time so each error message is tied to its cause. Alex is a valid email added before the unknown one, so the test also checks that only the missing email is reported. The last check confirms nothing was saved.
- **Bug found:** None through the UI. The screen catches a blank name before calling the handler. The white-box test WB-4 found that the handler itself accepts a name made only of spaces.

### BB-5: `ownerCreatesAndRenamesGroupAndMemberCannotEditIt`
- **Author:** Darius
- **Description:** Tommy creates "Road Trip" with the description "Spring break" and member Alex, and lands on the group page. As owner, Tommy taps Edit group, renames the group to "Road Trip 2026", saves, and sees the new title. Tommy then logs out from Profile, and Alex logs in. Alex sees "Road Trip 2026" on their group list, opens it, and the Edit group action is not shown. To run it, click ▶ next to the method.
- **Rationale:** The happy path for R19 (create a group with members) and R18 (only the owner may edit), checked from both users' points of view. Using two real accounts shows that the membership was actually saved (Alex sees the group) and that the owner check depends on who is logged in, not just which screen is open.
- **Bug found:** None

---

## White-box tests (JUnit and Robolectric)

**Location (all five):** folder `app/src/test/java/edu/usc/splitsmart/logic/`, file `UserGroupManagementUnitTest.java`

These tests call the real handlers (`DefaultUserSignUpHandler` and `DefaultGroupHandler`) against the real SQLite repositories on a freshly seeded database. Robolectric supplies the Android `Context` and SQLite, so no mocks or refactoring were needed. To run one, click ▶ next to the method in Android Studio, or run `./gradlew :app:testDebugUnitTest --tests '*UserGroupManagementUnitTest.<method>'`.

### WB-1: `registerNormalizesInputAndChecksDuplicateEmailBeforeUscId`
- **Author:** Darius
- **Description:** Targets `DefaultUserSignUpHandler.register`. It submits `"  Tommy@USC.EDU "` together with Tommy's USC ID, so both are duplicates, and expects `DUPLICATE_EMAIL`. That shows the email is trimmed and lowercased, and that the email check runs before the USC ID check. Next it submits a new email with `" 1234567890 "` and expects `DUPLICATE_USC_ID`, which shows the ID is trimmed. Finally it registers a new account with padded, mixed-case input and checks the saved name, email, and ID are trimmed and the email is lowercase, and that the stored password hash is not the plain password.
- **Result:** Pass
- **Bug found:** None

### WB-2: `registerRejectsEachInvalidFieldOnItsOwn`
- **Author:** Darius
- **Description:** The `INVALID_INPUT` guard has four conditions joined by OR: blank name, blank USC ID, empty password, and an email that doesn't end in `@usc.edu`. The test makes each condition true on its own while the others stay valid (MC/DC). The email condition is tested twice: `a@usc.edu.com`, which contains but doesn't end with `@usc.edu`, and `a@gmail.com`. Every case must return `INVALID_INPUT`, and no account may be created.
- **Result:** Pass
- **Bug found:** None. Note: the handler does not enforce the 10-digit USC ID or the 8-character password minimum. Only `SignUpActivity` does. The UI is currently the only way to sign up, so I left this as it is.

### WB-3: `createGroupAddsOwnerOnceAndDeduplicatesEmails`
- **Author:** Darius
- **Description:** Targets the member loop in `DefaultGroupHandler.createGroup` with 0, 1, and many emails. With no emails, the owner is the only member. With one email, the members are Tommy and Alex. The many case is `TOMMY@usc.edu, alex@usc.edu, Alex@USC.edu, sam@usc.edu`, which includes the owner's own email and the same email twice in different cases. It must produce exactly 3 members (Tommy, Alex, and Sam) and must not hit a duplicate-key error.
- **Result:** Pass
- **Bug found:** None

### WB-4: `createGroupReportsAllMissingEmailsAndRejectsBlankNames`
- **Author:** Darius
- **Description:** Covers the error paths of `createGroup`. A list with two unknown emails around one known email must fail with `MISSING_ACCOUNTS`, and `getDetails()` must list exactly the two unknown emails, in order. A name of `""` and a name of `"   "` must each fail with `INVALID_INPUT`. After all of this, Tommy's group count must be unchanged.
- **Result:** Pass after the fix. It failed on the first run.
- **Bug found:** Yes, **Bug 1** below. `createGroup` checked `name.isEmpty()` without trimming, so a name made only of spaces created a group with a blank name. **Fixed.**

### WB-5: `updateGroupWithExistingMemberEmailKeepsEachMemberOnce`
- **Author:** Darius
- **Description:** Logs Tommy in, then calls `updateGroup` on Apartment 4B to rename it and add `alex@usc.edu` (already a member) and `priya@usc.edu` (new). The method's documentation says "Existing members stay", so the call must succeed, the group must be renamed, Priya must be added, and every member must appear exactly once.
- **Result:** Pass after the fix. It failed on the first run.
- **Bug found:** Yes, **Bug 2** below. Adding an email that already belonged to a member crashed with `SQLiteConstraintException`, after the rename had already been saved. **Fixed.**

---

## Bug log

| # | Bug | Caught by | File and lines changed | Fix and why |
|---|---|---|---|---|
| 1 | `createGroup` accepted a group name made only of spaces. The check was `name.isEmpty()`, so `"   "` passed and a group with a blank title was saved. The New group screen trims the name first, so only other callers of the handler could hit this, but the handler's documentation promises `INVALID_INPUT` for blank names. | WB-4 (`createGroupReportsAllMissingEmailsAndRejectsBlankNames`). First run: `Expected INVALID_INPUT but got null`. | `app/src/main/java/edu/usc/splitsmart/logic/DefaultGroupHandler.java`, lines 46 and 67 | The check is now `name.trim().isEmpty()`, and the trimmed name is what gets saved. This matches how `DefaultUserSignUpHandler` already trims its input. |
| 2 | `updateGroup` crashed when given an email that already belonged to a member. It passed every email's user ID to `addMembers`, and the insert broke the `group_members (group_id, user_id)` primary key: `SQLiteConstraintException: UNIQUE constraint failed`. The rename was written before the crash, so the update was left half done. The Edit group screen blocks existing-member emails, which is why the black-box tests can't reach this, but the handler's documentation says "Existing members stay". | WB-5 (`updateGroupWithExistingMemberEmailKeepsEachMemberOnce`). First run: `Unexpected handler failure` caused by the `SQLiteConstraintException` above. | `app/src/main/java/edu/usc/splitsmart/logic/DefaultGroupHandler.java`, line 208 | The loop now skips users who are already members (`else if (!groups.isMember(groupId, u.getId()))`), so `addMembers` only inserts new rows. Existing members stay as they are, which is what the documentation says. |

These were test problems, not app bugs, so they are not in the table:
- My first Espresso run crashed with `NoSuchMethodException: InputManager.getInstance` before any test step ran. Espresso 3.6.1 doesn't support the emulator's newer Android image. The team's `build.gradle.kts` on `main` had already moved to Espresso 3.7.0, which fixes it.
- With a 5-second wait, three Espresso tests timed out. Every test rebuilds the database, and seeding it plus each login runs PBKDF2 at 100,000 iterations, which takes several seconds on the emulator. I raised the wait to 30 seconds. This isn't a correctness bug, but login does feel slow on low-end devices.

---

## Coverage

**Criteria:** statement (line) coverage and branch coverage, measured with JaCoCo on `UserGroupManagementUnitTest` alone (5 tests, final run).

| Code under test | Line | Branch |
|---|---|---|
| `DefaultUserSignUpHandler` (whole class: `register`) | **17/17 = 100%** | **12/12 = 100%** |
| `DefaultGroupHandler.createGroup` (including its background task) | **16/16 = 100%** | **8/8 = 100%** |
| `DefaultGroupHandler.updateGroup` (including its background task) | 19/24 = 79% | 10/16 = 62.5% |
| **All three targeted methods combined** | **52/57 = 91%** | **30/36 = 83%** |
| `DefaultGroupHandler` (whole class, for context) | 40/115 = 35% | 18/56 = 32% |

`updateGroup` is not fully covered because WB-5 only runs its success path. The remaining branches are the not-logged-in, wrong-actor, not-found, and not-owner checks. The rest of `DefaultGroupHandler` (`deleteGroup`, `getGroup`, monthly statistics, and so on) is outside these 5 tests. Teammates' tests and the existing `DefaultGroupHandlerOwnerCheckTest` cover parts of it.

### Reproducing the numbers

**Gradle:**
```sh
./gradlew :app:testDebugUnitTest --tests '*UserGroupManagementUnitTest' :app:createDebugUnitTestCoverageReport
open app/build/reports/coverage/test/debug/index.html
```
In the report, open `edu.usc.splitsmart.logic` and then `DefaultUserSignUpHandler` or `DefaultGroupHandler`. The background-task code shows up as `lambda$register$0`, `lambda$createGroup$0`, and `lambda$updateGroup$6`. Coverage is turned on by `enableUnitTestCoverage = true` in the `debug` build type of `app/build.gradle.kts`. The `JacocoTaskExtension` block in that file is needed so the Robolectric tests aren't reported as 0%.

**Android Studio:** right-click `UserGroupManagementUnitTest` and choose **More Run/Debug → Run 'UserGroupManagementUnitTest' with Coverage**. The Coverage window then shows Class, Method, Line, and Branch percentages for `edu.usc.splitsmart.logic`. If Branch is missing, open **Run → Edit Configurations… → (the test config) → Modify options → Coverage settings**, choose **JaCoCo** as the runner, and enable **Branch coverage**. Studio's numbers can differ slightly from the Gradle HTML report because of how it counts lambdas. The Gradle report is the source of the figures above.

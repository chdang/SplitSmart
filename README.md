# SplitSmart

SplitSmart is an Android app (Java) for USC students to record shared expenses in a group, split them fairly, and see who owes whom.

Team 02 (DDACK), CSCI 310 Project 2.

## Contents

- [Running the app](#running-the-app)
- [Project structure](#project-structure)
- [Features](#features)
  - [Accounts and profile (R1–R5)](#accounts-and-profile-r1r5)
  - [Groups (R8, R18–R19)](#groups-r8-r18r19)
  - [Expenses (R6–R11)](#expenses-r6r11)
  - [Balances and settling up (R12–R14, R16)](#balances-and-settling-up-r12r14-r16)
  - [History, search, and monthly summary (R15, R17)](#history-search-and-monthly-summary-r15-r17)
  - [Receipts](#receipts)
  - [Payment reminders](#payment-reminders)
- [Money](#money)
- [Database](#database)
- [Tests](#tests)
- [Team workflow](#team-workflow)

## Running the app

1. Install a recent version of [Android Studio](https://developer.android.com/studio).
2. Clone this repo, then choose **File → Open** in Android Studio and select the cloned folder.
3. Let Gradle sync finish. If Android Studio offers to upgrade the Android Gradle Plugin, it's safe to accept.
4. Run the `app` configuration on an emulator or phone with Android 8.0 (API 26) or newer.

Log in with `tommy@usc.edu` and the password `password`.

The database is seeded with five sample accounts (`tommy@usc.edu`, `alex@usc.edu`, `sam@usc.edu`, `jordan@usc.edu`, and `priya@usc.edu`), all with the password `password`, plus two sample groups with no expenses. Tommy owns "Apartment 4B", and Alex, Sam, and Jordan are members. Everything is stored in SQLite on the device and survives closing the app. Uninstalling the app clears local data, and the next launch recreates the sample accounts and groups.

### Building from the command line

Gradle 8.7 needs JDK 21 and fails on JDK 25. There is no `local.properties` in the repo, so set `ANDROID_HOME` yourself:

```sh
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
export ANDROID_HOME="$HOME/Library/Android/sdk"
./gradlew assembleDebug          # build the app
./gradlew testDebugUnitTest      # unit + Robolectric tests
./gradlew connectedAndroidTest   # Espresso tests (emulator must be running)
```

## Project structure

The code follows the layers in our design document. Each layer only talks to the one below it.

| Folder (`app/src/main/java/edu/usc/splitsmart/`) | Layer | What goes here |
| --- | --- | --- |
| `ui/` | Presentation | Activities, layouts, and adapters, grouped by screen (`auth`, `group`, `expense`, `balance`, `report`, `reminder`, `profile`, `common`). No business rules. |
| `logic/` | Business logic | Handler interfaces and their `Default…` implementations: sessions, sign-up, groups, expenses, balances, receipts, reminders. Also `SplitCalculator`. |
| `repository/` | Database management | `UserRepository`, `GroupRepository`, `ReceiptRepository`, `ReminderRepository` and their SQLite implementations. The only code that talks to the database. |
| `model/` | Data | Plain data classes: `User`, `Group`, `Expense`, `ExpenseShare`, `Settlement`, `Receipt`, `Reminder`, and so on. |
| `fake/` | Test doubles | In-memory handlers used before the real ones existed. |

Screens never call repositories directly. They call handlers through `AppServices`, which decides whether each handler is the real one or a fake. Database work runs off the main thread, and callbacks come back on the main thread.

## Features

### Accounts and profile (R1–R5)

- **Sign up** requires a full name, an `@usc.edu` email, a 10-digit USC ID, and a password of at least 8 characters, entered twice. Email and USC ID must be unique. Emails are compared case-insensitively, so `TOMMY@usc.edu` counts as a duplicate of `tommy@usc.edu`. Each error is shown on the field that caused it.
- **Log in** with email and password, and **log out** from the profile screen. A wrong email or password shows one generic message, so the screen doesn't reveal which accounts exist.
- Passwords are hashed with PBKDF2 (`PBKDF2WithHmacSHA256`) and a random salt per password (`PasswordHasher`). The iteration count is stored in the hash, so it can be raised later without breaking old accounts.
- **Profile** lets you change your name. Email and USC ID are shown read-only, which is how they stay unchangeable.

### Groups (R8, R18–R19)

- Create a group with a name, an optional description, and members added by the email they signed up with. The creator becomes the **owner** and is added once, even if they type their own email. Duplicate emails are ignored. If any email doesn't belong to an account, every missing one is reported together. Names made only of spaces are rejected.
- Only the owner can rename the group, edit its description, add members, or delete it. Other members see it read-only.
- Deleting a group asks for confirmation first, then deletes its expenses, shares, settlements, receipts, and reminders for every member.
- The group page lists expenses and links to Balances, Settle up, History, and Summary.

### Expenses (R6–R11)

- An expense has a description, amount, category (Food, Housing, Transportation, Entertainment, Other), payer, optional note, and the members it's split between.
- **Split types:** equal, percentage, or exact amounts. A live preview shows each person's share, computed by the same `SplitCalculator` that saves it, so the preview always matches what's stored.
- The creator can record a payment made by another member. Only the creator can edit or delete an expense, and changing the payer doesn't hand over edit rights.
- The date is set when the expense is created and stays the same after edits. The form shows it read-only as "Date added", so editing an expense can't move it to a different month.
- Editing keeps the expense ID, creator, creation time, and group, and replaces its shares in a single transaction. Deleting it also deletes its shares and receipts.

`SplitCalculator.calculate(totalCents, splitType, allocations)` works without Android or a database. Use a `LinkedHashMap` to specify participant order.

- **Equal:** leftover pennies go to the first participants ($10 / 3 → 3.34, 3.33, 3.33).
- **Percentage:** must add up to exactly 10000 basis points (100%). Rounding pennies go to the largest fractional remainders, and ties go to whoever comes first.
- **Exact:** the amounts must add up to the total.

A share can be zero, but the total must be positive. All three modes handle totals up to `Long.MAX_VALUE` without overflowing. Percentage shares also store the original basis points, so reopening the edit form doesn't rebuild percentages from rounded cents.

For reports, `ExpenseHandler.getExpenses(groupId, userId, fromDate, toDate, callback)` filters by user and date. Pass `null` for any filter you don't need. A user matches if they're the payer or a participant (a zero share counts), but not just because they created the expense. Both dates are inclusive. Results are sorted newest expense date first.

### Balances and settling up (R12–R14, R16)

- **Balances** shows how much you owe and how much you're owed in the group, plus your overall net position.
- **Who owes whom** nets each pair of members against each other, so if A owes B $10 and B owes A $4, it shows one $6 debt.
- Balances aren't stored. They're recalculated from expenses and settlements every time you open a balance screen, so edits, deletions, and new payments show up right away.
- **Settle up** records a payment between you and another member. A toggle sets whether you paid them or they paid you, so either person can record it. A payment can't be more than what's actually owed, and it can have an optional note.
- Whoever recorded a payment can **edit or delete** it from History. Anyone else sees it read-only, with a message saying who recorded it.
- Expenses can still be edited after a settlement, even if that leaves someone with a negative balance. The checklist allows this approach.

### History, search, and monthly summary (R15, R17)

- **History** shows every expense and payment in the group in one list, each labeled Expense or Payment. You can:
  - search by description, note, category, or member name,
  - filter to All, Expenses, or Payments,
  - sort by newest, oldest, largest amount, or smallest amount.
- **Monthly summary** steps through months and shows the number of expenses, the total spent, and a breakdown by category. Expenses are grouped by the date they were created. Only group members can see a group's statistics.

### Receipts

The expense form has a Receipts section. While adding an expense, the creator can attach photos from the system photo picker. The photos are saved along with the expense. While editing, adding or deleting a receipt is saved right away. Tapping a thumbnail opens the full image.

**Scan receipt** opens Google's document scanner from Google Play services. The scanner finds the receipt's edges, flattens and crops the image, and can capture up to five pages. Each page becomes its own receipt, and a multi-page scan is saved completely or not at all. On devices without Google Play services, the button opens the camera app instead. Neither option needs camera permission. The camera returns its photo through a `FileProvider` that can only reach one cache folder.

Every member of the group can view receipts. Only the expense's creator can add or delete them, the same rule as for editing the expense. Photos are shrunk to 1600 px on the long side and stored as JPEG `BLOB`s (≤ 1 MB each) in the `receipts` table. Permission checks are in `DefaultReceiptHandler`, and the SQL is in `SqliteReceiptRepository`.

### Payment reminders

On the **Who owes whom** screen, each member who owes you money has a **Remind** button. After you confirm, they get an in-app reminder for the amount they owe you right now, after expenses and settlements are netted. Members who owe you nothing don't get the button. If they pay you back before you press it, you see a message and the balances refresh.

Reminders you've received are under the bell icon on the groups screen, and a banner there shows how many are unread. Each reminder shows who sent it, the amount, the group, and the date. Unread reminders are bold and marked **New**, and you can mark each one read or unread. Tapping a reminder marks it read and opens that group's balances so you can settle up.

A reminder keeps the amount from when it was sent. `DefaultReminderHandler` checks who can remind whom, using the balance netting from `DefaultUserGroupBalanceHandler`. Only the person who received a reminder can change whether it's read.

## Money

All amounts are stored as whole cents in a `long`, never as `double` or `float`. $12.50 is `1250`. Amounts with more than two decimal places are rejected (`Money.parseHundredths`). Percentages are stored in basis points: 25.5% is `2550`, and 100% is `10000`.

## Database

`SplitSmartDatabase` is SQLite. Each upgrade keeps existing data:

| Version | Change |
| --- | --- |
| 1 | Users, groups, members, expenses, expense shares, settlements |
| 2 | Optional stored percentage on expense shares |
| 3 | Optional notes on expenses and settlements |
| 4 | `receipts` table (JPEG `BLOB`, cascades with its expense) |
| 5 | `reminders` table (cascades with its group) |

## Tests

```sh
./gradlew testDebugUnitTest      # all JUnit + Robolectric tests (real SQLite)
./gradlew connectedAndroidTest   # all Espresso tests
```

The unit tests cover split rounding, large amounts, invalid input, permission checks for the current user and the creator, inclusive date filters, data that survives reopening the database, share replacement and deletion, and transaction rollback. Each Espresso test resets the app first: it logs out, deletes `splitsmart.db`, and reinitializes the seeded data.

### Project 2.4 testing contributions

| Area | Black-box (Espresso, `app/src/androidTest/`) | White-box (JUnit/Robolectric, `app/src/test/`) | Writeup |
| --- | --- | --- | --- |
| User and group management (R1–R3, R8, R18–R19) | `UserGroupManagementEspressoTest` | `UserGroupManagementUnitTest` | [TESTING_WRITEUP_Darius.md](TESTING_WRITEUP_Darius.md) |
| Expense management (R6–R8) | `ExpenseManagementEspressoTest` | `DefaultExpenseHandlerTest`, `ExpenseIntegrationTest` | — |
| Balances (R12–R14) | `BalanceBlackBoxEspressoTest` | `BalanceCalculationWhiteBoxTest`, `DefaultUserGroupBalanceHandlerTest` | — |
| Settlements and splitting (R9–R11, R16), tests 16–20 | `SettlementsAndSplittingBlackBoxTest` | `SettlementsAndSplittingWhiteBoxTest` | [kyuhong-tests-16-20.md](docs/testing/kyuhong-tests-16-20.md) ([PDF](output/pdf/splitsmart-kyuhong-tests-16-20.pdf)) |
| History and monthly summary (R15, R17) | `HistoryMonthlyEspressoTest` | `HistoryMonthlyWhiteBoxTest`, `HistoryFilterWhiteBoxTest`, `MonthlyStatisticsTest` | — |
| Receipts | `ReceiptManagementEspressoTest`, `ReceiptScanningEspressoTest` | `ReceiptIntegrationTest` | — |
| Reminders | `PaymentReminderEspressoTest` | `ReminderIntegrationTest` | — |

To run a single class, for example:

```sh
./gradlew :app:testDebugUnitTest --tests '*UserGroupManagementUnitTest'
./gradlew :app:connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=edu.usc.splitsmart.UserGroupManagementEspressoTest
```

For JaCoCo coverage, add `:app:createDebugUnitTestCoverageReport`. The report is written to `app/build/reports/coverage/test/debug/index.html`. Unit test results are in `app/build/reports/tests/testDebugUnitTest/index.html`, and Espresso results are in `app/build/reports/androidTests/connected/debug/index.html`.

Testing found and fixed these bugs: a group name made only of spaces was accepted; adding an email that already belonged to a member crashed after the rename had already been saved; and owner checks were missing from `updateGroup`/`deleteGroup`.

**Emulator tips:** Espresso tests are slow on emulators (1–3 minutes each), and the first test after a cold boot can time out during setup, so rerun it alone to check. If every test fails with `RootViewWithoutFocusException`, a launcher "App Not Responding" dialog has probably taken focus. Check with `adb shell dumpsys window | grep mCurrentFocus`.

## Team workflow

- `main` is protected. Nobody pushes to it directly.
- Work on a branch named `feature/<short-name>`, such as `feature/split-calculator`.
- Open a pull request into `main` and get one teammate's approval before merging.
- Pull `main` into your branch at least once a day to avoid big merge conflicts.
- Commit each working piece separately, with a message that says what it does.
- Each requirement (R1–R19) has a GitHub issue. Write `Closes #<issue>` in the pull request that finishes it.
- Changes to shared files (models, handler interfaces, `AppServices`) go in their own small pull request that the team agrees on.

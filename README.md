# Batuvio

Batuvio is an expense tracker and bill split app for India. You can scan a bill, speak or type an expense, and split a restaurant bill with friends. It works without login, and the data stays on the phone.

**Google Play:** [Batuvio: Expense & Bill Split](https://play.google.com/store/apps/details?id=com.codewithbhai.batuvio)

## Features

- Scan a bill: the shop name, items and total are read on the phone
- Add an expense by voice or text, for example "chai par 20"
- Split a bill item by item, with tax and service charge shared in the right parts
- Monthly budget for each category, with alerts at 80% and 100%
- Questions about your spending, answered from your own data
- Reports with charts and a comparison with last month
- History with search and filters
- Home screen widget
- Daily reminder and CSV export
- Dark mode and many Indian languages

## Tech stack

- **Language:** Dart with Flutter, and Kotlin for the home screen widget
- **State and navigation:** Riverpod, go_router
- **Storage:** Drift (SQLite), SharedPreferences
- **Bill scan:** ML Kit document scanner and text recognition, on the device
- **Voice:** speech_to_text
- **Charts:** fl_chart
- **Widget:** Jetpack Glance

## Architecture

- The code is organised by feature, with the repository pattern.
- Screens watch Riverpod providers, providers call repositories, and only repositories read and write the database.
- Money is stored as whole paise, not as decimal numbers.
- Bill text, quick entries and questions are understood by parsers on the phone.

## Screenshots

Screenshots are on the [Google Play page](https://play.google.com/store/apps/details?id=com.codewithbhai.batuvio).

## Source code

The source code is private. I can explain the design and my work on this app in an interview.

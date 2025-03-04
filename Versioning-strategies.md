# Versioning strategies

## Semantic Versioning

Semantic Versioning is a versioning strategy that is based on three numbers separated by dots: `MAJOR.MINOR.PATCH`. The numbers have the following meaning:

- `MAJOR` is incremented when you make incompatible API changes.
- `MINOR` is incremented when you add functionality in a backwards-compatible manner.
- `PATCH` is incremented when you make backwards-compatible bug fixes.

## Calendar Versioning

Calendar Versioning is a versioning strategy that is based on the date of the release. The version number is the date of the release in the format `YYYY.MM.DD`. For example, the version number for a release on the 1st of January 2020 would be `2020.01.02`.

In the example above, the version number `2020.01.02` has the following meaning:

- `2020` is the year of the release and represents the **MAJOR** portion of the release, a significant yearly milestone.
- `01` is the month of the release and represents the **MINOR** portion of the release. It indicates a secondary increment that is less significant than the yearly milestone.
- `02` is the day of the release and represents the **MICRO** portion of the release, used for minor changes, patch releases and bug fixes.
- Optionally, you can add a **MODIFIER** portion to the version number to indicate the type of release (e.g., `2020.01.02-alpha`). The modifier can be any string that you choose.


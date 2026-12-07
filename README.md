# Amer Kallajo portfolio

The **Publish portfolio** workflow builds the `master` branch of [amerkallajo-portfolio](https://github.com/amerkallajo/amerkallajo-portfolio) and publishes it at [amerkallajo.github.io](https://amerkallajo.github.io/).

The December 2026 redesign was merged in [`cb8a7e3`](https://github.com/amerkallajo/amerkallajo-portfolio/commit/cb8a7e3e4163b3cfbb49363e6d264f2271e3d9b3). The first-load improvements are in [`7e2d489`](https://github.com/amerkallajo/amerkallajo-portfolio/commit/7e2d4893023a56f514c53d684ffd89cbbb2bd994). The previous production source is available on [backup/pre-portfolio-redesign-2026-12-02](https://github.com/amerkallajo/amerkallajo-portfolio/tree/backup/pre-portfolio-redesign-2026-12-02).

The site rebuilds on pushes to this repository’s `main` branch and on a daily schedule. To build it after a source-only change, open **Actions**, choose **Publish portfolio**, and select **Run workflow**.

## Multilingual portfolio

Source release: [5229c8c](https://github.com/amerkallajo/amerkallajo-portfolio/commit/5229c8c23e97ee93ba47d6d63a77994a9dafef93).

- Arabic: https://amerkallajo.github.io/
- German: https://amerkallajo.github.io/portfolio/de/
- English: https://amerkallajo.github.io/portfolio/en/

The existing German Human API profile remains at /de/.

Public contact details were updated across the portfolio and its metadata in [`b085f2e`](https://github.com/amerkallajo/amerkallajo-portfolio/commit/b085f2e86086f61abcf83c8af0a47838c14e5e20).

The multilingual homepage now highlights two project examples and a direct project inquiry in [portfolio PR #19](https://github.com/amerkallajo/amerkallajo-portfolio/pull/19). Existing public URLs are unchanged.

The home animation now uses Signal Terrain, a short 3D terrain reveal with no playback controls ([portfolio PR #20](https://github.com/amerkallajo/amerkallajo-portfolio/pull/20)).

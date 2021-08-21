Workflows should be:

1. Tag `vX.X.X-rcX` to publish _internal_ version APP and draft a pre-release.
    - All feature should be set up in `vX.X.X-rc1`
    - `vX.X.X-rc2~n` should use to fix something wrong in `rc1`
2. Tag `vX.X.X` to publish _beta_ version APP and draft a release.
    - It will also create changeling on `android/fastlane/metadata/android/...`
    - Release content will copy from `vX.X.X-1`
3. Trigger workflow **Deploy to Play Store** in `lane` equals `promote_to_production` promote _beta_ to _production_ APP
4. Go to Play Store to manually publish it.

Latest update by [PR](https://github.com/evan361425/flutter-pos-system/pull/97)
# Release Run Book

## Introduction

This document outlines the steps required to create a release for the project. Since this is a fork, you can either pull upstream changes or make changes of your own.

The fork ships only through Swift Package Manager. Customer.io's iOS SDK depends on it in its `Package.swift`, and the wrapper SDKs get it through the iOS SDK. Versions of `AnalyticsSwiftCIO` already on CocoaPods trunk stay there, and new releases aren't published to CocoaPods.

## Steps

1. **Pull Upstream Changes or Make Own Changes**

   Decide whether you need to pull changes from the upstream repository or make your own modifications.

2. **Test in Sample Apps**

   To ensure the changes are working correctly, test them in the [sample apps](https://github.com/customerio/customerio-ios/tree/main/Apps).

   Update the `Package.swift` file of the SDK to fetch the changes you want to test
   ```swift
           .package(name: "CioAnalytics", url: "https://github.com/customerio/cdp-analytics-swift.git", .branch("test"))
   ```

   We validate it on `APN-UIKit` and `CocoaPods-FCM`, which both get the SDK through Swift Package Manager.

3. Merge the changes

    Once you are satisfied with the changes, merge them into the `main` branch. Just create the PR of the `test` branch to the `main` branch.

4. Release

    Once tested and merged, we can now create a release to then later update our SDK and make it available to the customers.

    ### Steps to create a release
    - Go to `Actions` tab in the repository
    - Click on `Release workflow`
    - Select `Run Workflow`, add the tag name in the `Tag to create`
    - Format of tag we currently follow is `1.5.13+cio.1`
    - Click on `Run Workflow`

    What this action does is
    - It creates a tag with the name you provided
    - It creates a release with the tag

    Then point the iOS SDK's `Package.swift` at the new tag.

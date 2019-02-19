This Wiki is specific to the Kin Dev Platform SDK for the migration to the Kin Blockchain. The official documentation for the migration is available for each SDK: [Android](https://kinecosystem.github.io/kin-ecosystem-sdk-docs/docs/migration_android.html) and [iOS](https://kinecosystem.github.io/kin-ecosystem-sdk-docs/docs/migration_ios.html).

Please refer to the official documentation to understand the minimum versions of the SDKs, the changes in the flow and required changes in your implementation. Below are a number of questions that were asked by our developers with our answers.

## Technical
### Do we need a new SDK?
No, all you will need is the updated version of the Kin Dev Platform SDK everyone is using in the first Kin Developer Program. With the update 0.9 of the Android SDK, `Kin.Start()` was introduced, which is needed for the migration and is similar to iOS.

## Is the flow of the migration different between android and iOS?
The flow is the same, but there are different events and documentation available for the different platforms. See the documentation for iOS and Android.

## What happens to my new users entering the app during and after the migration? Do they need to go through migration?
If the flag has been raised then their accounts are auto created on the new blockchain. If they are a new user, they don’t have to go through the migration.

## How to check the API is flagged and is there a check for the version of blockchain the user is on?
You can make an API call to our server to see if your app was migrated, this is the URL: `https://api-prod.developers.kinecosystem.com/v1/config/blockchain/<appId>` and it returns either '2' (current blockchain) or '3' (new blockchain)

## Is there a way to tell if the user has migrated or not?
In Android developers can call `Kin.getKinSdkVersion()` which returns `KinSdkVersion`, an enum. Possible values are `OLD_KIN_SDK` or `NEW_KIN_SDK`, these refer respectively to the current blockchain and the new Kin Blockchain.
**NOT CONFIRMED YET**In iOS developers should check isMigrated, The value is persistent and will remain across sessions unless the user removes and re-installs the app.

## Where in my user flow should I do `Kin.start()`?
`Kin.start()` should get fired early in your user flow. The user should be migrated before they can start earning in your application.

## Do the users need the QR code?
The key pairs will be the same so users can still use the QR code if they have saved them from backup and restore. We always recommend suggesting to your users to use backup and restore.

## Is the migration indicator on the server?
Yes, the database is in the server side.

## What happens to the transaction history?
**CLARIFY**Can’t see it on the blockchain, but it will be there on their account ID

## What happens to the transaction history of my shared wallet? Is there a way to show it?
You will still be able to see the history on the previous blockchain using the [Laboratory](https://laboratory.kininfrastructure.com/#?network=public) and can use the same public key to view transaction history on the [new laboratory](https://laboratory.kininfrastructure.com/#?network=public).

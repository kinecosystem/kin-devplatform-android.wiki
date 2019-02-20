This Wiki is specific to the Kin Dev Platform SDK for the migration to the Kin Blockchain. The official documentation for the migration is available for each SDK: [Android](https://kinecosystem.github.io/kin-ecosystem-sdk-docs/docs/migration_android.html) and [iOS](https://kinecosystem.github.io/kin-ecosystem-sdk-docs/docs/migration_ios.html).

Please refer to the official documentation to understand the minimum versions of the SDKs, the changes in the flow and required changes in your implementation. Below are a number of questions that were asked by our developers with our answers.

## Technical
### Do we need a new SDK?
The Dev Platform SDK has been updated to support the migration. Except for a small change in how the SDK is initialized, everything else is the same. [Android's latest release](https://github.com/kinecosystem/kin-devplatform-android/releases) and [iOS's latest release](https://github.com/kinecosystem/kin-devplatform-ios/releases) are available for download.

Both SDKs introduced a new flow for `Kin.Start()`, which is needed for the migration and is similar to iOS.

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

# Issues and Errors
## Will launching a new app using the platform SDK before the migration cause any issues?
No, but you will need to migrate your new users on that application to the new blockchain. It might be best to launch after the migration flag is raised so that those users are automatically created on the Kin Blockchain.

## What happens when a user that is migrated tries to send Kin to a user that is not migrated? (peer  to peer)
The transaction will succeed, but the recipient will not be able to receive their Kin until they also migrate. The balance and transaction histories for the two users might look out of sync until both users are on the Kin Blockchain.

## What happens when a user that is NOT migrated tries to send Kin to a user that is already migrated? (opposite of previous question)
Users that have the latest SDK should be automatically migrated with `Kin.start()` is called. If a user hasn't updated their app the transaction will fail with the exception ‘MigrationNeededException’. You should recommend or force an update of the app in this case so that the user can execute transactions again.

Please note that ALL transactions for this user will fail since the developer wallet (your wallet) will also be migrated to the Kin Blockchain.

## Since peer to peer transactions don’t work across the two blockchains, wouldn’t it be better to do the burn after the migration?
We are mitigating this risk by handling transactions from users in the new Kin Blockchain to users on the old blockchain. We can't unfortunately do the same the other way around.

It's also important to remember that keeping the two blockchains active and in sync might become a problem over time, so we want to help users move as quickly as possible once the migration process is initiated for an app.

## What happens if the migration is happening when the user is doing the earn?
If a user started the app before the migration started, then the migration process is initiated and the user is about to receive Kin (earn), an exception will be raised and the transaction will not happen. In Android the exception is ‘MigrationNeededException’, in iOS it is ‘KinMigrationError.migrationNeeded’.
Developers can call ‘Kin.start()’ to re-initiate the migration process or the user can close the app and re-open it.

## What happens if the migration is happening when the user is doing the earn in the marketplace? 
The transaction will be successful, but the user will not see the Kin in their balance and in their transaction history until they are migrated. This is because when the `earn` completes KIN are sent to their new wallet on the Kin Blockchain.

## What happens if the user is in the burning process and the app crashes or loses connection?
The migration will suspend at the last successful step and will restart when the user starts the app again. If you see it failing continuously, please log the error and handle it with a message for the user. Communicate directly with Kin about the error providing the logs, user ID and public address involved.

## What happens if the migration gets killed, does it restart?
Please re-execute the migration. This will continue the migration from where it was killed in the previous attempt.

## If I go to production premature, will it have catastrophic failures?
As of Feb 11th developers can go to production with the latest SDK.

## Can we get a list of most common hiccups from the first few developers that migrate?
_We will keep updating this FAQ as we go through the migration process with each partner._

# Timing
## When do you expect the migration to be complete?
We want to work with the developers in the program to align with their schedule. We will not be turning off the previous blockchain any time soon, but would like everyone to update their SDK, and publish to their respective app stores in the next Month (Feb - March). The most important thing is that a large percentage of your users update their app with the new SDK before raising the migration flag so that migration is smooth.

## What are the current thoughts around timing for turning the old blockchain off?
The most important thing is that we try to get all active end users migrated successfully so they continue to have a great experience using Kin. A decision on time will be shared as the migration progresses.

# Support
## Do I have to ask the user if they would like to migrate?
Short answer is no. We have looked at legal and compliance and found that we don’t have to ask permission.

## Could we force the migration if a peer to peer transaction is attempted across blockchains?
Due to compliance, even though you don’t have to outright ask, you can’t force their account to migrate without the action of the user in opening their app.

## What happens if a user doesn’t want to move their data and history of transactions?
We are not actually moving the history. The new account will be a fresh account with just the transaction to restore the balance from their old wallet. From the user interface perspective, the transaction history is actually saved on our server and we will just add new transactions to the server. The server isn’t changed at all; the public address, private key and history are the same. The old blockchain history will still be there to check.

## Will the Kin team be on a call during the time of migration?
Please let us know when you plan to migrate so we are aware and plan to be online with you. Please fill out [this google form](https://goo.gl/forms/17DialU71C6rvbEh1) to let us know your migration plan.

## How can I get help with the migration?
Our team does have a support ticketing system which creates tickets for Alex Cohen to manage when you email devsupport@kinecosystem.com. Please be sure to email us and if your issue is more urgent, post it on slack in #migration or message Andrea or Alex directly.
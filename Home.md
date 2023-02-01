Welcome to the PRADIP-MFP-ADAPTER wiki!

Install MobileFirst Components and SDKs
Ensure that you have [NodeJS](https://nodejs.org/en/) and [npm](https://www.npmjs.com/get-npm) downloaded and installed.

MobileFirst CLI
Install the MobileFirst CLI by running the following command:

npm install -g mfpdev-cli
Ionic SDK
Install latest Ionic 3 and Cordova version by running following command:

npm install -g cordova ionic
MobileFirst 8.0 Server
Ensure that you have installed and started MobileFirst 8.0 server locally. More details on how to run MFP Server locally is [here](http://mobilefirstplatform.ibmcloud.com/tutorials/en/foundation/8.0/installation-configuration/development/mobilefirst/#mobilefirst-server).

Create a New Ionic Project
Create a new Ionic 3 project with a blank template by entering the command below.

ionic start MFPUserLogin blank
navigate to application folder and add the platform by running following command.

cd MFPUserLogin
ionic cordova platform add ios

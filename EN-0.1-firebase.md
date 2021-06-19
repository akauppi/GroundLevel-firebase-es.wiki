<!--
Previous: [0. Setting up the development environment](EN-0.md)
-->

# 0.1 Firebase

>*These instructions are a translation from a course material held in Finnish, during Apr-May 2021, for Hacklab Helsinki.*

Firebase is a sub-brand and product family of Google. Its purpose is to ease creation and operation of mobile and web applications. Originally, Firebase was meant for Android and iOS apps. Web entered the game slightly later.

In the core of the product is authentication, which has been integrated with other components (databases, storage) so that things work pretty seamlessly together.

Firebase is a "serverless" technology, meaning the developer does not need to code and maintain the back-end systems. Those are provided as services, under the Firebase name.


## Does this cost something?

If you wish to just get acquainted with web development, using Firebase, you can create an account without payment methods (a credit card). Firebase calls this the "Spark" level.

You can also deploy applications using the Spark level, but with certain restrictions. Especially (since summer of 2020) Cloud Functions deployments are excluded from Spark and require a pay-by-use "Blaze" level account.

The sample application uses Cloud Functions. You can still take part developing those in the course, but deploying them to the cloud under your account - making your own application using them - requires Blaze.

Additional information: [Firebase Pricing](https://firebase.google.com/pricing)

Signing up for Blaze is merely a question of principle. The free tier of Firebase is so wide that you shouldn't get any costs, until your app starts to be become popular.

It might be best to start with "Spark" and lift up to Blaze when you first need to. :)


## Creating a Firebase account

[![](images/firebase-launch.png)](https://firebase.google.com)

Study their material for a while, and when you feel like it, push that `Get started`.

>![](images/firebase-google-sign-in.png)

Looks like you need a Google account in order to be a customer for Firebase. Seems understandable.

Note: A Google account is different from GMail email address! You can create such for *any* email address that you own, following these instructions:

<details style="border: 1px dashed blue; padding: 1em;">
<summary>Creating a Google account for any email address</summary>

First: [official instructions](https://support.google.com/accounts/answer/27441?hl=fi) (Google)

1. Go to [Create Google account](https://accounts.google.com/signup/v2/webcreateaccount?flowName=GlifWebSignIn&flowEntry=SignUp) page
2. Choose

   ![](images/google-account-use-current-email.png)
   ("Use my existing email address")

   Now the dialog changes so that you are not created a gmail account, but your current email will be used as an identification to *all* Google systems.

3. Check your email for a message from Google and feed an id received from them to the input field.

   >![](images/google-account-code-input.png)

4. You should now be able to sign into Firebase with your existing email address. 
</details>


## Firebase project

Click `Create a project`.

Give the project a name.

![](images/firebase-project-naming.png)

The name needs to be *globally unique*, meaning no other Firebase user can already use the project name you are claiming.

One cannot change the name afterwards, and it will show up in your application's URL (unless you use a separate, private domain). Otherwise the name doesn't matter that much. The course author's convention (see the pic) is to append the current data as part of the project name.

Press `Continue`.

Google now tries to have you accept Google Analytics as part of the project. They might have their reasons, but there is little if any use of it in a web project. The application template we use has been made so that it *does not require* Google Analytics.

If you wish, you can always set the analytics on (or off) also afterwards.

Switch `Enable Google Analytics for this project` off.

![](images/firebase-project-no-google-analytics.png)

Press `Create project`.

...Takes a while...

![](images/firebase-console-app.png)

The Firebase components are available for mobile apps (iOS, Android), web apps, Unity game engine and C++.

The icon marked with an arrow represents web apps in the Firebase console.

You can press it. We'll create an "app" that is needed eg. for authentication.

>The Firebase "app" terminology really means a collection of deployment configuration.
>
>As part of the "app", you can let Firebase know, who is responsible for privacy protection etc. If your app wouldn't use authentication, you could skip this step.
>
>You can also leave this for later on the course. Likely it will be needed once you are deploying the front end to the cloud.

- Give a suitable name to your app (can be changed later)

   ![](images/firebase-project-app-naming.png)

- Press `Register app`

Next the Firebase console presents some JavaScript code that it asks to be included in your app. *Do not do anything.* You get this information on the course in another way (via the Firebase CLI tool) - you can also always return here later to see them, if you need to.

Press `Continue to console`.

You now have a project and it includes an "app". The project functions on Spark level.

![](images/firebase-project-summary.png)


### Firestore and enabling Auth

We are going to use at least Cloud Firestore (a database) and authentication. You need to enable these in the console.

- Firebase console > `Build` > `Firestore` > `Create database`

   ![](images/part0/firestore-mode.png)

   Leave the choice of `Start in production mode`. It does not matter, since we are soon going to replace the Security Rules from the repo. Press `Next`.
   
   ![](images/part0/firestore-region.png)

   Certain Firebase components, such as Cloud Firestore, require you to select the geographical area, in which datacenters your project gets run.

   You should choose something close to your users. **Choose under the "Regional" options!** Multi-region means operation across multiple datacenters, with added costs and resilience (but unnecessary in our case).

- Firebase console > `Authentication` > `Sign-in method`

   Choose `Google` authentication. We're going to use it in the application.

   You may need to provide some information, regarding authentication. These are presented to the user when logging into the app. You can change them, later.

   ![](images/part0/auth-google-enable.png)

Whether you select `europe-west2` or `europe-west6` does not matter in practise. You can study the Firebase regional offerings in [Cloud Function locations](https://firebase.google.com/docs/functions/locations).

>Correction: The locations are divided to "Tier 1" (more mainstream; slightly cheaper) and "Tier 2". The choice does affect to billing, but only in the case you exceed the free tiers.

We are ready for the next phase, where we steer the created project from the command line.


## Command line tool

Instructions online normally advice you to install an npm package named `firebase-tools` globally on your machine.

This is no longer necessary on recent `npm`. You can use such tools via the `npx` startup command, instead.

Also, the repo has been created in a way that wraps most use of `firebase-tools` under Docker, and the rest happens within CI/CD. As a developer, you need to use `firebase-tools` directly only for:

- manual deployment to staging

It is, however, good to be aware of this tool.


### Firebase login

Let's do one more thing, before the course can begin.

The following command connects your local user account to your Firebase account, so that `npx firebase-tools` can steer it in the future. This is needed for deploying to the cloud.

```
$ npx firebase-tools login
i  Firebase optionally collects CLI usage and error reporting information to help improve our products. Data is collected in accordance with Google's privacy policy (https://policies.google.com/privacy) and is not used to identify you.

? Allow Firebase to collect CLI usage and error reporting information? No

Visit this URL on this device to log in:
https://accounts.google.com/o/oauth2/auth?client_id=56358...-...

Waiting for authentication...
```

<img src="images/firebase-cli-auth.png" width=300 />

The command authenticates you with the help of a browser. You have now given the `npx firebase-tools` command the right to act *on your behalf* - to create resources and control them. These resources are in practise all in Google Cloud Platform (GCP). All of Firebase is operated on the Google cloud platform.

```
✔  Success! Logged in as your@email.com
```

>The habit of giving command line tools this large access rights is common place - GCP, Amazon and Azure do the same.
>
>That does not mean that it would not be problematic. In companies, one should keep such access rights to as few people as possible (on a need-to basis). In practise, CI/CD can help here - covered at the last session of the course. With it, the developer does not need to have access rights to a production project but the cloud itself is placed in charge of testing and deployment.
>
>This is a safer way, because production access rights can be kept to a limited group of people, without restricting the speed of developers to introduce changes to the system. The changes happen via version control, which leaves a trace and one can always see who changed what, when and why.
>
>In such cases, people having the production access keys can keep them on a separate local user account, instead of the one they use on a daily basis. This further reduces the security exposure. But this is something to be discussed towards the end of the course...


#### Let's test!

Let's check that the `npx firebase-tools` command really works.

```
$ npx firebase-tools projects:list
✔ Preparing the list of your Firebase projects
┌────────────────────────────┬────────────────────────────┬────────────────┬──────────────────────┐
│ Project Display Name       │ Project ID                 │ Project Number │ Resource Location ID │
├────────────────────────────┼────────────────────────────┼────────────────┼──────────────────────┤
│ test-090421                │ test-090421                │ 31454....372   │ [Not specified]      │
└────────────────────────────┴────────────────────────────┴────────────────┴──────────────────────┘

1 project(s) total.
```

The configuration for a project is shown by:

```
$ npx firebase-tools --project test-090421 apps:sdkconfig
✔ Downloading configuration data of your Firebase WEB app
...

firebase.initializeApp({
  "projectId": "test-090421",
  "appId": "...",
  "storageBucket": "test-090421.appspot.com",
  "apiKey": "AIza...MIo",
  "authDomain": "test-090421.firebaseapp.com",
  "messagingSenderId": "337...369",
  "measurementId": "G-YC...4G4"
});
```

These are the same access values that you saw online when creating the project.


## Background material

If you wish to learn Firebase better already prior to the course, here are some good links:

- [firebase.google.com](https://firebase.google.com)
- [Firebase Youtube-kanava](https://www.youtube.com/user/Firebase)

Especially Todd Kerpelman's ~2018-19 Youtube videos are splendid and fun. Take popcorn and enjoy! 🍿

### HTML, JavaScript etc.

We expect you to have basic web skills. To refresh them, visit:

- MDN: [JavaScript](https://developer.mozilla.org/fi/docs/Web/JavaScript) (suomeksi)
- MDN: [CSS](https://developer.mozilla.org/en-US/docs/Glossary/CSS) (engl.)
- MDN: [HTML](https://developer.mozilla.org/en-US/docs/Glossary/HTML) (engl.)

---

<!--
<p align=right>Next: <a href="EN-0.2-cypress">0.2 Cypress</a></p>
-->

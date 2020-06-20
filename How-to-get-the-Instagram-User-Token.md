1) Open the Facebook for Developers App Dashboard and create a New App.

![1](https://i.imgur.com/ZcBV17q.png)

2) Add a Display Name –which will be used later to identify this App in your Instagram's "Apps and Websites" section– and your contact email.

![2](https://i.imgur.com/TunYiT1.png)

3) Add the "Instagram" _product_.

![3](https://i.imgur.com/YezxpU4.png)

4) In the "Basic Display" panel (sidebar), scroll to "Create New App" button and click it.

![4](https://i.imgur.com/iYqpsa7.png)

5) This will give you an "Instagram App ID" and an "Instagram App Secret", which we'll no need for our scrapping but confirms the App was created with no errors.

![5](https://i.imgur.com/K1J6fAm.png)

6) In the "Valid OAuth Redirect URIs", "Deautherize Callback URL" and "Data Deletion Request URL" fields we can use `https://httpstat.us/200`, which will always return HTTP 200 (OK).

![6](https://i.imgur.com/VtVfBUr.png)

7) Scroll to "User Token Generator" and click the "Add or Remove Instagram Testers" button.

![7](https://i.imgur.com/3t3uEvx.png)

8) In the new page, scroll to "Instagram Testers" and click "Add Instagram Testers".

![8](https://i.imgur.com/L5Ta13y.png)

9) Search for the Instagram user you want to get posts from and click "Submit".

![9](https://i.imgur.com/qWEgLYb.png)

10) Then, go to **Instagram's Web App** -> Settings -> [Apps and Websites](https://www.instagram.com/accounts/manage_access/) -> Tester invites (for some reason, this is _not_ available from the native app). Search for the Display Name of your app and click "Accept".

![10](https://i.imgur.com/fDP1vfz.png)

11) That user will be added to the "Instagram Testers" section.

![11](https://i.imgur.com/D7RF2kZ.png)

12) Now, go back to the "Basic Display", scroll to "Instagram Testers" and click "Generate token" for the user you just added.

![12](https://i.imgur.com/typTWzt.png)

13) A new window will ask you to login into that Instagram account and authorize your App to get the Basic data. Click "Authorize".

![13](https://i.imgur.com/lY5BYub.png)

14) Back in the Dashboard, you'll get the SECRET token for that account. Just mark the "I understand" checkbox and copy the token.

![14](https://i.imgur.com/M7pEKFG.png)

Now just **paste that token in the config file** as explained in the main README file under the "Configuration" section.

Remember that token is **PRIVATE AND SECRET**, and should not be upload to any other server than yours. Not Github, not Gitlab, no any other VCS (_Version Control System_) or whatever.

---

You can see the used endpoints for this API and the remaining quota under "Basic Display Rate Limiting".

![Quota](https://i.imgur.com/mUY8Fq6.png)

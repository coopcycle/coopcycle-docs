---
layout: default
title: "Setting up a restaurant"
parent: Restaurants
nav_order: 1
---

# Setting up a restaurant

- [Create a Restaurant on CoopCycle](#creating-a-restaurant-on-coopcycle)
- [Create a Restaurant Stripe Account](#creating-a-restaurant-stripe-account)

---

<span class="badge badge-primary">TIP:</span><span> Click on any image to open it to full scale.</span><br>

<span class="badge badge-info">INFO:</span><span> Only after the restaurant has been set up properly will you be able to switch the **Disabled/Enabled** toggle.</span><br>

[![](/assets/images/enablerestotoggle.png)](/assets/images/enablerestotoggle.png){:target="\_blank"}

---

## Creating a Restaurant on CoopCycle

1. Select <i class="fas fa-utensils"></i> **Restaurants** from the header.
   <br>

2. Click on the <span class="badge badge-success">+ Create a new restaurant</span> button.<br>

   [![](/assets/images/createrestaurant.png)](/assets/images/createrestaurant.png){:target="\_blank"}<br>

<span class="badge badge-warning">ATTENTION:</span><span> After clicking on <span class="badge badge-success">+ Create a new restaurant</span> please go to <a href="/en/food-tech/restaurants/general-settings/">Restaurant general settings</a> and configure the Restaurant before continuing on this page.</span>

## Creating a Restaurant Stripe account

<div class="alert mt-3 alert-primary" role="alert">
If your are here, it means you have already set up your <strong>Coop's Stripe account</strong>.<br>If that's not the case, please proceed by doing the aforementioned <a href="/en/payment_processors/stripe/#setting-up-the-cooperatives-stripe-account"><strong>here</strong></a>.
</div>

1. [Log in](https://dashboard.stripe.com/login) on the Coop Stripe account.<br>

2. Create the Restaurant Stripe account from within the Coop's Stripe account by clicking on the drop-down menu on the top-left corner where you see your Coop's name and click on **Create**, then **Create Account**.<br>

   [![Sripe New Account Add](/assets/images/Create_New_Stripe.png)](/assets/images/Create_New_Stripe.png){:target="\_blank"}<br>

3. Make sure you choose the right hand option **Create a separate account** in the popup modal.<br>

   [![Sripe Separate Account Add](/assets/images/Create_Separate_Stripe_Account.png)](/assets/images/Create_Separate_Stripe_Account.png){:target="\_blank"}<br>

4. In the pop-up write the name of the Restaurant that you want to link to on the platform and click **Create account**.<br>

   [![Stripe Resto Account Name](/assets/images/stripeRestoAccountName.png)](/assets/images/stripeRestoAccountName.png){:target="\_blank"}<br>

5. Follow the steps in the Setup Guide in the bottom-right corner. There may be additional steps depending on what options you selected previously during the account creation process. You will need information about the business including the legal name, registered address, business structure, owner's details.<br>

<span class="badge badge-info">TIP:</span><span> It may be easier to give the restaurant owner or manager access to fill in these details. The method to do this is described in the next step.</span><br>

   [![Stripe Setup Account](/assets/images/Stripe_Setup_Guide.png)](/assets/images/Stripe_Setup_Guide.png){:target="\_blank"}<br>

6. Add the restaurant owner/manager to the Stripe Account. You can send an invite to their email from the **Team and security** page in Settings (gear icon in top right). Click on **Add member** and fill in the restaurant's email address. You will need to give them Administrator privileges to be able to edit sensitive information about their business.<br>

   [![Stripe Invite Resto Manager](/assets/images/Stripe_Settings_Page_Team.png)](/assets/images/Stripe_Settings_Page_Team.png){:target="\_blank"}<br>

   [![Stripe Invite Resto Manager](/assets/images/Stripe_Add_Member.png)](/assets/images/Stripe_Add_Member.png){:target="\_blank"}<br>

   [![Stripe Invite Resto Manager](/assets/images/Stripe_New_Member_Details.png)](/assets/images/Stripe_New_Member_Details.png){:target="\_blank"}<br>

7. Activate Stripe Connect. In the panel on the left, expand the **More** section, and click on Connect, then Get Started. In the pop up modal, choose the left option "Your merchants collect payments directly", and then continue to setup Connect using the guide in the bottom-right corner.<br>

   [![Stripe Connect Activation](/assets/images/Setup_Stripe_Connect.png)](/assets/images/Setup_Stripe_Connect.png){:target="\_blank"}<br>

   [![Stripe Connect Activation](/assets/images/Connect_payments_setup.png)](/assets/images/Connect_payments_setup.png){:target="\_blank"}<br>

8. Enable OAuth to allow the CoopCycle integration to connect to Stripe. You must do this for both the sandbox and the live account separately in your Coop account. Go to the Settings page (top right gear icon) and click on Connect in the **Product Settings** section. Then on the next page click on **Onboarding Options**. In the OAuth tab, toggle on "OAuth for Stripe Dashboard accounts" and add the callback URI (https://{coop}.coopcycle.org/stripe/connect/standard).

   [![Stripe Connect OAuth Activation](/assets/images/Stripe_Connect_Settings.png)](/assets/images/Stripe_Connect_Settings.png){:target="\_blank"}<br>

   [![Stripe Connect OAuth Activation](/assets/images/Stripe_Connect_Onboarding.png)](/assets/images/Stripe_Connect_Onboarding.png){:target="\_blank"}<br>

   [![Stripe Connect OAuth Activation](/assets/images/Connect_OAuth_enable.png)](/assets/images/Connect_OAuth_enable.png){:target="\_blank"}<br>

Now you can proceed with connecting the Restaurant on CoopCycle to the Restaurant Stripe account you've just activated.

### Connecting TEST mode

In the Restaurant **Payment** section on CoopCycle click the **Connect with Stripe** button.<br>

[![Stripe](/assets/images/stripeTest.png)](/assets/images/stripeTest.png){:target="\_blank"}

This will open a Stripe website where at the very top it will specify **Development Mode**, this means you are connecting the Stripe account in **TEST** mode.
You sould see the logo, name and email of your Coop on that page.
Most importantly, you should see a **Switch account** drop-down menu where the first option will be your Coop and the other options are the Stripe sub-account/s. Select the Restaurant account.<br>

<span class="badge badge-warning">ALERT:</span><span> If you don't see the <strong>Switch account</strong> drop-down menu and instead you are prompted into filling in details of the Restaurant, this means you are not logged in the Coop's Stripe account. On the same page, click on the **Log in** link on the top-right of the page in order to log in your Coop Stripe account and the page will refresh and you will be able to select the Restaurant sub-account from the drop-down menu.

[![Stripe Choose Resto](/assets/images/stripeTestChooseResto.png)](/assets/images/stripeTestChooseResto.png){:target="\_blank"}

Once you click on the restaurant from the drop-down menu the website page will refresh and below the drop-down menu now you'll see a **Connect my Stripe account** blue button. Click on it and the restaurant platform account will be linked to the Test Stripe account and you will be redirect to the restaurant's account on the platform where you will see the following message in green at the top: **Stripe account connected successfully**.

[![Stripe Connect Test Account](/assets/images/connectMyStripeAccountButton.png)](/assets/images/connectMyStripeAccountButton.png){:target="\_blank"}

### Connecting LIVE mode

In the Payment section click the **Connect with Stripe** button. _Where the Test row is you should see a green checkmark_ ✔️ _instead of the blue button._

A very similar Stripe website will open. You will notice the **Development Mode** banner is no longer there. The drop-down menu will already show selected the restaurant and you have to simply click on the **Connect my Stripe account** blue button.

If the connection was succesful you will be redirect to the restaurant's account on the platform where you will see the following message in green at the top: **Stripe account connected successfully**.

<!--

You don't have to fill in the details of the Restaurant on this page, simply proceed by clicking **Skip this account form**. The Stripe website page will close and you will return to the Restaurant settings page on the platform. If connection was successful you will see the following message in green at the top: **Stripe account connected successfully**.

[![Stripe](/assets/images/stripeTestSkip.png)](/assets/images/stripeTestSkip.png){:target="\_blank"}

-->

<!--


  - Check that “Payments” and “Payouts” are green - in case of problems contact [dev@coopcycle.org](mailto:dev@coopcycle.org)

  ![Stripe](/assets/images/stripe_resto_account_fr_5.png)


After performing these steps:

- Create an account for the restaurateur in the “Users” section
- Assign the restaurant to this restaurateur so that he can access the back office


Prerequisite:

- Having correctly configured the Stripe account linked to the platform (link to the corresponding page)


Minimum information required beforehand:

- Name, first name of the restaurateur
- Legal name of the restaurant
- Restaurant phone number
- Restaurant address
- IBAN of the restaurant
- **Color front / back scan of the restaurant owner's identity card in JPEG or PNG format (Stripe request after the first orders for identity verification)**
- Contractual information (what delivery rate for the restaurant owner? For the customer? Who pays the payment fees?)

-->

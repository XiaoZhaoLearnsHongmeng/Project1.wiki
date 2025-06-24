### **一、Registration&Certification&Application Authority**

- **Registered account:** First go to [Huawei Developer Alliance](https://developer.huawei.com/consumer/cn/ "Huawei Developer Alliance") Register a developer account.

- **Real name authentication:** This is necessary! Whether it is an application developed by an individual or a company, it must complete real name authentication (submit information such as ID card or business license).

- **Application (invited):** Some permissions in the HarmonyOS application need to be applied for (this step is ignored if there is no permission). You need:

  - Login [AppGallery Connect (AGC)](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html "AppGallery Connect (AGC)") background.

  - Find your **Developer ID** (Look for "Account Center" or "My Account" in your avatar menu at the top right corner of AGC).

  - Email to `agconnect@huawei.com`.

  - Write clearly the contents of the email：

    - **Developer name:** Your certified name (personal real name or company name).
    - **Developer ID：** The string of numbers found above.
    - **Application reason/background:** Concise description, such as "Apply for the permission to launch the HarmonyOS application, which is used to release the convenient life application" convenient life assistant ", and provide XX (such as payment, reminder, community service, etc.) functions”。
    - **Support devices:** What Hongmeng devices do you plan to use your APP on? Mainly **mobile phone**？Still support **watch**、Flat panel? Be sure to write clearly.
  - **Important:** Before receiving the invitation from Huawei and passing the email, you can only test the APP on the real machine,**Unable to submit for launch review**.Wait patiently for the audit results.

### **二、Create your app (AGC)**

- After passing the real name authentication and receiving the listing invitation, log in to AGC.

- Find **“My App”** Click **“Add App”** .

- **Application platform：** choose **HarmonyOS**.

- **Application name:** Write the name of your APP, such as "Convenient Life Assistant".

- **最重要！包名 (Bundle Name)：**

  - The package name is like the ID number of your APP,**Must be unique in the whole network**, cannot repeat with others.

  - The format is generally `Com. Your company name Your app name`，such as `com.yourcompany.lifeassistant`。

  - **When you use DevEco Studio to develop APP `config.json` it's written in the file `bundleName` exactly the same!** not at all!

  - 

  ```
  {
    "app": {
      "bundleName": "com.yourcompany.lifeassistant", //It must be exactly the same as that filled in by AGC!
      "vendor": "yourcompany"
    }
  }
  ```

  - Fill in other information (select "Convenient Life" or similar life services by category), and the creation is successful.

### **三、Signing certificate and profile for your APP**

- This is the key step to ensure the security of APP and confirm that it is your release.

- **Commissioning stage (for development and testing)：**

  - When DevEco Studio is used for development, it can generally automatically generate a temporary "test ID card" (debugging certificate) and "test pass" (debugging profile) for you, so that you can easily install it on a real machine to test the function of "convenient life assistant". This certificate is limited in number (generally 2), and**Can't be used to publish and put on the shelf**。
- **Release stage (required for launch!):**

  - **Step 1: Generate the key file (. p12) and request file (. csr)**

    - In DevEco Studio, find the menu `Build > Generate Key and CSR...`。
    - Follow the prompts: Create a keystore file (`.p12`)，set password; Then it will ask you to fill in the information and generate a certificate signature request file (`.csr`)。
    - Save the generated `.p12` and `.csr` remember the file and password! **`.p12` the file is your most important key. Please keep it and don't leak it!**
  - **Step 2: Apply for issuing certificate (.cer)**

    - Log in to AGC.
    - Access your Easy Life Assistant app.
    - Find **Users and Access > Certificate Management** .
    - Click **“Add Certificate”** .
    - Choice **“Release”** Certificate type.
    - Upload the `.csr`  file you just generated.
    - After submission, AGC will generate a **publishing certificate (.cer) ** file for you to download. Keep it well.
    - **Note: ** A developer account can only have **1** valid publishing certificate, which represents your identity as a developer.
  - **Step 3: Apply to publish Profile (.p7b)**

    - Or on the AGC page of your "Easy Life Assistant" app.
    - Find **“HarmonyOS Application” > “Project Settings” > “HarmonyAppProvision Profile Management”** .
    - Click  **“Add”** or **“Create Profile”** .
    - **Type selection “Release”** 。
    - **Bind the publishing certificate you just applied for (.cer)** 。
    - **Bundle Name must be filled in `com.yourcompany.lifeassistant` (It is completely consistent with your application settings and code)** 。
    - Select the **device type** (mobile phone, watch, etc) supported by your APP.
    - After submission, generate and download **Publish Profile File (.p7b)** .Keep it well. This profile file will be packaged into your APP.

##运动健康##HarmonyOS应用上架## 
##Sports Health ## HarmonyOS App Launched##
​

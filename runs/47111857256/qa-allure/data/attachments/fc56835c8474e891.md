# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: loginpagefixture.spec.ts >> invalid login test with amlrani@gmail.com - amul@123 
- Location: tests/loginpagefixture.spec.ts:49:5

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.fill: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('textbox', { name: 'E-Mail Address' })

```

# Test source

```ts
  1  | import { Locator, Page } from "@playwright/test";
  2  | import { BasePage } from "./BasePage";
  3  | 
  4  | 
  5  | export class LoginPage extends BasePage{
  6  | 
  7  | 
  8  |     //private locators
  9  |     private readonly emailID:Locator;
  10 |     private readonly password:Locator;
  11 |     private readonly loginBtn:Locator;
  12 |     private readonly forgotPasswordLink:Locator;
  13 |     private readonly logo:Locator;
  14 |     private readonly loginErrorMsg:Locator;
  15 | 
  16 |     constructor(page: Page){
  17 |         super(page);
  18 |         this.emailID=page.getByRole('textbox', {name: 'E-Mail Address'});
  19 |         this.password=page.getByRole('textbox', {name: 'Password', exact : true});
  20 |         this.loginBtn=page.getByRole('button', {name: 'Login', exact : true});
  21 |         this.forgotPasswordLink=page.getByRole('link', { name: 'Forgotten Password' }).first()
  22 |         // this.logo=page.getByAltText('naveenopencart');
  23 |         this.loginErrorMsg=page.locator('.alert.alert-danger.alert-dismissible');
  24 |     };
  25 | 
  26 |     // public page action or methods - by default,if not writing any access modifier, its consider as a public 
  27 | 
  28 |     async gotoLoginPage() : Promise<void>{
  29 |         await this.page.goto('opencart/index.php?route=account/login');
  30 |     };
  31 | 
  32 |     async getPageTitle() : Promise <string>{
  33 |         return await this.page.title()
  34 |     };
  35 | 
  36 |     async isForgotPasswordExist(): Promise<Boolean>{
  37 |         return await this.forgotPasswordLink.isVisible();
  38 |     }
  39 |     async doLogin(userName: string, password: string) : Promise<void>{
  40 |         
  41 |         console.log(`user credentials ${userName} : ${password}`);
> 42 |         await this.emailID.fill(userName);
     |                            ^ Error: locator.fill: Test timeout of 30000ms exceeded.
  43 |         await this.password.fill(password);
  44 |         await this.loginBtn.click();
  45 | 
  46 |         };
  47 | 
  48 |         async isInvalidLoginMessageDisplayedOrNot(): Promise<boolean>{
  49 |            return await this.loginErrorMsg.isVisible();
  50 |         }
  51 | 
  52 | };
  53 | 
```
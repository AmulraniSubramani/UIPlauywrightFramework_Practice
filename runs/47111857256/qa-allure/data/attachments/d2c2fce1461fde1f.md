# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: homepagefixture.spec.ts >> footers exist on the product page test
- Location: tests/homepagefixture.spec.ts:46:1

# Error details

```
Error: expect(received).toBe(expected) // Object.is equality

Expected: 16
Received: 0
```

# Test source

```ts
  1  | import { test, expect } from "../src/fixtures/pagefixtures"
  2  | 
  3  | 
  4  | //pre-request for all test
  5  | test.beforeEach(async ({ lpage }) => {
  6  | 
  7  |     await lpage.gotoLoginPage(); // hit the url
  8  |     await lpage.doLogin('anulekhasri27@gmail.com', 'Amulrani@123');  // login in the application 
  9  | 
  10 | });
  11 | 
  12 | test('home page title test', async ({ homePage }) => {
  13 | 
  14 |     // const homePagetitle = await homePage.getHomePageTitle();
  15 |     const homePagetitle = await homePage.getPageTitle(); // which is coming from basepage
  16 |     expect(homePagetitle).toBe('My Account');
  17 | });
  18 | 
  19 | test('logout link is exist test', async ({ homePage }) => {
  20 |     expect(await homePage.isLogoutExist()).toBeTruthy();
  21 | 
  22 | });
  23 | 
  24 | test('home page headers test', async ({ homePage }) => {
  25 | 
  26 |     let allHeader: string[] = await homePage.getHomePageHeader();
  27 |     console.log('home page headers are :', allHeader);
  28 |     expect.soft(allHeader).toHaveLength(4);
  29 |     expect.soft(allHeader).toEqual([
  30 | 
  31 |         'My Account',
  32 |         'My Orders',
  33 |         'My Affiliate Account',
  34 |         'Newsletter',
  35 |     ]);
  36 | 
  37 | 
  38 | });
  39 |     
  40 |   test('company logo exists on the productpage_BasePage test', async( { basePage})=>{
  41 | 
  42 |     expect(await basePage.isLogoVisible()).toBeTruthy();
  43 | })
  44 | 
  45 | 
  46 | test('footers exist on the product page test', async( { basePage})=>{
  47 | 
> 48 |     expect(await basePage.getFootercount()).toBe(16);
     |                                             ^ Error: expect(received).toBe(expected) // Object.is equality
  49 | });
  50 | 
  51 | 
  52 | 
  53 | 
  54 | 
```
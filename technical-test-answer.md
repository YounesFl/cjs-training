# Technical Test - QA Automation Engineer

**Candidate:** Younes Zaroual
**Date:** 2026-02-10

---

# Part 1: Flow Analysis & UI Review - Betclic Mobile App

## 1. Flow Map - Onboarding / Account Registration

### 1.1 Happy Path (Main Flow)

**Explored steps:**

1. **App launch + GDPR Consent** ([flow_01_cookies_gdpr.png](screenshots/flow_01_cookies_gdpr.png))
   - Cookie consent popup on launch
   - Title: "Les cookies c'est toi qui choisis !" (Cookies are your choice!)
   - 3 listed benefits: performant app, optimized/secure experience, personalized content
   - 3 options: "Paramétrer" (Configure), "Tout accepter" (Accept all - main CTA), "Continuer sans accepter" (Continue without accepting)
   - Good practice: GDPR compliance, clear choices

2. **Main screen with promotional banner** ([flow_02_ecran_promo.png](screenshots/flow_02_ecran_promo.png))
   - Promotional banner: "up to 100 EUR refunded in Freebets"
   - Visible options: "Connexion" (Login - top left), "Quitter" (Quit - top right)
   - 18+ logo present at bottom left (responsible gaming)

3. **Step 1: Gender selection** ([flow_02_ecran_promo.png](screenshots/flow_02_ecran_promo.png))
   - Question: "Ready? To start, should we call you..?"
   - 2 buttons: "Madame" and "Monsieur"
   - Progress bar at top (~10%)

4. **Step 2: First name input** ([flow_03_prenom.png](screenshots/flow_03_prenom.png))
   - Question: "What's your name?"
   - Subtitle: "Enter your information as shown on your ID"
   - Field: "1st First Name"
   - Option: "Add a first name" (for compound names)
   - Real-time validation: "Next step" button enabled as soon as input is provided
   - Important KYC compliance message

5. **Step 3: Last name input** ([flow_04_nom.png](screenshots/flow_04_nom.png))
   - Personalized question: "Thanks [First Name], what's your last name?"
   - Field: "Birth name"
   - Personalization: uses the previously entered first name
   - Progress bar: ~40%

6. **Step 4: Date of birth** ([flow_05_date_naissance.png](screenshots/flow_05_date_naissance.png))
   - Question: "Great, what's your date of birth?"
   - Displayed format: "DD/MM/YYYY"
   - Auto-formatting with "/" during input
   - **CRITICAL STEP**: 18+ age verification (gambling compliance): properly enforced!
   - Progress bar: ~60%

7. **Step 5: Place of birth** ([flow_06_lieu_naissance.png](screenshots/flow_06_lieu_naissance.png))
   - Question: "Where were you born?"
   - "Country" field: pre-filled with "France" (good default)
   - "City" field: free text input with autocomplete
   - Smart autocomplete: suggests cities with postal codes (e.g., "Paris 75000")
   - Country of birth affects gambling legality

8. **Step 6: ID document** ([flow_07_piece_identite.png](screenshots/flow_07_piece_identite.png))
   - Question: "Can you provide an ID document?"
   - Subtitle: "This will be required to withdraw your winnings later."
   - 4 options: ID card, Passport, Driver's license, Residence permit
   - "Driver's license" marked "Already submitted" (green badge)
   - Skippable step ("Next step" button available without selection)
   - Progress bar: ~35%

9. **Step 7: Username choice** ([flow_08_pseudo.png](screenshots/flow_08_pseudo.png))
   - Question: "Choose your username, it will stay with you forever!"
   - Free text field for username
   - "Next step" button enabled as soon as input is provided
   - Progress bar: ~40%

10. **Step 8: Password** ([flow_09_mot_de_passe.png](screenshots/flow_09_mot_de_passe.png))
    - Question: "And your password"
    - Masked password field with eye icon to show/hide
    - 4 validation rules displayed in real-time (green when validated):
      - Use at least one lowercase letter
      - Use at least one uppercase letter
      - Use at least one digit
      - Use between 8 and 20 characters
    - Good visual feedback on password strength
    - Progress bar: ~50%

11. **Step 9: Email address** ([flow_10_email.png](screenshots/flow_10_email.png))
    - Question: "An email address?"
    - Email field with regex format validation
    - No verification of email existence (see Issue #4)
    - Progress bar: ~60%

12. **Step 10: Mobile number** ([flow_11_telephone.png](screenshots/flow_11_telephone.png))
    - Question: "And a mobile number?"
    - Subtitle: "To secure your account"
    - Phone field with automatic formatting (spaces)
    - No verification of phone number existence (see Issue #5)
    - Progress bar: ~70%

13. **Step 11: Postal address** ([flow_12_adresse.png](screenshots/flow_12_adresse.png))
    - Question: "What's your address?"
    - 3 fields: Address, Additional info (optional), City
    - No asterisks to distinguish required/optional fields (see Issue #3)
    - Progress bar: ~80%

14. **Step 12: Postal address confirmation** ([flow_13_confirmation_adresse.png](screenshots/flow_13_confirmation_adresse.png))
    - Title: "Confirm your postal address"
    - Subtitle: "To validate your account, we need to confirm your address."
    - 2 options:
      - "Send a proof of address" -> quick validation
      - "Receive a code by mail" (marked "Already requested") -> within 4 business days
    - Progress bar: ~85%

15. **Step 13: Finalization** ([flow_14_finalisation.png](screenshots/flow_14_finalisation.png), [flow_15_erreur_finalisation.png](screenshots/flow_15_erreur_finalisation.png))
    - Title: "Last step before joining the Betclic community"
    - Required checkbox: "I certify that I am over 18. I have read and accept the Terms & Conditions and the Privacy Policy and Cookies."
    - Optional checkbox: "I agree to receive special offers and information from Betclic"
    - Legal text about data processing (GDPR, fraud prevention, responsible gaming)
    - Link to "Privacy Policy and Cookies"
    - Section "I have a referral or a promo code" with 2 options: "I have a referral", "I have a promo code"
    - 18+ logo at bottom left
    - "Finalize my registration" button
    - **ERROR**: popup "Error - An error has occurred" with "OK" button (see Issue #6)
    - Progress bar: ~95-100%

**Visual flow diagram:**
```
[Launch + GDPR Cookies]
    |
[Promo screen + 18+ Logo]
    |
[Gender: Madame/Monsieur]
    |
[First name(s)] --> compliance: "ID document"
    |
[Birth name]
    |
[Date of birth] --> 18+ verification (blocks if < 18)
    |
[Place of birth: Country + City]
    |
[ID document] --> skippable (ID card, Passport, Driver's license, Residence permit)
    |
[Username]
    |
[Password] --> real-time validation (lowercase, uppercase, digit, 8-20 chars)
    |
[Email] --> regex OK, no existence verification
    |
[Mobile number] --> regex OK, no existence verification
    |
[Postal address] --> Address + Additional info + City
    |
[Address confirmation] --> proof of address or mail code
    |
[Finalization] --> T&C + 18+ + referral/promo code
    |
[Finalize my registration] --> Generic error
```

**General observations:**
- Progressive flow with clear progress bar (13 steps)
- Personalization (uses the first name in subsequent questions)
- Real-time validation (buttons enabled/disabled)
- Compliance messages present (ID document, 18+, T&C, GDPR)
- Friendly tone of voice
- Password validation well implemented with visual feedback
- No email/phone existence verification
- No required field indicators
- Blocking generic error at finalization

---

### 1.2 Alternative Branches

#### Alternative 1: Underage user (< 18 years old)
- **Tested and validated**
- **Description:** When a user enters a date of birth indicating they are under 18, the flow blocks registration and does not allow them to continue. The verification is based on age calculation from the entered date.
- **Impact on flow:** Complete interruption of the registration process. The user is prevented from proceeding, in compliance with online gambling regulations.
- **Result:** Compliant - The blocking works correctly.

#### Alternative 2: Email/phone format validation errors
- **Tested**
- **Description:** When the user enters an email or phone number in an invalid format (e.g., email without @, too short number), the regex validation blocks submission. However, validation is limited to format and does not check the actual existence of the email or phone number.
- **Impact on flow:** The user is blocked until the format is correct. However, a valid-format but non-existent email/phone is accepted without error, which can cause downstream issues (no confirmation email received, no 2FA SMS).

#### Alternative 3: Generic error at finalization
- **Tested**
- **Description:** When the user reaches the final step and submits the form, a generic error may appear without indicating the cause. It is impossible to distinguish whether it is a missing field, a duplicate (email already used), a server error, or other.
- **Impact on flow:** Complete blockage of finalization. The user has no indication to fix the problem, leading to near-certain abandonment of the registration process.

---

### 1.3 Edge Cases

#### Edge Case 1: Entering an email already existing in the database
- **Description:** A user attempts to register with an email address already associated with an existing account. No uniqueness check is performed during input; the error only appears at finalization as a generic message.
- **Expected behavior:** The application should inform the user as soon as the email is entered (or on focus change) that the address is already in use, with a suggestion to log in or reset their password.
- **Risk:** User frustration after filling out the entire form only to learn at the end that the email is already taken, without a clear message.

#### Edge Case 2: Date of birth exactly at the 18-year limit (birthday today)
- **Description:** A user enters a date of birth that makes them exactly 18 years old today (same-day birthday). This edge case tests whether the age calculation is inclusive (>= 18) or exclusive (> 18).
- **Expected behavior:** A user who turned 18 on the same day should be able to register (age >= 18).
- **Risk:** A faulty calculation (strict comparison without including the exact day) could block a user who legally has the right to register.

---

## 2. UI/UX Observations (7 issues)

### Issue #1: Keyboard does not open on first tap on an input field

**Screenshot:**
![Issue 1](screenshots/issue_1_back_button.png)

**Description:**
- **What:** When the user taps on an input field (e.g., first name, last name, etc.), the keyboard does not open on the first tap. A second tap is required for the keyboard to appear.
- **Where:** All input screens (first name, last name, date of birth, city)
- **Impact:**
  - User confusion: the field appears selected but the keyboard does not show up
  - Time wasted (double tap required for each field)
  - Can give the impression that the app is unresponsive / slow
- **Compliance:** N/A (UX only)
- **Note:** This behavior could be related to the Android emulator and may not reproduce on a physical device. To be verified on a real device.

**Severity:** Low

**Suggested fix:**
- Verify the behavior on a physical device to confirm whether this is a real bug or an emulator artifact
- If confirmed: force focus and keyboard opening via `requestFocus()` + `showSoftInput()` on first tap

---

### Issue #2: Excessive contrast in dark mode between background and input fields

**Screenshot:**
![Issue 2](screenshots/mode_dark.png)

**Description:**
- **What:** In dark mode, the application background is pure black (#000000) while input fields are in a lighter color. This harsh contrast between the black background and text fields creates a glaring effect that causes eye strain, especially during prolonged use (13 form steps).
- **Where:** All input screens throughout the registration flow
- **Impact:**
  - Visual fatigue for the user while filling out the form
  - Glaring effect due to the harsh transition between pure black and lighter fields
  - Reduced comfort during nighttime use (dark mode is supposed to improve comfort)
- **Compliance:** Non-compliant with WCAG accessibility guidelines on visual comfort

**Severity:** Low

**Suggested fix:**
- Replace pure black background (#000000) with dark blue / dark gray (e.g., #1A1A2E or #121212) to soften the contrast
- Follow Material Design guidelines that recommend #121212 rather than #000000 for dark mode surfaces
- Adjust input fields with a slightly darker tint to reduce the brightness gap with the background

---

### Issue #3: Missing required field indicators (no asterisks *)

**Screenshot:**
![Issue 3](screenshots/issue_3_champs_obligatoires.png)

**Description:**
- **What:** No form field in the registration flow displays an asterisk (*) or any visual indicator to help the user distinguish required fields from optional ones. The user does not know which information is essential to complete registration.
- **Where:** Entire registration flow (all form steps)
- **Impact:**
  - User confusion: impossible to know what is required vs optional
  - Time wasted filling potentially optional fields
  - Risk of abandonment if the user doesn't understand why the form won't submit
  - Non-compliant with standard UX conventions
- **Compliance:** Non-compliant with WCAG accessibility best practices - forms must clearly indicate required fields

**Severity:** Medium

**Suggested fix:**
- Add a red asterisk (*) next to each required field label
- Add a legend at the top of the form: "* Required fields"
- Or use the inverse approach: indicate "(optional)" next to optional fields if the majority of fields are required

---

### Issue #4: No email address existence verification

**Screenshot:**
![Issue 4](screenshots/issue_4_email_inexistant.png)

**Description:**
- **What:** The email field properly applies regex validation on format (e.g., checks for @, domain, etc.), but does not verify whether the entered email address actually exists. It is possible to enter a completely fictitious address (e.g., `aaabbbccc@nonexistentdomain.xyz`) and proceed to the next step without any warning.
- **Where:** Email input step in the registration flow
- **Impact:**
  - Account creation with invalid/non-existent emails
  - Unable to send important communications (confirmation, password recovery, security alerts)
  - Abuse risk: mass creation of fictitious accounts
  - User will never be notified of account issues
- **Compliance:** Regulatory risk - in gambling, identity verification (KYC) requires a valid email for mandatory communications (betting limits, self-exclusion, etc.)

**Severity:** Medium

**Suggested fix:**
- Send a verification email with a confirmation link/code before finalizing registration
- Or implement server-side verification via an email validation service (e.g., MX domain verification)
- At minimum, inform the user that a confirmation email will be sent to validate their address

---

### Issue #5: No phone number existence verification

**Screenshot:**
![Issue 5](screenshots/issue_5_telephone_inexistant.png)

**Description:**
- **What:** Like the email address, the phone number field applies regex validation on format (number of digits, country code, etc.) but does not verify whether the number actually exists. A valid-format but completely fictitious number (e.g., `06 00 00 00 00`) is accepted without error.
- **Where:** Phone number input step in the registration flow
- **Impact:**
  - Account creation with invalid phone numbers
  - Unable to send verification SMS or security alerts (2FA)
  - Customer support cannot contact the user by phone
  - Bypasses a potential identity verification layer
- **Compliance:** In the regulated gambling sector, the phone number may be required for identity verification (KYC) and responsible gaming alerts (limit notifications, self-exclusion)

**Severity:** Medium

**Suggested fix:**
- Implement SMS verification (OTP code) to validate the number
- Or use a server-side phone number validation service (HLR lookup)
- At minimum, inform the user that a confirmation SMS will be sent

---

### Issue #6: Generic and uninformative error message at registration finalization

**Screenshot:**
![Issue 6](screenshots/issue_6_erreur_generique.png)

**Description:**
- **What:** At the last step of the registration flow, when the user attempts to finalize account creation, a generic error message appears with no indication of the cause. It is impossible to know whether the error comes from a poorly filled field, a server issue, an already-used email, or any other reason. The user is blocked with no recourse.
- **Where:** Last step of the registration flow - finalization screen
- **Impact:**
  - Complete user blockage: unable to finish registration
  - No clue to fix the problem (which field? which data?)
  - Major frustration: the user spent time filling out the entire form only to fail without explanation
  - High abandonment rate: the user will likely leave the app
  - Direct conversion loss for the business
- **Compliance:** The lack of clear error messages can constitute a barrier to registration, impacting transparency obligations towards the user

**Severity:** High

**Suggested fix:**
- Display specific, contextual error messages (e.g., "This email address is already associated with an account", "The password does not meet the criteria", etc.)
- Highlight the field(s) in error with a help message below each one
- Offer clear corrective actions (e.g., "Edit your email", "Try again", "Contact support")
- Log the error server-side for monitoring and debugging

---

### Issue #7: Poor network error handling and registration progress loss

**Screenshots:**
![Issue 7a - No network at launch](screenshots/gestion_reseauoff.png)
![Issue 7b - Network loss during flow](screenshots/gestion_reseauoff_pendant_le_parcours.png)

**Description:**
- **What:** Three network-related issues were identified:
  1. **Launch without network**: when the app is opened without internet connection, an error is displayed but without a clear message helping the user understand that the problem is their connection.
  2. **Network loss during flow**: if the user loses internet connection during registration, an incomprehensible error is displayed, blocking the user without explanation or suggested action.
  3. **Registration progress loss**: if the user closes the app while having no network, the entire registration progress is lost. No local save is performed, forcing the user to start over from the beginning.
- **Where:** Entire registration flow
- **Impact:**
  - Total loss of entered data (13 steps to redo)
  - Major frustration: the user invested time for nothing
  - Incomprehensible errors that do not guide the user
  - High abandonment risk, especially on mobile where network drops are frequent (subway, dead zones, WiFi/4G switching)

**Severity:** High

**Suggested fix:**
- Display a clear message on network loss: "Internet connection lost. Your data has been saved, reconnect to continue."
- Implement local progress saving (localStorage / cache) to allow resuming after reconnection
- Add an automatic retry mechanism or a "Retry" button on network error
- Detect network state at launch and display an explicit message before starting registration

---

## 3. Monitoring Checklist

### Regulatory compliance (Gambling)
- [X] Clear and effective age verification (18+) - Works correctly, blocks if < 18
- [X] Responsible gaming messages visible - 18+ logo present
- [ ] Deposit limits offered at registration - Not tested (stopped before deposit)
- [X] Legal information accessible (T&C, Privacy Policy) - Tested via footer

### Form validation
- [X] Clear and useful error messages - Generic error at finalization (Issue #6)
- [X] Real-time vs submission validation - Regex OK in real-time, but no existence verification (Issues #4, #5)
- [X] Password management (strength, show/hide) - OK
- [X] Field formats (email, phone, date of birth) - Regex validated for format, no existence verification

### Accessibility
- [X] Color contrast (text on background) - Excessive contrast in dark mode (Issue #2)
- [ ] Button size (sufficient touch target) - Not evaluated
- [X] Clear field labels - No asterisks for required fields (Issue #3)
- [ ] Dark mode support (if available) - Not evaluated

### User experience
- [X] Flow clarity (user knows where they are) - Progress bar present
- [ ] Loading times - Not measured
- [X] Network error handling - Incomprehensible errors + progress loss without network (Issue #7)
- [X] Back navigation - Issue with keyboard not opening on first tap (Issue #1)

---

# Part 2: Test Automation - Fixes and Implementations

## 2.1 - Fix the `@noResult` test

**Root cause**: the CSS selector `#forms_inputText` (ID selector) should have been `.forms_inputText` (class selector).
The `<input>` element on the Betclic site has `forms_inputText` as a **CSS class**, not as an **ID**.

**Changes made:**

| File | Change |
|---|---|
| `fragments/offer-search-fragment.ts` | `searchInput`: `#forms_inputText` -> `.forms_inputText` |
| `fragments/offer-search-fragment.ts` | `waitForResponse` URL: `offer.cdn.begmedia.com/api/pub/v4/events` -> `begmedia.com` + `Search` (API has changed) |
| `features/front-end/offer-search.feature` | `expectedDescription` updated: the site's error text has changed |

**Verification command:** `npm run test @noResult`

---

## 2.2 - Implement the `@atLeastOneResult` test

The step `"the user should see at least one result"` was only doing `throw new Error("Not implemented yet")`.

**Changes made:**

| File | Change |
|---|---|
| `fragments/offer-search-fragment.ts` | Added `validateAtLeastOneResult()` method: checks for the presence of the `.searchResults` element |
| `step_definitions/offer-search-steps.ts` | Replaced `throw new Error` with a call to `offerSearchFragment.validateAtLeastOneResult()` |
| `features/front-end/offer-search.feature` | Search term changed: `football` -> `PSG` (the term "football" no longer returns results on the current site) |

**Verification command:** `npm run test @atLeastOneResult`

---

## 2.3 - Footer: Add "Respect de la vie privée" (Privacy Policy)

### Bug identified in the existing implementation

The `footer-fragment.ts` code uses `eval()` to dynamically access page object properties:

```javascript
eval(`${item}Page.${item}Button`)
// For item="responsibleGaming" -> looks for responsibleGamingPage.responsibleGamingButton
```

But the page objects had a property named `link` instead of `${item}Button`. The eval therefore returned `undefined`, which caused `I.scrollTo()` to fail.

### Changes made

| File | Change |
|---|---|
| `pages/responsible-gaming-page.ts` | `link` -> `responsibleGamingButton` + `pageContent` selector updated |
| `pages/terms-and-conditions-page.ts` | `link` -> `termsAndConditionsButton` + `pageContent` selector updated |
| `pages/privacy-policy-page.ts` | **New file**: page object for the Privacy Policy page |
| `codecept.conf.js` | Registered `privacyPolicyPage` in includes |
| `fragments/footer-fragment.ts` | Import of `privacyPolicyPage` via `inject()` |
| `steps.d.ts` | Added TypeScript type `privacyPolicyPage` |
| `features/front-end/footer.feature` | Added `privacyPolicy` row + descriptions updated |

**Verification command:** `npm run test @linksAndPages`

---

## 2.4 - Footer: Fix selectors and expected text (Betclic site update)

### Issue identified

The Betclic site modified the HTML structure of the "Jeu responsable" (Responsible Gaming) page:
- The title tag changed from `<h1 class="contentPage_title">` to `<h4 class="contentPage_title">`
- The text changed from `"JEU RESPONSABLE"` to `"Le guide Betclic du Jeu responsable"`

### Changes made

| File | Change |
|---|---|
| `pages/responsible-gaming-page.ts` | `pageContent`: `//h1[...]` -> `//*[contains(@class,"contentPage_title")]` |
| `pages/privacy-policy-page.ts` | `pageContent`: `//h2[...]` -> `//*[contains(@class,"contentPage_title")]` |
| `features/front-end/footer.feature` | `expectedDescription` responsibleGaming: `"JEU RESPONSABLE"` -> `"Le guide Betclic du Jeu responsable"` |

### Selector robustness approach

Using `//*[contains(@class,"contentPage_title")]` instead of targeting a specific HTML tag (`h1`, `h2`, `h4`). The wildcard `*` allows the selector to remain functional even if Betclic changes the heading level, as only the **CSS class** is used as a selection criterion.

**Verification command:** `npm run test @linksAndPages`

---

## Part 2 Final Results

All 3 tests pass:

```
npm run test @noResult          -> OK
npm run test @atLeastOneResult  -> OK
npm run test @linksAndPages     -> OK
```

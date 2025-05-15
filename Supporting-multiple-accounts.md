*I wanted to get a sense of how difficult it would be to refactor the `org-gcal` codebase to support multiple accounts (currently [unsupported](https://github.com/kidd/org-gcal.el?tab=readme-ov-file#multiple-accounts)), so I asked Gemini 2.5 to provide an assessment. I'm copying the response below in case someone more skilled in Elisp than I am would consider submitting a PR. — [Pablo](https://github.com/benthamite)*

Supporting multiple Google accounts natively in `org-gcal` would be a moderately complex to significant undertaking. Here's an analysis of what would be involved:

**Current Single-Account Mechanism:**
*   `org-gcal` is currently designed around a single set of Google API credentials (`org-gcal-client-id`, `org-gcal-client-secret`).
*   It configures a single "provider" named `'org-gcal` with `oauth2-auto.el`.
*   All OAuth tokens are managed under this single provider context.
*   The `README.org` suggests a workaround for accessing calendars from other accounts: sharing those calendars with the primary Google account configured in `org-gcal`.

**To Natively Support Multiple Google Accounts, Changes Would Be Needed In:**

1.  **Configuration Management:**
    *   Instead of global `org-gcal-client-id` and `org-gcal-client-secret`, you'd need a way to store and manage multiple sets of these credentials, likely associated with a user-defined alias for each account (e.g., "work", "personal").
    *   The `org-gcal-fetch-file-alist` (or a new related variable) would need to associate each calendar ID not only with an Org file but also with one of these configured Google accounts.

2.  **OAuth Token Handling (`oauth2-auto.el` Interaction):**
    *   The core of the change would be how `org-gcal` interacts with `oauth2-auto.el`. Currently, functions like `org-gcal--get-access-token` call `(oauth2-auto-access-token calendar-id 'org-gcal)`.
    *   To support multiple accounts, the static `'org-gcal` provider name would need to become dynamic. For each configured Google account, `org-gcal` would need to:
        *   Define a unique provider name for `oauth2-auto.el` (e.g., `'org-gcal-work`, `'org-gcal-personal`).
        *   Populate `oauth2-auto-additional-providers-alist` with entries for each of these unique provider names, using their respective client IDs and secrets.
        *   When an operation is performed on a calendar, `org-gcal` would first determine which Google account that calendar belongs to (based on the updated configuration), then retrieve the access token using the corresponding unique `oauth2-auto` provider name.
    *   `oauth2-auto.el` appears to be capable of managing tokens for multiple providers if they are distinctly named and configured.

3.  **API Call Logic:**
    *   All functions making API calls (e.g., fetching events, posting events, deleting events) would need to ensure they are using the access token for the correct Google account associated with the target `calendar-id`. This would involve plumbing the account context or deriving it consistently.

4.  **User Interface:**
    *   When creating new events (e.g., via `org-gcal-post-at-point` on a new headline) or configuring new calendars, the UI would need to allow the user to specify which Google account should be used if it's not already clear from context.
    *   The initial OAuth authorization flow would need to be performed for each configured Google account.

5.  **Internal Data Structures:**
    *   Structures like `org-gcal--sync-tokens` (which map calendar IDs to API sync tokens) might be largely unaffected if calendar IDs are globally unique, but the process of obtaining/refreshing these tokens would be account-specific.

**Complexity Assessment:**

*   Modifying configuration variables and adapting `org-gcal-fetch-file-alist` is relatively straightforward.
*   The main complexity lies in robustly managing multiple OAuth contexts via `oauth2-auto.el`, ensuring each API call uses the correct account's token, and updating the UI. This involves careful refactoring of authentication and API request logic throughout the package.
*   Error handling for multiple accounts (e.g., one account's token expiring) would also need consideration.

In summary, while feasible, adding native multi-account support would require significant architectural changes to `org-gcal.el`. It's a non-trivial task compared to the current workaround of using Google Calendar's sharing features.


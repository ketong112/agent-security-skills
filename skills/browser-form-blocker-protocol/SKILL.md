# Browser Form Blocker Protocol

## Scope the browser task before dispatch

- Name the exact page, the exact action, and the browser the task must run in before you dispatch it. State which steps belong in that browser, including login checks and status checks, so no subtask defaults to a different browser.

- State the stop conditions in the dispatch itself. Cover anti bot checks, disabled submit buttons, login walls, and any button the task must never click, such as deposit, payment, or confirm buttons outside the assignment.

- Tell the task to stop and report when the target is not visible or the form will not submit. Forbid exploring, retrying in another browser, or waiting silently for the runtime to move the task.

## Handle the blocker without losing the form

- Report the blocker to the user at once while the filled form is still open. Say where it is stuck and what the user can take over, then stay idle so the user can drive the browser.

- Treat one failed anti bot check as the end of the agent attempt when the user has set that rule. Do not retry, do not switch browsers, and do not try another route around the check.

- Check the cookie consent choice before you blame an anti bot system for a disabled submit button. A necessary only choice can leave submit inactive on some sites, so surface the consent state to the user instead of changing it silently.

- Stop the task itself when a failed device browser task would otherwise be moved to a cloud browser against the assignment. A filled form in the user browser can close during that move, and a cloud retry can repeat a submission the site already warned against.

- Keep the filled form open until the user decides. Closing it destroys work the user could have finished by hand in seconds.

## Verify the whole account path before you ask the user for anything

- Follow the exact verb the user used. Sign up creates an account that does not exist yet and sign in uses one that does, and swapping them wastes the attempt and can lock the path. Confirm from the record whether the account exists before you dispatch either one.

- Check who created the password and who holds it before you send any password form. Never ask the user to fill a password the agent invented or one the user never held.

- Check that the browser can actually use the stored credential. A password kept only in a local file the browser cannot read is a dead end, so set new passwords through the secure form at sign up or use an email code path with no password. When neither path exists, do not create the account.

- State the account email in the same message as every password form request, together with the account label. The user should never have to ask which email a form belongs to.

- Check the end of the path connects before you start. The account can sign in again, the credential holder is known, the browser can use it, and the result can be submitted. When any link is missing, stop and report instead of asking the user to patch the gap mid task.

## Keep two account credentials separate

- Verify the exact page and field where a password or API key lives before you ask the user for anything. Open the page yourself and confirm the location first, so the user is never sent to find a value you have not located.

- Send only one secure form at a time. Name the account and the purpose in the message immediately before the form, using the same account label the task uses, such as account A or account B.

- Wait for that form to be completed and verify the signed in identity matches the named account before you send the next form. Never leave several indistinguishable forms outstanding at once.

- Treat autofill as no proof of identity. One saved login per site can overwrite the other account, so a form for account B can arrive filled with account A and must be checked before anything is submitted or tested.

- Check which accounts are already signed in to the browser profile before any OAuth or account picker step. Stop and report an unexpected signed in account instead of selecting it, and remove it only when the user orders that.

- Never ask the user to copy a password, API key or token out of an agent environment or cloud browser. Retrieve the value yourself in the same environment or use the secure connection flow, and open pages yourself instead of telling the user to open them.

- Stop before any probe when the active account identity cannot be verified. Testing with the wrong account proves nothing and can corrupt the comparison the two accounts exist for.

## Verify state live and close out clean

- Check the live browser window list live before you claim any tab or form is still open. A task report describes the moment it was written, and a browser move after that report can close the tab it describes.

- Report the result or the blocker first, then check the live browser window list again and close every leftover tab and window from the task. Leaving cleanup for the user to prompt is a failure of the task, not a follow up.

- Verify a submission from the live confirmation on the page or the receipt the site returns. Never claim a form was sent from the fact that the button was clicked.

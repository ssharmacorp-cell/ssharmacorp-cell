# Hi, I’m Sagar Kumar Sharma

[Connect on LinkedIn](https://www.linkedin.com/in/sagar-kumar-sharma-a20bb5226/) · [Explore my portfolio](https://ssharmacorp-cell.github.io/)

I work in business development at **OGIR.ai**, helping businesses use marketing automation to generate leads and engage customers. Outside work, I build JavaScript projects to explore how web products handle conversations, data and user accounts.

## Personal projects

| Project | What it does |
| --- | --- |
| [Sprig](https://github.com/ssharmacorp-cell/ai-chatbot) | Try a scripted conversation offline or connect the OpenAI API for live chat. |
| [Folio](https://github.com/ssharmacorp-cell/expense-tracker) | Explore monthly cash flow and filter expenses by category in a local SQLite ledger. |
| [Daybreak](https://github.com/ssharmacorp-cell/weather-dashboard) | Search cities and compare seven days of weather in local time. |
| [Secure Authentication API](https://github.com/ssharmacorp-cell/secure-authentication-api) | Manage sign-ins across devices with independently revocable sessions. |

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-326B32?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-24292F?logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-00684A?logo=mongodb&logoColor=white)

## Featured project · [Secure Authentication API](https://github.com/ssharmacorp-cell/secure-authentication-api)

**How do you sign out on one device without interrupting another?** This demo gives each login its own MongoDB session. Every protected request checks both the signed access token and the session record. Signing out deletes just that session.

| Explore the code | What to look for |
| --- | --- |
| [Registration and login](https://github.com/ssharmacorp-cell/secure-authentication-api/blob/main/app.js#L54-L95) | Passwords are hashed with bcrypt. Each login issues a 15-minute JWT and a separate refresh token. |
| [Token rotation](https://github.com/ssharmacorp-cell/secure-authentication-api/blob/main/app.js#L96-L109) | A single database operation replaces the stored token digest, so a refresh token works only once. |
| [Integration tests](https://github.com/ssharmacorp-cell/secure-authentication-api/blob/main/tests/auth.test.js) | Two requests try to use the same refresh token at once. The test checks that exactly one succeeds. |

[Run the demo locally](https://github.com/ssharmacorp-cell/secure-authentication-api#run-locally) · [Follow a request](https://github.com/ssharmacorp-cell/secure-authentication-api#how-requests-work) · [Browse my repositories](https://github.com/ssharmacorp-cell?tab=repositories)

## Feedback

Have an edge case to test or an idea for improving the API? [Open an issue](https://github.com/ssharmacorp-cell/secure-authentication-api/issues) with the behavior you’d expect.

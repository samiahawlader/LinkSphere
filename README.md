# WorkSphere

WorkSphere is a freelance marketplace prototype for a Web Programming course team project. This contribution includes the **Freelancer** and **Client** frontends.

## Live dashboards

- [Freelancer dashboard](https://samiahawlader.github.io/WorkSphere/)
- [Client dashboard](https://samiahawlader.github.io/WorkSphere/client.html)

## Run locally

1. Clone the repository or download and extract its ZIP.
2. Open [`index.html`](index.html) in Chrome, Edge, or another modern browser.
3. Use the sidebar to explore the freelancer workspace. Select **Switch to client** or open [`client.html`](client.html) directly.

The frontend uses plain HTML and CSS. It runs offline without a build step or server.

## Freelancer workspace

| Page | Features |
| --- | --- |
| [Dashboard](index.html) | Active contracts, job listings, recent activity, and wallet summary |
| [My profile](profile.html) | Profile details, GitHub profile URL, and portfolio and document selection |
| [Find jobs](jobs.html) | Job briefs, project quotes, and proposal form |
| [My work](delivery.html) | Progress percentages, project notes, and delivery file selection |
| [Messages](freelancer-messages.html) | Client conversation and message form |
| [Wallet](wallet.html) | Dummy balance and payment history |

## Client workspace

| Page | Features |
| --- | --- |
| [Dashboard](client.html) | Project status, incoming proposals, and deliveries to review |
| [Post a project](post-project.html) | Project briefs, budget estimates, and quote requests |
| [Proposals](proposals.html) | Compare quotes, approve a proposal directly, or collect candidates in the shortlist and approve one there |
| [Messages](messages.html) | Freelancer conversation and message form |
| [Review work](review.html) | Choose a star rating and leave feedback when approving a delivery or progress update |

## Frontend scope

[style.css](style.css) provides the shared layout and responsive styling. The site uses preset content and browser form validation. Proposal selections and work approvals are shown on the current page. Saving changes, uploading files, sending messages, and processing payments require a backend.

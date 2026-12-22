# ClassView AI — standalone test lab 0.1

This is a fictional-data-only, independently deployed proof of concept. It is not a ClassView update and it must not be used for real pupil records. No main application files or storage are modified.

## Deploy
1. Create a separate GitHub organisation (e.g. classview-ai-testing, if available) and a new repository (e.g. ai-lab). A repository under either existing ClassView GitHub account is NOT a separate web origin. Do not put this in the existing ClassView repositories.
2. Upload index.html and README.md to the new repository; enable GitHub Pages from the main branch/root. Open the published HTTPS Pages URL. The hostname must differ from BOTH ClassView live and testing hostnames. A subfolder under the same hostname is not enough.
3. Create a dedicated Groq free-plan key, leaving billing disabled. Enable zero data retention in Groq Data Controls. Do not paste the key anywhere other than the lab's password field; never commit it, share it or attach screenshots of it.
4. Use the key for this session, select a fictional test, preview the prompt, then generate. Check speed, tone, correctness and placeholder preservation. Repeat for all five tests. Select Clear session when finished.

## Security scope
- Standalone, no bridge, database access, files, real notes, user-defined prompts, storage writes, service worker, remote script, analytics or model tool calls.
- Script/style integrity hashes in the document CSP; connect-src permits only the Groq chat-completions endpoint. This is not a defence against a maliciously replaced HTML file.
- No persistent API key. The key is held in page memory, cleared from its field on apply, removed from memory on Clear session or pagehide; a browser or compromised page could still expose it while loaded. Browser autofill behaviour varies; do not save credentials if a browser offers to.
- Strictly fixed synthetic prompts, recipient choices; no actual pupil data. All generated content is rendered as text and checked for expected format, not correctness. Human review remains mandatory.
- No automatic retry, requests only on explicit generation, cancellation and timeout. No mail sending.
- Blocks the two known ClassView hostnames and non-HTTPS/embedded use. Hostname checks are a guard against accidental deployment, not a substitute for verifying distinct origins.
- No paid model fallback or billing code. Costs are ultimately governed by your provider account / plan.
- Next stage: test on iPad, verify browser request support, then design a narrow, validated bridge between independently hosted origins. Do not add a connection to the production ClassView app until security review is complete.

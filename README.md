# ClassView AI — standalone test lab 0.2.2

This is a fictional-data-only, independently deployed proof of concept. It is not a ClassView update and it must not be used for real pupil records. No main application files or storage are modified.

## Deploy
1. For fictional-only testing, create a NEW repository (e.g. ai-lab) in classview-testing. Never replace the main classview repository. Alternatively, use a separate HTTPS origin.
2. Upload index.html and README.md to the new repository; enable GitHub Pages from the main branch/root. Open the published HTTPS Pages URL. The live hostname is blocked. On classview-testing.github.io you must explicitly acknowledge that the entire origin contains fictional data only. This is NOT a genuine isolation test; separate hostname needed for production.
3. Create an account at https://openrouter.ai/ and a dedicated API key at https://openrouter.ai/settings/keys. Leave billing disabled; do not purchase credits. Turn off optional input/output logging and data sharing if offered. Select the free Gemma 4 26B model (default) or the official free-only router openrouter/free. The actual model is displayed when returned. Test connection sends only a fixed READY prompt with a 30-second timeout. Full synthetic tests have a 75-second timeout with visible elapsed time and cancellation. Free routing is not a guarantee of zero retention or no training: only synthetic data is allowed. Do not paste the key anywhere other than the lab's password field; never commit it, share it or attach screenshots of it.
4. Use the key for this session, select a fictional test, preview the prompt, then generate. Check speed, tone, correctness and placeholder preservation. Repeat for all five tests. Select Clear session when finished.

## Security scope
- Standalone, no bridge, database access, files, real notes, user-defined prompts, storage writes, service worker, remote script, analytics or model tool calls.
- Script/style integrity hashes in the document CSP; connect-src permits only the OpenRouter chat-completions endpoint. This is not a defence against a maliciously replaced HTML file.
- No persistent API key. The key is held in page memory, cleared from its field on apply, removed from memory on Clear session or pagehide; a browser or compromised page could still expose it while loaded. Browser autofill behaviour varies; do not save credentials if a browser offers to.
- Strictly fixed synthetic prompts, recipient choices; no actual pupil data. All generated content is rendered as text and checked for expected format, not correctness. Human review remains mandatory.
- No automatic retry, requests only on explicit generation, cancellation and timeout. No mail sending.
- Blocks live hostname, the main testing app path, and non-HTTPS/embedded use. The shared testing hostname is allowed only after explicit fictional-only acknowledgement, which is not persisted. This is not browser isolation.
- Only the allowlisted free model or official free-only router is requested. No paid model fallback or billing code. The underlying model can vary, and free availability and account policy restrictions may still cause errors. Do not relax privacy settings to resolve these errors. Costs are ultimately governed by your provider account / plan.
- Next stage: test on iPad, verify browser request support, then design a narrow, validated bridge between independently hosted origins. Do not add a connection to the production ClassView app until security review is complete.

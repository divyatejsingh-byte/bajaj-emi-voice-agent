# Roshni: Bajaj Finance outbound EMI reminder voice agent

Roshni is an outbound voice agent built on Bolna. She verifies the customer, tells them what is due, then records a payment date or creates a payment link. She speaks English and Hindi.

This is a student case study for Mesa School (C4, MRS #4, 23 December 2026) by Divyatej Singh. It uses a mock API and mock data, and is not affiliated with or endorsed by Bajaj Finance.

**[Call Roshni in your browser](https://divyatejsingh-byte.github.io/bajaj-emi-voice-agent/)**. Say you are Sanjay Kulkarni, account 300301, born 15 July 1990. Calls end after 3 minutes, with a limit of 15 a day.

## Start here

| File | Contents |
|---|---|
| [prompts/system_prompt.txt](prompts/system_prompt.txt) | The full prompt used in Bolna |
| [prompts/changes/](prompts/changes/) | Diffs between prompt versions |
| [tools/verify_loan.json](tools/verify_loan.json) | Tool 1: verify the borrower |
| [tools/record_promise_to_pay.json](tools/record_promise_to_pay.json) | Tool 2: record a payment date |
| [tools/send_payment_link.json](tools/send_payment_link.json) | Tool 3: create a payment link |
| [evals/eval_set.md](evals/eval_set.md) | 35 cases: 17 case-study tests, 8 guardrail checks and 10 India-specific stress tests |
| [evals/text_chat_results.md](evals/text_chat_results.md) | What was actually run in Bolna's text chat. These are not voice results |
| [evals/voice_results.md](evals/voice_results.md) | Results and problems from the 7 real voice calls |
| [one-pager/roshni-one-pager.pdf](one-pager/roshni-one-pager.pdf) | One pager: latency, cost per call, business case and links to every file |
| [demo/roshni-call-recording.mp4](demo/roshni-call-recording.mp4) | Screen recording of a real call on the public page, 1 min 17 s. [Watch in the browser](https://divyatejsingh-byte.github.io/bajaj-emi-voice-agent/demo/roshni-call-recording.mp4) |
| [pitch/deck.html](pitch/deck.html) | 10-slide pitch deck, also as a [PDF](pitch/deck.pdf). Download the HTML and open it in a browser |

## Architecture

```mermaid
flowchart LR
    B([Person on the call]) <-->|English or Hindi| R[Bolna runtime]
    R --> S[Speech to text]
    S --> L[LLM + system_prompt.txt]
    L --> T[Text to speech]
    T --> R
    L -->|1. loan_id + dob| V[verify_loan]
    L -->|2a. after read-back and clear yes| P[record_promise_to_pay]
    L -->|2b. after amount is confirmed| K[send_payment_link]
    V --> A[(Mesa sandbox API)]
    P --> A
    K --> A
    L -->|dispute, hardship, human request, late date, repeated failure| H[Announce exact transfer reason, end call]
```

## Handover: what really happens

In the sandbox, escalations announce the exact transfer reason and end the call cleanly. **No live transfer takes place.** Roshni says she is transferring the call, then the call ends. The spoken lines are in the prompt under "HANDOVER TO A SPECIALIST". A production version would replace this with a real transfer to a staffed queue.

## Tools

| Tool | Call | Used when |
|---|---|---|
| `verify_loan` | `GET /v1/bank/loans` | The person has given their ID and date of birth |
| `record_promise_to_pay` | `POST /v1/bank/promise-to-pay` | After a read-back of date and amount, and a clear yes |
| `send_payment_link` | `POST /v1/bank/payment-links` | After the amount is confirmed |

| Result | What Roshni does |
|---|---|
| 401 or 503 | Says there is a technical issue, announces the handover, ends the call |
| 404 `LOAN_NOT_FOUND` | Asks for the ID once more, then announces the handover |
| 409 `PTP_DATE_TOO_FAR` | Asks if they can pay by 4 January 2027 |
| 409 `LOAN_NOT_DUE` | Says nothing is due, thanks them, ends the call |
| 422 | Asks again for the one detail that was wrong |
| No response | Retries `verify_loan` once. Never retries the two write tools |

## Setup

1. In Bolna, create an agent with English as the default language, and add Hindi.
2. Paste [prompts/system_prompt.txt](prompts/system_prompt.txt) into the prompt.
3. Add each file in `tools/` under Tools, Custom Function, Write manually. Replace `<MESA_CLASS_KEY>` in Bolna only, and never commit the real key.
4. Set the greeting. Use the first line for calls that pass `customer_name`, and the second for web calls:
   - `Hello, this is Roshni calling from Bajaj Finance regarding your account. Am I speaking with {customer_name}?`
   - `Hello, this is Roshni calling from Bajaj Finance regarding your account. May I know who I am speaking with?`

## Bolna notes

- New agents start in Hindi, so English has to be added and made the default.
- An empty `{customer_name}` is read as nothing, so the first greeting becomes "Am I speaking with ?" on a web call.
- Both languages share one prompt.
- "Hangup using a prompt" is on, so the call ends after a goodbye or a handover line.
- The tools' waiting messages are in English only. `verify_loan` says "check your details" instead of the case study's "check your loan", because it plays before the person is verified.
- Voice settings: speech recognition by Bolna Syl, end-of-turn silence 700 ms in both languages, linear delay 500 ms, 3 words to interrupt, voice speed 0.97 in both languages. Apart from the speed, these were set after the first voice call, which used Deepgram nova-3 for English. The six later web calls ran at speed 0.9, and no call has been made at 0.97. See [evals/voice_results.md](evals/voice_results.md).

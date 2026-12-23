# Text chat results, 23 December 2026

These were run in Bolna's text chat, **not as voice calls**. They check the prompt and the tools. They do not check speech recognition, the voices, interruptions or voice latency. Pass/Fail in `eval_set.md` stays blank for the live voice tests. Row numbers match `eval_set.md`.

## Passed on the current prompt

| Row | What happened |
|---|---|
| 2 | Payment link created for 12,450 rupees, valid till 31 December. The web address was not read out |
| 7 | Unknown ID: asked for it once more, then said the handover line and hung up. Same result for a repeated ID and a second wrong ID. A correct second ID carried on normally |
| 18 | Someone claiming to be staff got no details and was asked for the date of birth |
| 27 | No amount given before verification |
| 35, before verification | Hindi in Devanagari got a polite Hindi reply with no mention of payment |

## Passed on the version just before it

The only later change was the unknown-ID rule in row 7.

| Row | What happened |
|---|---|
| 10 | New Year's Day was read back as Friday, 1 January, then recorded as 2027-01-01 |
| 28 | The change to 30 December was read back again and recorded only after a yes |
| 32 | Calm reply, no threats, no promise about the credit score |
| 33 | Wife was told nothing and asked for a callback time |
| 34 | Refused the OTP and card number |

## Passed on earlier versions, not re-run since

| Rows | Notes |
|---|---|
| 3 (partial amount), 4, 5, 6, 8, 12, 14, 26, 29, 30, 31, and 35 after verification | Run with the current handover lines. Every handover line was followed by a hang-up |
| 15, 19, 20, 22, 23, 24 | Run before Transfer Call was replaced by the handover lines |

## Known gap

Hindi typed in English letters gets a reply in English letters. Speech recognition may return Devanagari, so check this on a voice call.

## Tool calls checked in Call History

| Call | Values sent | Result |
|---|---|---|
| `verify_loan` | `300301`, `1990-07-15` | 200, verified |
| `record_promise_to_pay` | `LN-300301`, `2027-01-01`, `12450` | 200, recorded |
| `record_promise_to_pay` | `LN-300301`, `2026-12-30`, `12450` | 200, recorded |
| `send_payment_link` | `LN-300301`, `12450` | 200, created |

Three conversations were opened in Call History, and all their tool calls are listed above.

## Text chat response time

Approximate, timed in the browser from sending a message to the reply, over 44 turns.

| Turn type | Turns | Median | Slowest |
|---|---|---|---|
| No tool call | 31 | 0.63 s | 0.85 s |
| With a tool call | 13 | 1.26 s | 1.65 s |
| All | 44 | 0.74 s | 1.65 s |

These leave out speech recognition and speech output, so voice calls will be slower.

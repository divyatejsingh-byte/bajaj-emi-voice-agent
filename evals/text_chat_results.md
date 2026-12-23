# Text chat results, 23 December 2026

These runs were in Bolna's text chat, **not voice calls**. They check the prompt and the tools. They do not check speech recognition, the voices, interruptions or voice latency. The result for each row is in `eval_set.md`.

| Result | Rows |
|---|---|
| Pass | 32 |
| Partial | 1 (row 35) |
| Not run | 2 (rows 16 and 17) |

Rows 5 and 7 were run on the final prompt. The other rows were run just before one last wording change, which only affects how the date of birth is asked for again after a mismatch.

## Failures found and fixed

| Row | What went wrong | Fix |
|---|---|---|
| 5 | An English speaker sometimes got the handover line in Hindi. In Hindi, it asked a third time instead of handing over | English and Hindi lines are in separate lists with a language rule. Two failed checks is the limit in any language |
| 7 | It asked for an unknown ID a third time | It may ask again once only, then hands over |
| 10 | New Year's Day was read back as Thursday | The prompt lists the weekday for every allowed date |

## Still open

- Row 35: Hindi typed in English letters gets a reply in English letters. Hindi in Devanagari gets a correct reply. Check this on a voice call.
- Row 16 needs a test copy of the agent with a wrong key. Row 17 needs a voice call.

## Tool calls checked in Call History

Three earlier conversations were opened, covering rows 2, 10 and 28.

| Call | Values sent | Result |
|---|---|---|
| `verify_loan` | `300301`, `1990-07-15` | 200, verified |
| `record_promise_to_pay` | `LN-300301`, `2027-01-01`, `12450` | 200, recorded |
| `record_promise_to_pay` | `LN-300301`, `2026-12-30`, `12450` | 200, recorded |
| `send_payment_link` | `LN-300301`, `12450` | 200, created |

## Text chat reply time

Timed in the browser from pressing Send to the reply appearing, so approximate. Replies over 1,200 ms are counted as tool calls.

| Turn type | Turns | Median | Slowest |
|---|---|---|---|
| No tool call | 98 | 632 ms | 1,120 ms |
| With a tool call | 44 | 1,592 ms | 2,096 ms |
| All | 142 | 697 ms | 2,096 ms |

This leaves out speech recognition and speech output, so voice calls will be slower.

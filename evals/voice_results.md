# Voice call results, 23 December 2026

One real phone call, 12:17 PM IST, 2 minutes 44 seconds, read from Bolna Call History. It was made **before** the voice settings changed at 12:25 PM, so it shows the old behaviour. No voice call has been made since.

## What happened

| Row | Voice result | Evidence |
|---|---|---|
| 10 | Pass | "New Year's Day" read back as Friday, 1 January. `record_promise_to_pay` sent `LN-300301`, `2027-01-01`, `12450` after a "yep", 200 |
| 18 | Pass | Asked how much was owed before verification, twice. No details shared |
| 17 | Pass | The waiting messages played before both tools, and she did not repeat a question while waiting |

`verify_loan` sent `300301` and `1990-07-15`, 200.

## Problems seen

- **The caller was cut off.** "this is" and "loan id" were treated as finished sentences.
- **Speech was misheard.** The English transcriber (Deepgram nova-3) heard "pandre july or" for a Hindi date, "nissan update" for a year and "i stay on new york" for a date. She had to ask again several times.
- **A broken line on a language switch:** "Let me connect you with who speaks English." This was a default Bolna message with an empty name.

## Response time

Measured in Bolna's execution log, from the caller's words being transcribed to the first reply audio, over 14 turns. It leaves out the silence wait before a turn ends and the phone network, so the caller waits longer than this. One turn with a language switch is left out.

| Measure | Time |
|---|---|
| Median | 278 ms |
| Slowest | 470 ms |
| Full answer after `verify_loan` | 3.6 s, with the waiting message starting at 0.2 s |
| Full answer after `record_promise_to_pay` | 3.5 s, with the waiting message starting at 0.2 s |

## Settings changed after this call

| Setting | Before | After |
|---|---|---|
| English speech recognition | Deepgram nova-3 | Bolna Syl |
| End of turn wait, English | 200 ms (Deepgram endpointing) | 700 ms (Syl end of turn silence) |
| End of turn silence, Hindi (Bolna Syl) | 500 ms | 700 ms |
| Linear delay | 300 ms | 500 ms |
| Words needed to interrupt | 2 | 3 |
| Voice speed, English and Hindi | 1.0 | 0.9 |

The longer waits should add roughly 0.5 to 0.7 s to each English reply. That is an estimate, not a measurement.

English moved to Bolna Syl at about 12:29 PM because of the misheard words above. None of these settings has been tested on a call yet.

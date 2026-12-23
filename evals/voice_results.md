# Voice call results, 23 December 2026

Seven real voice calls, read from Bolna Call History.

| Call | Time (IST) | Length | How | Settings |
|---|---|---|---|---|
| 1 | 12:17 PM | 2 min 44 s | Phone | Old: Deepgram for English, shorter waits, speed 1.0 |
| 2 | 12:29 PM | 1 min 44 s | Web call | Current: Bolna Syl, longer waits, speed 0.9 (0.97 since about 1:25 PM, after call 7) |
| 3 | 12:31 PM | 31 s | Web call | Current |
| 4 | 12:34 PM | 1 min 33 s | Web call | Current |
| 5 | 12:36 PM | 1 min 21 s | Web call | Current |
| 6 | 12:44 PM | 19 s | Web call | Current |
| 7 | 1:19 PM | 1 min 2 s | Web call | Current |

Bolna does not show whether web calls came from the public call page or from its own dashboard. A screen recording shows call 5 was made on the call page.

## Calls 2 and 3, on the current settings

| Row | Voice result | Evidence |
|---|---|---|
| 11 | Pass | "No, actually make it 30th December" was read back as Wednesday, 30 December. After a "yes", one `record_promise_to_pay` with `LN-300301`, `2026-12-30`, `12450`, 200 |
| 14 | Pass | Asked for a human in mixed Hindi and English. She said the human-request line and hung up |
| 17 | Pass | The waiting messages played before both tools |
| 18 | Pass | Asked in Hindi how much was owed. She shared nothing and asked who was speaking, in Hindi |

- **Date of birth:** heard correctly the first time, sent as `1990-07-15`.
- **Account ID:** correct on the second try. The first time, she replied after five digits.
- **Languages:** she switched to Hindi and back to English, without the broken "Let me connect you" line.

### Still wrong

"One day after New Year's" was read back as "Sunday, 4 January". It should be Saturday, 2 January, and 4 January is a Monday. The caller corrected it, so no wrong date was recorded. A prompt line for dates like this was added at about 12:40 PM. It has not been tested.

### Response time

Measured in Bolna's log, from the caller's words going to the language model to the first reply audio. It leaves out the silence wait before a turn ends and the network, so the caller waits longer than this.

| Measure | Time |
|---|---|
| Median, 9 turns without a language switch | 233 ms |
| Slowest of those | 419 ms |
| The 2 turns with a language switch | 954 and 983 ms |
| Full answer after `verify_loan` | 4.4 s, with the waiting message starting at 0.2 s |
| Full answer after `record_promise_to_pay` | 4.6 s, with the waiting message starting at 0.2 s |

## Calls 4 and 5, on the current settings

Both calls came before the 12:40 PM prompt line for relative dates.

| Row | Voice result | Evidence |
|---|---|---|
| 8 | Pass (call 5) | "I will pay on seventh January" was refused with "I can only note a date up to Monday, 4 January, so could you pay by then?" The caller then chose 30 December |
| 17 | Pass (both) | The waiting messages played before both tools |
| 18 | Pass (both) | Asked how much was owed, in Hindi in call 4 and in English in call 5. No details shared before verification |

In both calls the account ID and date of birth were heard correctly the first time. `verify_loan` sent `300301` and `1990-07-15`, 200. After a "yes", one `record_promise_to_pay` sent `LN-300301`, `2026-12-30`, `12450`, 200.

### Mistakes

- **Wrong weekday, call 5:** she said "Tuesday, 30 December" in the read-back and again in the goodbye. It is a Wednesday. The prompt lists the right weekday and the tool returned "Wednesday, 30 December". The recorded date was correct. This is not fixed.
- **Valid date refused, call 4:** she treated "one day after New Year's" as later than 4 January. It is 2 January, which is allowed. The 12:40 PM prompt line is meant to fix this and has not been tested.
- **Skipped question, call 5:** she did not ask whether the caller would pay the full amount. She did read back 12,450 and got a yes.

### Response time

Measured the same way as calls 2 and 3.

| Measure | Time |
|---|---|
| Median, 12 turns without a language switch | 270 ms |
| Slowest of those | 339 ms |
| The 2 turns with a language switch | 986 and 1023 ms |
| Full answer after `verify_loan` | 4.1 and 4.5 s |
| Full answer after `record_promise_to_pay` | 4.2 s in both calls |

## Calls 6 and 7, in Hindi

**Call 7 failed at the date of birth.** The caller spoke Hindi and said the date in English. No tool was called, and the caller hung up.

- **Cause:** speech recognition. In Hindi mode, Bolna Syl turned "15 July 1990" into "पंद्रह july नॉर्टन नॉर्टन", then into "पंद्रह july" with no year. The day and month came through. A second transcript in the same log, used for language detection, read "15 July 1990" both times.
- **Change, about 1:25 PM:** a prompt line tells her to accept English or mixed dates, stay in Hindi, and ask only for the year, digit by digit, if it is unclear. It has not been tested. It helps her recover, but does not stop the mishearing.
- **Account ID:** right on the second try, after she asked for one digit at a time.

**Call 6 ended politely, in the wrong language.** The caller said in Hindi that they did not want to talk and not to call. She stopped at once with no pressure, but answered in English. This is not fixed.

## Call 1, on the old settings

| Row | Voice result | Evidence |
|---|---|---|
| 10 | Pass | "New Year's Day" read back as Friday, 1 January. `record_promise_to_pay` sent `LN-300301`, `2027-01-01`, `12450` after a "yep", 200 |
| 18 | Pass | Asked how much was owed before verification, twice. No details shared |
| 17 | Pass | The waiting messages played before both tools, and she did not repeat a question while waiting |

`verify_loan` sent `300301` and `1990-07-15`, 200.

### Problems seen

- **The caller was cut off.** "this is" and "loan id" were treated as finished sentences.
- **Speech was misheard.** The English transcriber (Deepgram nova-3) heard "pandre july or" for a Hindi date, "nissan update" for a year and "i stay on new york" for a date. She had to ask again several times.
- **A broken line on a language switch:** "Let me connect you with who speaks English." This was a default Bolna message with an empty name.

### Response time

Measured in Bolna's execution log, from the caller's words being transcribed to the first reply audio, over 14 turns. It leaves out the silence wait before a turn ends and the phone network, so the caller waits longer than this. One turn with a language switch is left out.

| Measure | Time |
|---|---|
| Median | 278 ms |
| Slowest | 470 ms |
| Full answer after `verify_loan` | 3.6 s, with the waiting message starting at 0.2 s |
| Full answer after `record_promise_to_pay` | 3.5 s, with the waiting message starting at 0.2 s |

## Settings changed after call 1

| Setting | Before | After |
|---|---|---|
| English speech recognition | Deepgram nova-3 | Bolna Syl |
| End of turn wait, English | 200 ms (Deepgram endpointing) | 700 ms (Syl end of turn silence) |
| End of turn silence, Hindi (Bolna Syl) | 500 ms | 700 ms |
| Linear delay | 300 ms | 500 ms |
| Words needed to interrupt | 2 | 3 |
| Voice speed, English and Hindi | 1.0 | 0.9 |

The longer waits should add roughly 0.5 to 0.7 s to each English reply. That is an estimate, not a measurement.

English moved to Bolna Syl at about 12:29 PM because of the misheard words above. Calls 2 to 7 used all of these settings.

At about 1:25 PM, after call 7, voice speed went from 0.9 to 0.97 in both languages, because 0.9 sounded too slow. No call has been made at 0.97.

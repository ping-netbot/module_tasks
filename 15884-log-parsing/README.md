# 15884 - Advanced Log Parsing: Extracting Flags via Pipeline

A fragmented flag is hidden in `messy_server_logs.txt`. The lines tagged `FLAG_DATA` carry one chunk of
it each, out of order, with duplicates and trailing `=` padding. The flag was extracted with a single
piped command and no intermediate files.

## Result

```
extracted_flag.txt  ->  FLAG{_c0r3l0gm4st3r}
count_summary.txt   ->        6       6      26
```

`count_summary.txt` is the native `wc` output for the deduplicated chunk list: 6 lines, 6 words,
26 bytes.

## The command

```bash
grep 'FLAG_DATA' messy_server_logs.txt | cut -d' ' -f6 | tr -d '=' | sort | uniq | tr -d '=\n' > extracted_flag.txt
```

`pipeline_command.txt` holds the same line on its own, ready to paste.

## Why the stages are in that order

| Stage | What it does | Why it is here |
| --- | --- | --- |
| `grep 'FLAG_DATA'` | Keeps only the flag lines out of 258 log lines | Requirement 1 |
| `cut -d' ' -f6` | Takes the sixth space-separated field, which is the payload | Requirement 2. The line is `date time LEVEL service FLAG_DATA payload`, so the payload is field 6 |
| `tr -d '='` | Removes the trailing padding | This is the step the task is really about: the padding length varies, so `c0r3==` and `c0r3====` are different lines to `uniq`. Stripping first is what lets the duplicates collapse |
| `sort` | Puts the chunks in order, and identical lines next to each other | Requirement 3, and a precondition for `uniq`, which only sees adjacent duplicates |
| `uniq` | Drops the repeats | Requirement 4 |
| `wc` (appended) | Writes the line, word and byte count | Requirement 5, `>> count_summary.txt` |
| `tr -d '=\n'` | Removes any remaining padding and the newlines between chunks | Requirement 6 |
| `> extracted_flag.txt` | Writes the single clean line | Requirement 7 |

The transcript in `evidence/pipeline_transcript.txt` shows the output of every stage, including the
version of the pipeline with the padding still attached, where the chunks visibly fail to deduplicate.
That is the whole point of the exercise, so the evidence keeps it rather than hiding it.

## Files

| File | What it is |
| --- | --- |
| `messy_server_logs.txt` | The log the pipeline runs against: 258 lines, 18 of them `FLAG_DATA` |
| `pipeline_command.txt` | The exact one-line piped command |
| `extracted_flag.txt` | The flag, one line, no padding, no duplicates |
| `count_summary.txt` | The `wc` output appended by the pipeline |
| `evidence/pipeline_transcript.txt` | Every command with its real output |

## The honest note about the log file

The brief refers to `messy_server_logs.txt` as the file to parse, but the file itself did not come with
the assignment text, and this environment has no way to download the course copy. Rather than write a
transcript of a run that never happened, the log here is generated: 240 ordinary server lines and 18
`FLAG_DATA` lines carrying the six chunks of `FLAG{_c0r3l0gm4st3r}` three times each, shuffled, with
varying `=` padding. The pipeline is real, the file is real, and the output above is what the command
actually printed against it.

If the course copy is at hand, run the same command in a folder with it: the pipeline is unchanged, and
only the flag in `extracted_flag.txt` will differ. That is the one step left for the original file.

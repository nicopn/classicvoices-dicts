# Classic Voices Dictionaries

This is the official collection of pronunciation fixes for [Classic Voices](https://github.com/levi-gobin/classicvoices). As of version 0.6, if you enable community dictionaries in Classic Voices, this repository is where they're gotten from.

## Folder structure

At the root of this repo are several `.dic` files named by language codes. Classic Voices combines entries from the most general language code to the most specific, such that entries in, for instance, `en-us.dic` only apply to American English voices and either add to or override those found in `en.dic`. Entries are overwritten this way if both their pattern and type match. This allows regional dictionaries to build upon the general language dictionary without having to duplicate its entries. The exception to this is `macintalk.dic` which only applies to the Macintalk voices hosted on Apple builds of Classic Voices, since its pronunciation rules are different.

The `phonemes` subfolder contains a list of phonemes for every language, along with example words that use them. This is what the Insert Phoneme dialog in the Classic Voices dictionary editor uses, and also serves as a reference for those looking to type phonemes by hand.

## Dictionary file syntax

The dictionary files in this repo are similar in syntax to those of NVDA. Each line in a dictionary file can either be a comment beginning with `#`, or four tab-separated fields: pattern, replacement, case-sensitive, and type.

- **Pattern** is what must match for the dictionary entry to trigger.
- **Replacement** is what the matched text gets replaced with.
- **Case-sensitive** determines whether capitalization must be exact for the pattern to trigger, where `0` means that capitalization doesn't matter and `1` means that it does.
- **Type** determines how to interpret the pattern field:
  - `0`: Match anywhere in the text.
  - `1`: Interpret the pattern and replacement as regular expressions. Patterns match anywhere in the text by default, just like Python's `re` module. The replacement supports capture group references such as `\1`. The case-sensitive field also applies to regular expression matching.
  - `2`: Only match if the pattern is a whole word. Word boundaries work like `\b` in regular expressions, where word characters are letters in any Unicode script, digits in any unicode script, and underscores (`_`).

## Phonemes

Phonemes can be typed in the replacement field, wrapped in double tildes, `~~like this~~`. These dictionaries use X-SAMPA as their phonetic representation; consult [the Wikipedia article on X-SAMPA](https://en.wikipedia.org/wiki/X-SAMPA#Notation) or the files in `./phonemes` for a reference.

When a dictionary entry matches within a word and its replacement contains at least one phoneme sequence, the replacement is spliced together with any unmatched portions of the original word. Both the prefix and suffix can be preserved this way. The unmatched portions are also converted to phonemes as part of the resulting word, but aren't processed by any additional dictionary entries. This makes it possible to define pronunciation rules for multiple word forms using a single dictionary entry.

If you defined a regex in your pattern field that matches multiple things by way of alternation (`|`), you can add a set of parenthesized phonemes with pipes in between  like `(wVn|tu|Tri)`. Each set of these corresponds to one capturing group from the  pattern regex in the order they were written, and each pipe is one alternative from that group. This lets you define word forms through the `|` metacharacter and change your phonemes depending on what form matched.

## Phoneme Writing Conventions

These conventions are intended to make dictionary entries sound correct across as many dialects of a language as possible. Currently, these conventions only exist for English, as it is the only language with dictionary entries. Please follow them when contributing.

- The vowel in "bother" should be represented with `Q`, while the vowel in "father" should be represented with `A`, even for accents that merge them, such as US English. This preserves the distinction for accents that pronounce them differently.
- Flaps (such as the t in "metal" and the d in "medal") should be written with `t` or `d` depending on what sound they represent. Otherwise, non-US voices that don't flap will pronounce them with a d sound.
- R-colored vowels, such as the ones in "par", "pear", "peer", "pour", "poor", "pure", and "upper", should be written with an r (see phonemes/en.txt). This is to avoid rhotic accents such as US English dropping the r when non-rhotic ones say it fine.

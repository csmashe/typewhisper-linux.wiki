# Dictionary & Term Packs

The Dictionary holds corrections and terms that TypeWhisper applies to your transcriptions, plus built-in term packs you can toggle on and off. Dictionary corrections and vocabulary boosting run as part of the dictation post-processing pipeline.

![The Dictionary page: the vocabulary-boosting toggle, the All / Terms / Corrections / Packs tabs, search, and the add-entry row (Correction / Term)](images/dictionary.png)

## Dictionary entries

Dictionary entries cover corrections and terms that the transcription pipeline applies. Each entry supports the following:

| Attribute | Description |
| --- | --- |
| Starring | Mark an entry as starred. |
| Priority | Set the entry's priority. |
| Source | How the entry originated: `Manual`, `Import`, `CorrectionSuggestion`, or `AutoLearned`. |
| Times applied | How many times the entry has been applied to transcriptions. |
| Times corrected | How many times the entry has been corrected. |

Entries sourced from `CorrectionSuggestion` and `AutoLearned` come from edits you make in [[History]]. **They are only saved here when _Auto-learn approved history corrections_ is enabled on the [[Dictation]] settings page** — that toggle is **off by default**, so without it your history edits do not create dictionary entries.

![A learned dictionary entry — "app → application" — showing its Correction source label, priority, times-applied counter, star, and enable toggle](images/dictionary-entry.png)

## Built-in term packs

TypeWhisper ships built-in term packs that you can enable or disable with toggles. Turn on the packs relevant to your vocabulary to improve recognition of those terms.

![The built-in term packs (Web Development, .NET / C#, DevOps & Cloud, Data & AI, Design, Game Development, Mobile, Cybersecurity, and more), each with a term count and an enable/disable toggle](images/dictionary-packs.png)

## Vocabulary boosting

Vocabulary boosting from the dictionary is applied in the dictation post-processing pipeline, so your terms and corrections shape the text after transcription. This works alongside dictionary corrections during the same post-processing stage.

## Related pages

- [[History]] — where correction suggestions are generated and auto-learned into the dictionary.
- [[Snippets]] — reusable text expansions that complement dictionary terms.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Dictionary and term-packs screenshots. |
| 2026-06-17 | Added correction entry-detail screenshot; documented the auto-learn requirement. |

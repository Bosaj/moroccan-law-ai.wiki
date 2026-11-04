# Darija and the legal index

A person says "طردوني من الخدمة". The law says "فصل الأجير". Three things close that gap.

## Word map (`data/lexicon.json`, `words`)

Everyday words mapped to statutory ones: "الخدمة" to "الشغل", "راجلي" to "الزوج". A mapped word can also suggest a field of law. Words alone never vouch for a match.

## Phrase entries (`data/lexicon.json`, `entries`)

Phrases, including Arabizi such as `moul dar` and `tla9`, mapped to statutory terms and laws. Entries marked `generic`, such as "عقد" or "تعويض", appear in every field of law, so they suggest a law but cannot choose it.

## Legal index (`data/legal_index.json`)

The index at the back of a law book: 166 common questions and the articles that answer them, chosen by reading those articles. An entry fires when all its words are in the question, in any order. Tests fail if an entry points at an article that does not exist.

## Search order

1. A named article is looked up directly and returned alone.
2. Index entries come first.
3. BM25 over stemmed Arabic and French ranks the rest, helped by the maps above.
4. Results that cover too little of the question are dropped, so a recipe question gets no answer.

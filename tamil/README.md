# Tamil implementation

## Tamil consonants

(self-made after referring to multiple sources)

|Places of Articulation|Vallinam|Mellinam|Idaiyinam|Sibilants (GRANTHA)|
|:-|--|--|--|--|
|Velar|க்|ங்|\-|\-|
|Palatal|ச்|ஞ்|ய்|ஶ்|
|Retroflex|ட்|ண்|ழ் / ள்|ஷ்|
|Dental|த்|ந்|\-|\-|
|Labial|ப்|ம்|வ்|\-|
|Alveolar|ற்|ன்|ர் / ல்|ஸ்|

Refer to the verses of Pirappiyal for why I kept certain letters at certain places of articulation, especially the Idaiyinam ones.

There are three more Grantha characters taught from elementary school that we need to include: ஜ, ஹ, and க்ஷ.. They are in the extended section. 

### Variables and their meaning

- C: A binary index enumerating the consonant groups in the abugida, where the tuple (C_2, C_1, C_0) uniquely identifies a distinct consonant group.
- C_I: How many idaiyinam letters are present in this specific group (0: 00, 1: 01, 2: 10; the order is (C_I1, C_I0) here)
- C_S: Is a sibilant present in this specific group?
- D: A binary index enumerating the consonants in a single group, where the tuple (D_2, D_1, D_0) uniquely identifies a distanct consonant grapheme in a specific group.
- M: Is this consonant a mallinam?
- V: Is this consonant a vallinam?
- I: Is this consonant an idaiyinam? If so, which one? (None: 00, first/only one: 01, second one: 11)
- S: Is this consonant a sibilant?

### CoarseValidity truth table

C | C2 | C1 | C0 | C_I1 | C_I0 | C_S|
|--:|--:|--:|--:|:--|:--|:--|
|க row| 0 | 0 | 0 | 0 | 0 | 0|
|ச row| 0 | 0 | 1 | 0 | 1 | 1|
|ட row| 0 | 1 | 0 | 1 | 0 | 1|
|த row| 0 | 1 | 1 | 0 | 0 | 0|
|ப row| 1 | 0 | 0 | 0 | 1 | 0|
|ற் row| 1 | 0 | 1 | 1 | 0 | 1|

### FinePositions truth table

| D | D2 | D1 | D0 | S | I_1 | I_0 | M | V|
|--|--|--|--|--|--|--|--|--|
| ட | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1|
| ண | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0|
| ழ | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0|
| ள | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 0|
| ஷ | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0|


## Tamil vowels

|Base vowel|Contrastive Monophthong|Diphthong|
|--|--|--|
|அ|ஆ|-|
|இ|ஈ|-|
|உ|ஊ|-|
|எ|ஏ|ஐ|
|ஒ|ஓ|ஔ|

Contrastive Monophthong (Marked Monophthong) simply means the one that is marked (in contrast to being unmarked). In our case, the longer/lengthened monophthong is the marked one in all the cases, so we can safely ignore this label.

Non-vowels have been included in the extended part, viz. Aytham, Pulli, and ZWNJ.


### Variables and their meaning

- Γ: A binary index enumerating the vowel groups in the abugida, where the tuple (Γ_2, Γ_1, Γ_0) uniquely identifies a vowel group.
- V_H: Is a diphthong present in this specific vowel group?
- V_M: Is a marked monophthong present in this specific vowel group?
- S: A binary index enumerating the vowels inside a single vowel group, where the tuple (S_1, S_0) idenfies a distinct vowel grapheme in a specific vowel group.
- H: Is the vowel a diphthong?
- M: Is the vowel a contrastive/marked monophthong?

### CoarseValidity truth table

Γ|Γ_2|Γ_1|Γ_0|V_M|V_H
--|--|--|--|--|--
அ|0|0|0|1|0
இ|0|0|1|1|0
உ|0|1|0|1|0
எ|1|0|0|1|1
ஒ|1|0|1|1|1

Note that all the values of V_M are 1. Therefore, we don't consider V_M into equation.

### FinePositions truth table

S|S_1|S_0|H|M
--|--|--|--|--
எ|0|0|0|0
ஏ|0|1|0|1
ஐ|1|0|1|0






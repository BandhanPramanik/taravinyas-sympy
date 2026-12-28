# Bangla implementation

## Bangla consonants

Coming from Brahmi and Tamil, Bengali consonants are slightly tough to generalize.

There is a modifier called Nuqta that changes the pronunciation of a consonant. They are actively used in Hindi to write foreign words. It's fairly uncommon to see them in Bengali; exceptions include writing the Zee in "Zee Network" in certain adeverts (জ়ি) and [Hormuz as in "the Strait of Hormuz" (হরমুজ়).](https://www.anandabazar.com/world/us-officials-claim-iran-fired-projectile-at-cargo-ship-passing-through-strait-of-hormuz-dgtl/cid/1695627)

The only way people see them are in the form of the letters ড়, ঢ়, র, and য়. Among these, র can be safely ignored here because:

1. It can already be neatly fit inside the arrangement for the Brahmi script (image given below)
2. It is not a letter born out of Vidyasagar's reform.

<img width="597" height="369" alt="image" src="https://github.com/user-attachments/assets/1d120593-f20e-45f8-9743-2cfdc592a842" />

Source: The World's Writing Systems, the chapter on the Brahmi script by Salomon

The three remaining letters (ড়, ঢ়, য়) pose a significant headache when one tries to put them inside the consonants. Two techniques I thought of:

1. When these letters put under a separate row/group, we will have to consider every vacant space in each of the columns. That way, almost all of the places will have to be accounted for when thinking about CoarseValidity. This makes it inefficient. I personally couldn't think of some other technique that would change the column-oriented nature of CoarseValidity to something row-oriented.

2. You go for something 3D. You can think of the [elevated keyboard](https://youtu.be/BpClV2LtX0U?t=55). We add another dimension along with coarse and fine, just for those three letters. I do not know how, though.

I went with approach 2 and made ৎ a part of it too, mainly because all four of these are variants of another letter already in the varnamala grid, yet they themselves don't have a place there. Also, because these 4 were explicitly talked about in the book Varnaparichay.

Here, UA = unaspirated (অল্পপ্রাণ), UV = unvoiced (অঘোষ), A = aspirated (মহাপ্রাণ), V = voiced (ঘ‌োষ).

|Places of Articulation|UA UV|A UV|UA V|A V|Nasals|Liquids|Sibilants|
|:-|--|--|--|--|--|--|--|
|Velar|ক|খ|গ|ঘ|ঙ|\-|\-|
|Palatal|চ|ছ|জ|ঝ|ঞ|য/য়|শ|
|Retroflex|ট|ঠ|ড/ড়|ঢ/ঢ়|ণ|র|ষ|
|Dental|ত/ৎ|থ|দ|ধ|ন|ল|স|
|Labial|প|ফ|ব|ভ|ম|ব|\-|

|Extended|
|--|
|হ|
|ৎ|
|ং| 
|ঃ| 
|ঁ|


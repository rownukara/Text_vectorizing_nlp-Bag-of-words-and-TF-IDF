1️⃣ Bag of Words (BoW)
কী করে?

Text কে “bag of words” এ convert করে → মানে শব্দের সংখ্যা/appearance হিসাব করে।

Sentence বা document এর word order ignore করে।

প্রতিটি document কে vector হিসেবে দেখায়, যেখানে প্রতিটি শব্দের frequency থাকে।

উদাহরণ

Text:

“I love AI”

“AI is fun”

Vocabulary = [I, love, AI, is, fun]

BoW vectors:

Document	I	love	AI	is	fun
1	1	1	1	0	0
2	0	0	1	1	1

✅ খুব সরল, শুধু শব্দের presence/frequency.

2️⃣ TF-IDF (Term Frequency – Inverse Document Frequency)
কী করে?

BoW এর মত শব্দ frequency ব্যবহার করে, তবে important words detect করে।

সাধারণ/common words যেমন “is”, “the” weight কমে যায়।

Rare but important words বেশি weight পায়।

Formula

TF (Term Frequency) → কতবার শব্দটি document এ এসেছে

IDF (Inverse Document Frequency) →

𝐼
𝐷
𝐹
=
log
⁡
(
Total documents
Number of documents containing the word
)
IDF=log(
Number of documents containing the word
Total documents
	​

)

TF-IDF = TF × IDF

উদাহরণ

Documents:

“I love AI”

“AI is fun”

Word “AI” → দুই document এ আছে → medium weight

Word “love” → এক document এ আছে → high weight

Word “is” → common → low weight

✅ TF-IDF দিয়ে important words detect করা যায়, frequency না শুধুমাত্র।

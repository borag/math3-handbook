---
title: Yüzlükleri, onlukları ve birlikleri paylaştırın
source: content/S4-big-numbers/06-long-division/01-ldiv-share.md
source_hash: "05df1910"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S3'te birkaç sayma pulunu birkaç çocuğa birer birer paylaştırmıştınız. $36 \div 6 = 6$ gibi bölme işlemlerini de öğrenmiştiniz. Ama 936 sayma pulunu birer birer paylaştırmak uzun sürer. Onluk taban blokları daha hızlıdır: önce birer yüzlük, sonra birer onluk, sonra birer birlik paylaştırırız.

## En büyük basamaktan paylaştırın

Kim, 936'yı 6 tepsiye paylaştırıyor. En büyük basamaktan, yüzlüklerden başlıyor. @fig:s4-ldiv-share üç adımı gösteriyor.

- *Yüzlükler.* 9 yüzlük var. 6 tepsinin her biri 1 yüzlük alır ve 3 yüzlük artar. Sayılarla: $9 \div 6 = 1 \text{ kalan } 3$.
- *Çevirin ve onlukları paylaştırın.* Artan 3 yüzlük, 30 onluktur. 936'nın 3 onluğuyla birlikte 33 onluk olur. Her tepsi 5 onluk alır ve 3 onluk artar: $33 \div 6 = 5 \text{ kalan } 3$.
- *Çevirin ve birlikleri paylaştırın.* Artan 3 onluk, 30 birliktir. 936'nın 6 birliğiyle birlikte 36 birlik olur. Her tepsi 6 birlik alır ve hiçbir şey artmaz: $36 \div 6 = 6$.

Her tepside 1 yüzlük, 5 onluk ve 6 birlik vardır. Demek ki $936 \div 6 = 156$.

::: figure fig:s4-ldiv-share {fig=s4-ldiv-share width=1}
936, 6 tepsiye her seferinde bir basamak paylaştırılıyor. Artan 3 yüzlük 30 onluğa, artan 3 onluk 30 birliğe dönüşür.
:::

Her adımda çarpım tablosundan bir işlem kullandık: $6 \times 1 = 6$, $6 \times 5 = 30$ ve $6 \times 6 = 36$. 936'ya kadar giden bir 6 tablosuna ihtiyacınız yok.

::: proposition prop:ldiv-share (En büyük basamaktan paylaştırın)
Büyük bir sayıyı tek basamaklı bir sayıya bölmek için önce en büyük basamağı paylaştırın. Bir basamakta artanı bir sonraki basamağa çevirin (1 yüzlük 10 onluktur, 1 onluk 10 birliktir) ve o basamaktakilerle birlikte paylaştırın. Her tepsinin payı bölmenin sonucudur. Birliklerden sonra artan, kalandır.
:::

::: proof (Neden işe yarar)
Her çevirmede miktar aynı kalır: 1 yüzlük 10 onluktur ve 1 onluk 10 birliktir. Böylece hiçbir blok kaybetmeyiz ve hiçbir blok eklemeyiz. Bunu @fig:s4-ldiv-share içinde görürsünüz. Her adımda her tepsi aynı sayıda blok alır. Sonunda bütün tepsilerde aynı miktar vardır ve artan, her tepsiye bir tane daha vermeye yetmez.
:::

::: example ex:ldiv-168 (Yüzlükler çok az)
168'i 7 tepsiye paylaştırın. 1 yüzlük var ve 1 yüzlük 7 tepsi için çok azdır. Bu yüzden onu 10 onluğa çevirin. 6 onlukla birlikte 16 onluk olur, @fig:s4-ldiv-168 (a) içindeki gibi. Her tepsi 2 onluk alır, çünkü $7 \times 2 = 14$, ve 2 onluk artar. Bunlar 20 birliktir ve 8 birlikle birlikte 28 birlik olur. Her tepsi 4 birlik alır, çünkü $7 \times 4 = 28$. Demek ki $168 \div 7 = 24$.
:::

::: figure fig:s4-ldiv-168 {fig=s4-ldiv-168 width=1}
Bloklarla $168 \div 7$. (a) Kim 1 yüzlüğü 10 onluğa çevirir, böylece 16 onluk olur. (b) 7 tepsinin her biri 2 onluk ve 4 birlik alır.
:::

::: example ex:ldiv-757 (Sonda artan var)
757'yi 4 tepsiye paylaştırın. 7 yüzlük her tepsiye 1 yüzlük verir ve 3 yüzlük artar. Bunlar 30 onluktur ve 5 onlukla birlikte 35 onluk olur. Her tepsi 8 onluk alır, çünkü $4 \times 8 = 32$, ve 3 onluk artar. Bunlar 30 birliktir ve 7 birlikle birlikte 37 birlik olur. Her tepsi 9 birlik alır, çünkü $4 \times 9 = 36$, ve 1 birlik artar. Demek ki $757 \div 4 = 189 \text{ kalan } 1$.
:::

::: pitfall pit:ldiv-keep-the-rest (Artanı çevirin)
Eren, 936'yı 6 tepsiye paylaştırıyor. Her tepsiye 1 yüzlük veriyor. Sonra artan 3 yüzlüğü bir kenara koyuyor ve yalnızca 936'nın 3 onluğunu paylaştırıyor. Ama 3 onluk 6 tepsi için çok azdır ve cevabı çok küçük çıkar. 3 yüzlük kendiliğinden yok olmaz: onları onluklara çevirin ve diğer onluklarla birlikte paylaştırın.
:::

::: check chk:ldiv-share
1. 484'ü bloklarla 4 tepsiye paylaştırın. Her tepsi ne alır?
2. 375'i 3 tepsiye paylaştırın. Her adımda neyi çevirdiğinizi söyleyin.
3. Kim, 512'yi 4 tepsiye paylaştırıyor. Yüzlüklerden sonra 1 yüzlük artıyor. Onunla ne yapar? Her tepsinin payını bulun.
:::

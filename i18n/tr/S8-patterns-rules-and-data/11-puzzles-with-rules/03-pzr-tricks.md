---
title: Oyun neden işe yarıyor?
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/03-pzr-tricks.md
source_hash: "247423c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, Eren'e bir sayı numarası gösteriyor. “Bir sayı tut. 5 ekle. İki katını al. 4 çıkar. Yarıya böl. İlk tuttuğun sayıyı çıkar.” Sonra “Cevabın 3.” diyor. Kim haklı ve her sayıyla haklı.

7 ile deneyin: $7 + 5 = 12$, sonra 24, sonra 20, sonra 10 ve $10 - 7 = 3$. 50 ile deneyin: yine 3 bulursunuz. Ama birkaç deneme, numaranın her sayı için işe yaradığını göstermez. Bir harf bunu gösterebilir.

Gizli sayıyı bir kutuya koyun ve ona $n$ deyin (@sec:ltr-number). @fig:pzr-trick içindeki kutuyu ve birlikleri izleyin.

::: figure fig:pzr-trick {fig=s8-pzr-trick width=0.95}
Numaranın adımları. Bir kutu gizli sayı $n$'yi tutar ve bir nokta bir birliktir. Kim'in sayısı 7 de aynı adımlardan geçer.
:::

- “5 ekle” adımından sonra kutu ve 5 birlik olur: $n + 5$.
- “İki katını al” her şeyi iki katına çıkarır: 2 kutu ve 10 birlik, $2 \times n + 10$.
- “4 çıkar” adımından sonra 2 kutu ve 6 birlik kalır.
- “Yarıya böl” 1 kutu ve 3 birlik verir: $n + 3$.
- “Sayını çıkar” kutuyu çıkarır. Yalnızca 3 birlik kalır.

Kutu herhangi bir sayıyı tutabilir, bu yüzden her sayı için cevap 3'tür.

::: example ex:pzr-own (Sayınızı geri veren bir numara)
Bir sayı tutun. Onu 3 ile çarpın. 6 ekleyin. 3'e bölün. 2 çıkarın. Bir harfle: $n$, sonra $3 \times n$, sonra $3 \times n + 6$, sonra $n + 2$ ve sonra $n$. Tuttuğunuz sayıyı geri alırsınız.
:::

::: pitfall pit:pzr-few-tries (Birkaç deneme bir kuralı ispatlamaz)
Eren bir numarayı 1, 2 ve 3 ile deniyor ve her seferinde işe yarıyor. “Her zaman işe yarar.” diyor. Ama bir numara küçük sayılar için işe yarayıp başka sayılar için yanlış olabilir. Adımları bir harfle yazın: o zaman her sayı için işe yaradığını görebilirsiniz.
:::

::: check chk:pzr-tricks
1. Kim'in numarasını 12 ile deneyin. Ne buluyorsunuz?
2. Bir sayı tutun. 3 ekleyin. İki katını alın. 6 çıkarın. Yarıya bölün. Ne buluyorsunuz? Bir harfle açıklayın.
3. Kim'in numarasının bir adımını, cevap hep 4 olacak şekilde değiştirin.
:::

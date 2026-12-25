---
title: Her sayı asal sayıların çarpımıdır
source: content/S10-integers-and-rational-numbers/07-prime-factorization/index.md
source_hash: "635353f9"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Ayşe ve Eren 360 sayısını ayrı ayrı daha küçük çarpanlara ayırır. Ayşe $360 = 36 \times 10$ ile başlar. Eren $360 = 8 \times 45$ ile başlar. Hiçbir çarpan daha fazla ayrılamayana kadar her çarpanı iki daha küçük çarpana ayırmaya devam ederler. Çizdikleri iki resim, @fig:prm-opening içindeki gibi, birbirinden farklı görünür. Ama iki resmin de uçlarında aynı sayılar vardır: üç tane 2, iki tane 3 ve bir tane 5. Bu bir tesadüf mü? Üçüncü bir kişi, üçüncü bir ayırma yoluyla yine aynı sayıları bulur mu?

::: figure fig:prm-opening {fig=s10-prm-opening width=0.9}
360'ı ayırmanın iki yolu. Ayşe'nin ağacı $36 \times 10$ ile, Eren'in ağacı $8 \times 45$ ile başlar. İkisi de 2, 2, 2, 3, 3 ve 5 asal sayılarıyla biter.
:::

Cevap evettir ve bu, doğal sayıların en önemli özelliklerinden biridir. 1'den büyük her doğal sayı, asal sayıların çarpımı olarak yalnızca bir biçimde yazılabilir. Atomlar maddenin yapı taşları olduğu gibi, asal sayılar da doğal sayıların yapı taşlarıdır. Bu bölüm asal sayıları hatırlatır, bir sayının asal çarpanlarına nasıl ayrılacağını gösterir, sonucun neden her zaman aynı olduğunu açıklar ve bu sonucu bir sayının bütün bölenlerini bulmak için kullanır.

::: note {for=teachers}
Bu bölüm doğal sayılarla ilgilidir, negatif sayılarla değil. En büyük ortak bölenin ve en küçük ortak katın asal çarpanlara ayırma yoluyla elde edildiği Bölüm 8'e ve kesirlerin en sade hâle getirildiği Bölüm 9'a hazırlık yapar. “$p \times p \le n$ olan $p$ asal sayılarını deneyin” asallık testinin kısa bir gerekçesi vardır ve öğrenciler bunu görmelidir. Asal çarpanlara ayırmanın biricikliği belirtilir ve kullanılır. Bölüm bunu, asal sayılarla ilgili ispatsız verdiği tek bir özellikten yola çıkarak ispatlar. Ayrıca biricikliğin geçerli olmadığı küçük bir sayı dünyası gösterir. Böylece biricikliğin apaçık bir doğru değil, ispatlanması gereken bir özellik olduğu açıkça görülür. Yaygın hatalar 1'i asal sayı saymak, her tek sayıyı asal sayı saymak ve bir çarpan ağacını 9 ya da 15 gibi bir sayıda durdurmaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sayının asal olup olmadığına, $p \times p$ çarpımı o sayıdan büyük olmayan $p$ asal sayılarını deneyerek karar vermek;
- bir sayıyı, bir çarpan ağacıyla ya da en küçük asal sayıya tekrar tekrar bölerek asal çarpanlarına ayırmak;
- tekrarlanan asal çarpanları, $360 = 2^3 \times 3^2 \times 5$ örneğindeki gibi kuvvetlerle yazmak;
- bir sayının asal çarpanlarına ayrılmış hâlinin her çarpan ağacı için neden aynı olduğunu açıklamak ve bunun geçerli olmadığı bir sayı dünyasına örnek vermek;
- bir sayının asal çarpanlarına ayrılmış hâlinden yola çıkarak bütün bölenlerini bulmak, bölenlerini saymak ve sayının tam kare olup olmadığına karar vermek.

## Başlamadan önce

Doğal sayılarla çarpma ve bölmeyi, ayrıca önceki kitaplardan çarpan, bölen, kat, asal sayı ve bileşik sayı terimlerini bilmeniz gerekir. Bu bölümde, metin başka bir şey söylemedikçe, “sayı” doğal sayı anlamına gelir.

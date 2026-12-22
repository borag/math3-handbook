---
title: Karşı örnekler
source: content/F1-proofs/03-proofs/06-counterexamples.md
source_hash: "a765f497"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir arkadaşınız şöyle diyor: “Her tek sayı asaldır.” Siz de “Peki 9?” diye cevap veriyorsunuz. Cevabınız konuyu çözer. 9 sayısı tek sayıdır ve $9 = 3 \cdot 3$ asal değildir. Bu türden tek bir nesne, “her” içeren bir önermenin yanlış olduğunu göstermeye yeter.

Bunun nedeni @sec:negating-quantifiers kısmındaki yer değiştirme kuralıdır. $\forall x \, P(x)$ önermesinin değillemesi $\exists x \, \neg P(x)$ olur. “Vardır” içeren bir önermeyi ispatlamak için bir tanık verirsiniz. Bu yüzden $\forall x \, P(x)$ önermesini çürütmek için, $P(a)$ yanlış olan bir $a$ nesnesi vermeniz yeter. Böyle bir nesneye karşı örnek denir.

“Her $x$ için, $P(x)$ ise $Q(x)$” biçimindeki bir önermenin değillemesi, “$P(x)$ doğru ve $Q(x)$ yanlış olan bir $x$ vardır” biçimindedir. Bu yüzden bir karşı örnek, hipotezi sağlamalı ve hükmü sağlamamalıdır. “Her tek sayı asaldır” için 9 sayısı tek sayıdır ve asal değildir. 4 sayısı bir karşı örnek değildir: asal değildir ama tek de değildir.

::: example ex:pf-simple-counterexamples (Üç yanlış iddia)
1. “Her $x$ gerçek sayısı için $x^2 \ge x$.” Yanlış: $x = \frac12$ için $x^2 = \frac14 < \frac12$ bulunur.
2. “$mn$ çift ise $m$ ve $n$ çifttir.” Yanlış: $m = 2$ ve $n = 3$ için $mn = 6$ çifttir ama 3 tek sayıdır.
3. “Her $a$ ve $b$ gerçek sayısı için $\sqrt{a^2 + b^2} = a + b$.” Yanlış: $a = 3$ ve $b = 4$ için $\sqrt{25} = 5 \ne 7$ bulunur.
:::

## Kırk kez işleyen bir formül

$n = 0, 1, 2, \dots$ için $n^2 + n + 41$ sayılarına bakın:
$$ 41, \; 43, \; 47, \; 53, \; 61, \; 71, \; 83, \; 97, \; 113, \; 131, \dots $$
Hepsi asaldır. Formül, 39'a kadar her $n$ için asal sayılar vermeye devam eder. @fig:pf-euler içindeki resim değerlerin grafiğini gösterir. Üst üste kırk başarıdan sonra, $n^2 + n + 41$ sayısının her $n$ doğal sayısı için asal olduğunu söylemek cazip gelir.

::: figure fig:pf-euler {fig=f1-euler-polynomial width=0.9}
$n$ sayısı 0'dan 40'a giderken $n^2 + n + 41$ değerleri. İlk kırk değer asaldır. Sonuncusu, yani $n = 40$ için değer, $1681 = 41 \cdot 41$ olur.
:::

::: example ex:pf-euler-fails (Formül 40'ta bozulur)
İddia: her $n$ doğal sayısı için $n^2 + n + 41$ sayısı asaldır. Bu iddia yanlıştır.

$n = 40$ için $40^2 + 40 + 41 = 40 \cdot 41 + 41 = 41 \cdot 41$ bulunur. Yani $n = 40$ bir karşı örnektir. Bir karşı örneği hesap yapmadan da görebilirsiniz: $n = 41$ için üç terimin her biri 41'in katıdır, dolayısıyla toplam $41 \cdot 43$ olur.
:::

Bu örnek, bölümün açılışına dair bir uyarıdır. Kırk kontrol iddiayı ispatlamadı ve bir milyon kontrol de bütün sayılar hakkındaki bir iddiayı ispatlamaz. Kontroller bir karşı örnek bulabilir ve bir tahmin verebilir. Sonsuz sayıda nesne hakkındaki bir tahmini yalnızca bir ispat doğrulayabilir.

## Karşı örnek nasıl aranır

Bir iddianın doğru olup olmadığını bilmiyorsanız, bir karşı örneği ve bir ispatı aynı anda arayın. Birinde başarısız olan her deneme size ötekini öğretir. Önce bakılacak yerler şunlardır:

1. küçük sayılar: 0, 1, 2 ve $-1$;
2. özel türden sayılar: 0 ile 1 arasındaki kesirler, negatif sayılar, kareler ve asallar;
3. hipotezin sınırı: iddia $x > 0$ diyorsa, 0'a yakın bir $x$ deneyin.

::: pitfall pit:pf-counterexample-check (İki parçayı da kontrol edin)
“Her $x$ için, $P(x)$ ise $Q(x)$” önermesine bir karşı örnek, $P(x)$'i doğru ve $Q(x)$'i yanlış yapmalıdır. Hipotezi sağlamayan bir nesne size hiçbir şey söylemez. Ayrıca iddianın sağlandığı bir örnek iddiayı ispatlamaz: tek bir örnek bir “her” önermesini çürütebilir ama ispatlayamaz.
:::

“Vardır” içeren bir önermeyi çürütmek için tek bir nesne yetmez. $\exists x \, P(x)$ önermesinin değillemesi $\forall x \, \neg P(x)$ olur, bu yüzden her $x$ için $P(x)$'in yanlış olduğunu olağan türden bir ispatla göstermelisiniz.

::: check chk:pf-counterexamples
1. “Her $a$ ve $b$ gerçek sayısı için, $a^2 = b^2$ ise $a = b$” önermesine bir karşı örnek verin.
2. 4 sayısı, “$n$ asal ise $n$ tek sayıdır” önermesine bir karşı örnek midir? Bir karşı örnek bulun.
3. “$n^2 + n + 41$ sayısının asal olmadığı bir $n$ doğal sayısı vardır” önermesi doğru mu? Bunu nasıl ispatlarsınız?
:::

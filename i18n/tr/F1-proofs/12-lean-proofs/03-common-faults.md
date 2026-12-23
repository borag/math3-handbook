---
title: Sık görülen hatalar
source: content/F1-proofs/12-lean-proofs/03-common-faults.md
source_hash: "6815ea4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yanlış ispatların çoğu birkaç yoldan biriyle çöker. Bu kısım bunlardan beşini, her biri kısa bir örnekle, sıralıyor. Bu hataları önce başkalarının ispatlarında, sonra kendi taslaklarınızda görmeyi öğrenin. @fig:fault-gallery beş hatayı yan yana gösteriyor, her birinde ispatı bozan adım işaretli.

::: figure fig:fault-gallery {fig=f1-fault-gallery width=1.0}
Her kutuda bir tane olmak üzere beş yanlış ispat ve hatalı adımın işareti. (a) İspat iddiadan başlar. (b) Bir durum eksiktir. (c) İki niceleyicinin yeri değişmiştir. (d) İki taraf, 0 olan bir sayıya bölünür. (e) İspat, ispatladığı iddiayı kullanır.
:::

## Karşıtı ispatlamak

“$P$ ise $Q$” önermesini ispatlamak için $P$'den başlar ve $Q$'ya ulaşırsınız. Sık görülen bir hata $Q$'dan başlayıp $P$'ye ulaşır veya iddiadan başlayıp doğru bir şeye ulaşır.

::: pitfall pit:lp-converse (İddiadan başlamak)
İddia: $a, b \geq 0$ olan bütün gerçek sayılar için $\frac{a + b}{2} \geq \sqrt{ab}$. Yanlış bir ispat: “$\frac{a + b}{2} \geq \sqrt{ab}$, o hâlde $(a + b)^2 \geq 4ab$, o hâlde $a^2 - 2ab + b^2 \geq 0$, o hâlde $(a - b)^2 \geq 0$ ve bu doğrudur.” Bu, “iddia doğruysa $(a - b)^2 \geq 0$ olur” önermesini ispatlar. Doğru bir sonuç, varsayım hakkında hiçbir şey söylemez: yanlış $-1 = 1$ iddiasının karesini alınca doğru olan $1 = 1$ çıkar. Burada her adım tersine çevrilebilir, bu yüzden doğru bir ispat vardır. Bu ispat $(a - b)^2 \geq 0$ ile başlar ve zincirde yukarı çıkar, son adımda karekök almak için $a + b \geq 0$ koşulunu kullanır. İspatı bu sırayla yazın.
:::

## Eksik bir durum

Durumlara ayırarak ispat bütün durumları kapsamalıdır. Hata çoğu zaman yazarın aklına gelmeyen bir durumdur: sıfır, negatif bir sayı, 2 asal sayısı, boş bir küme.

::: pitfall pit:lp-missing-case (Unutulan bir durum)
İddia: $x < y$ ise $x^2 < y^2$. Yanlış bir ispat: “$x < y$ eşitsizliğini $x$ ile ve $y$ ile çarpın, böylece $x^2 < xy < y^2$ olur.” Negatif bir sayıyla çarpmak eşitsizliğin yönünü değiştirir, bu yüzden bu adım $x > 0$ ve $y > 0$ ister. Aslında iddia yanlıştır: $-3 < 1$ ama $9 > 1$. Eksik durum bir karşı örnek buldu. Bir eşitsizliği her çarptığınızda veya böldüğünüzde işareti sorun.
:::

## Yanlış sıradaki niceleyiciler

Bölüm 2, $\forall x \, \exists y$ ile $\exists y \, \forall x$ ifadelerinin farklı şeyler söylediğini gösterdi. Her $x$ için bir $y$ bulan bir ispat birincisini ispatlamıştır. İkincisini ispatlamış olmaz, çünkü bulduğu $y$, $x$'e bağlıdır.

::: pitfall pit:lp-quantifier-order (Değişkene bağlı bir seçim)
İddia: öyle bir $m$ doğal sayısı vardır ki bütün $n$ için $m > n$ olur. Yanlış bir ispat: “$n \in \mathbb{N}$ olsun ve $m = n + 1$ alalım. O zaman $m > n$.” Bu, $\forall n \, \exists m \; m > n$ önermesini ispatlar. İddia ise $\exists m \, \forall n \; m > n$ önermesidir ve yanlıştır: $n = m$ bir karşı örnektir. İddianın bütün değerler için tek seferde var olduğunu söylediği bir nesnenin seçiminden önce gelen “her ... için” sözlerine dikkat edin.
:::

## Sıfıra bölme

Bir sayıya bölmek yalnızca o sayı sıfır olmadığında serbesttir. Bir çarpanı sadeleştirmek, kılık değiştirmiş bir bölmedir.

::: pitfall pit:lp-divide-zero (0 olan bir çarpanı sadeleştirmek)
$a = b$ olsun. O zaman $a^2 = ab$, yani $a^2 - b^2 = ab - b^2$, yani $(a + b)(a - b) = b(a - b)$. $a - b$'yi sadeleştirirsek $a + b = b$ olur, yani $2b = b$ ve $b = 1$ için $2 = 1$. Bu sadeleştirme $a - b = 0$ ifadesine böler. Aynı hata “$x^2 = 4x$, o hâlde $x = 4$” sözünde de gizlidir ve $x = 0$ çözümünü kaybettirir. Sadeleştirmeden önce çarpanın 0 olmadığını ispatlayın veya “çarpan 0'dır” ve “çarpan 0 değildir” durumlarına ayırın.
:::

## Döngüsel akıl yürütme

Bir ispat, ispatladığı iddiayı veya iddiadan çıkarılan bir olguyu kullanamaz. Döngü kısa olduğunda hata kolay görülür, uzun olduğunda zor görülür.

::: pitfall pit:lp-circular (İddiayı kullanmak)
@prop:nat-add-comm ispatında $n = 0$ adımı $m + 0 = 0 + m$ eşitliğini ister. Yanlış bir ispat “toplama değişmeli olduğundan $0 + m = m + 0$” der. Bu, iddianın kendisidir. Doğru ispat, değişme özelliği olmadan, kendi tümevarımıyla önce ispatlanan @lem:nq-add-left sonucunu kullanır. Bir tümevarımda aynı hata, $k$'dan $k + 1$'e geçen adım yalnızca $k$ için değil, $k + 1$ için de iddiayı kullandığında ortaya çıkar.
:::

## Örnekle ispat

Listede olmasa da adını koymaya değecek kadar sık görülen bir hata daha var. Bir iddiayı bazı değerler için kontrol etmek, onu hepsi için ispatlamaz. $n^2 + n + 41$ sayısı $n = 0, 1, \dots, 39$ için asaldır, $n = 40$ için asal değildir (@ex:pf-euler-fails). Örnekler bir iddiayı test eder ve karşı örnek bulmanın en iyi yoludur. Yalnızca sonlu sayıda nesne hakkındaki iddiaları, hepsi kontrol edildiğinde ispatlarlar. Lean'in `decide` taktiği böyle kontroller yapar, @sec:paper-to-lean bunu gösterir.

::: check chk:lp-faults
1. Bu ispatta hangi hata var? “İddia: $n^2$ çift ise $n$ çifttir. İspat: $n$ çift ise $n = 2k$ ve $n^2 = 4k^2$ çifttir.”
2. Eksik durumu bulun: “Her $p$ asalı tek sayıdır, çünkü 2, çift bir $2k$ sayısının bir bölenidir.”
3. “$\forall \varepsilon > 0 \; \exists \delta > 0 \; \delta < \varepsilon$” doğru mu? “$\exists \delta > 0 \; \forall \varepsilon > 0 \; \delta < \varepsilon$” doğru mu?
:::

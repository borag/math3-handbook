---
title: İpler ve iğneler
source: content/C7-combinatorial-optimization/03-paths-trees/01-spst-opening.md
source_hash: "c7961f73"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ağı asmak

@sec:gopt-opening kısmındaki on iki yollu haritayı alın. İp ağını bağlayın, A düğümünü bir iğneyle sabitleyin ve geri kalan her şeyi aşağı bırakın. Her düğüm A'nın ne kadar altında asılı durur? Okumaya devam etmeden önce D'yi deneyin.

Bir düğüm, bir ip onu tutana kadar düşer. B düğümü AB ipine asılıdır ve derinliği 5'tir. D düğümü CD, DE ya da DG ipine asılı olabilirdi. Onu CD ipi $6 + 5 = 11$ derinliğinde tutar, öbürleri gevşektir. Bütün derinlikler şöyledir.

| düğüm | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A'dan asılıyken derinlik | 0 | 5 | 6 | 11 | 9 | 11 | 15 | 5 |

Bunlar haritada A'ya olan uzaklıklardır. Bunun iki nedeni vardır, her eşitsizlik için bir tane.

*Hiçbir düğüm uzaklığından daha derinde değildir.* A'dan bir $v$ düğümüne giden herhangi bir rota alın. Rotadaki her ip, en çok kendi uzunluğu kadar bir derinlik farkını kapatır. Demek ki $v$'nin derinliği en çok rotanın uzunluğudur.

*Hiçbir düğüm uzaklığından daha yukarıda değildir.* Serbestçe asılı duran bir $v$ düğümünün, dümdüz yukarıya, daha yüksekteki bir düğüme giden gergin bir ipi vardır. Oradan başka bir gergin ip yukarı gider ve A iğnesine varana kadar böyle sürer. Bu, A'dan $v$'ye giden bir rotadır ve uzunluğu tam olarak $v$'nin derinliğidir.

İkinci akıl yürütme, her düğüme giden bir en kısa rotayı da bulur: gergin ipleri yukarı doğru izleyin. G'den D ve C üzerinden A'ya tırmanırız.

## İki düğümü birbirinden uzaklaştırmak

Şimdi yalnızca A'dan G'ye giden rotayı istiyoruz. Yer çekimini unutun ve her $v$ düğümüne bir $\pi(v)$ sayısı, yani derinliğini verin. Bu sayılar için ne doğru olmalıdır? $u$ ile $v$ arasındaki $\ell_{uv}$ uzunluğundaki ip en çok şu farka izin verir:
$$ \lvert \pi(u) - \pi(v) \rvert \le \ell_{uv} \quad \text{her yol için: } uv . $$ {#eq:spst-strings}

Bu özelliği taşıyan hangi sayıları alırsak alalım, A'dan G'ye giden her rotanın uzunluğu en az $\pi(G) - \pi(A)$'dır. Bunu A, B, E, D, G rotası için görmek üzere dört farkı toplayın:
$$ \pi(G) - \pi(A) = (\pi(B) - \pi(A)) + (\pi(E) - \pi(B)) + (\pi(D) - \pi(E)) + (\pi(G) - \pi(D)) \le 5 + 4 + 4 + 4 = 17 . $$
A, C, D, G rotası $6 + 5 + 4 = 15$ sınırını verir. Demek ki hiç kimse A ile G'yi birbirinden 15'ten fazla uzaklaştıramaz. Yukarıdaki tabloda $\pi(G) - \pi(A) = 15$'tir. Bir rota ile bir derinlik listesi aynı sayıyı verir, dolayısıyla ikisi de kendi türünün en iyisidir.

Bu, birincisinin yanında duran ikinci bir problemdir. Birincisi en kısa rotayı sorar. İkincisi, @eq:spst-strings koşulu altında en büyük $\pi(G) - \pi(A)$ farkını sorar. *İkinci problemin her çözümü, birincisi için bir ispattır.* Programınıza güvenmeyen bir arkadaşınıza yalnızca sekiz sayı gerekir. O, on iki eşitsizliği ve bir çıkarmayı kontrol eder.

## Birçok derinlik listesi

Liste tek değildir. A ile G arasındaki fark 15 ise gergin A, C, D, G rotasındaki düğümlerin hiç serbestliği yoktur. Öbürlerinin vardır. Aşağıda, hepsi 15 sayısını ispatlayan üç liste var.

| düğüm | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| en derin | 0 | 5 | 6 | 11 | 9 | 11 | 15 | 5 |
| en yüksek | 0 | 3 | 6 | 11 | 7 | 9 | 15 | 3 |
| orta | 0 | 4 | 6 | 11 | 8 | 10 | 15 | 4 |

Birinci listede A'ya olan uzaklıklar vardır. İkinci listede bir düğümün derinliği, 15 eksi düğümün G'ye uzaklığıdır. Bunlar @fig:spst-opening içindeki iki resimdir. Üçüncü liste, öbür ikisinin ortalamasıdır. @eq:spst-strings koşulunu sağlayan iki listenin ortalaması da @eq:spst-strings koşulunu sağlar, çünkü eşitsizlikler doğrusaldır.

Birinci listede CF ipi gergindir, ikincisinde gevşektir. Gergin bir ip, ancak ondan iki uca doğru da gergin iplerle devam edebiliyorsak bir en kısa rotanın üzerindedir. Rota A'dan G'ye kadar gergin olmalıdır. @fig:spst-opening içindeki soldaki resimde A, B, E rotası gergindir ve sonra kesilir, çünkü DE ipi gevşektir.

::: pitfall pit:spst-loose-way (Bir yerde gergin olmak yetmez)
Gergin bir ip, A'dan G'ye giden bir en kısa rotanın üzerinde olmak zorunda değildir. Kesin bilgiyi gevşek ipler verir. Bir derinlik listesi en iyi sayıyı ispatlıyorsa ve bir ip bu listede gevşekse, hiçbir en kısa rota bu ipi kullanmaz.
:::

Haritadaki yolları iki yönde de kullanabilirsiniz. $u$'dan $v$'ye giden tek yönlü bir yol için yalnızca bir eşitsizlik kalır: $\pi(v) - \pi(u) \le \ell_{uv}$. Yol, $v$'den $u$'ya giden rotalar hakkında hiçbir şey söylemez. Bunun bir ipi yoktur. Ama farkların toplamıyla yapılan akıl yürütme yine işler, negatif uzunluklar için bile. Sonraki kısım oraya gider.

::: check chk:spst-opening
1. CD yolu uzuyor ve artık 7 km. G, A'nın ne kadar altında asılı durur? A'dan G'ye giden kaç en kısa rota vardır?
2. Biri size haritanın A'dan H'ye kadar olan düğümleri için $\pi = (0, 4, 5, 9, 8, 10, 13, 4)$ listesini veriyor. Bu listeye izin var mı? Liste neyi ispatlar?
3. Ağın bütün ipleri yarı uzunluğuna kesiliyor. Derinliklere ve gergin iplere ne olur?
:::

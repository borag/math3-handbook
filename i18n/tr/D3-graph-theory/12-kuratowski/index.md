---
title: Kuratowski teoremi
source: content/D3-graph-theory/12-kuratowski/index.md
source_hash: "3232665d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı çizgeler düzlemde kesişmeden çizilebilir, bazıları çizilemez. Kesişmeleri olan bir çizim soruyu çözmez, çünkü daha iyi bir çizim olabilir. @fig:kur-opening içindeki resim küpü iki kez gösteriyor: önce kesişmelerle, sonra kesişmesiz. $K_{3,3}$ çizgesinin her çiziminde bir kesişme vardır ve D1 bunu Euler formülüyle ispatladı.

::: figure fig:kur-opening {fig=d3-kur-opening width=1.0}
(a) $Q_3$ küpü, perspektiften görülen bir kutu olarak çizilmiş: ayrıtlarından ikisi başka iki ayrıtı keser. (b) Aynı çizge, bir karenin içinde bir kare olarak, kesişmesiz çizilmiş. (c) $K_{3,3}$ çizgesi, halka içine alınmış tek bir kesişmeyle. $K_{3,3}$ çizgesinin hiçbir çizimi bütün kesişmelerden kaçınamaz.
:::

1930'da K. Kuratowski tam cevabı buldu [@kuratowski1930]. Bir çizge, ancak ve ancak $K_5$'in hiçbir altbölüntüsünü ve $K_{3,3}$'ün hiçbir altbölüntüsünü içermiyorsa kesişmesiz çizilebilir. D1 bu teoremi ispatsız verdi. Bu bölüm onu ispatlar ve ispatı daha fazlası için kullanır: düz ayrıtlı ve dışbükey yüzlü bir çizim, bir algoritma olan bir düzlemsellik testi ve haritaların boyamaları.

Dört renk teoremi, her düzlemsel çizgenin dört renkle bir boyaması olduğunu söyler. İspatları bilgisayar kullanır ve 2005'te G. Gonthier eksiksiz bir ispatı bir ispat asistanıyla kontrol etti [@gonthier2008]. Bölüm bu biçimsel ispatla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir düzlem çizgesinin dualiyle ve düzlem üçgenlemeleriyle çalışmak;
- bir çizgede $K_5$ ve $K_{3,3}$ çizgelerinin altbölüntülerini ve minörlerini bulmak ve bir türü diğerine dönüştürmek;
- Kuratowski teoremini ve onun Wagner biçimini ispatlamak;
- 3-bağlantılı bir düzlemsel çizgeyi Tutte yöntemiyle düz ayrıtlı ve dışbükey yüzlü çizmek;
- bir çizgenin düzlemsel olup olmadığını test etmek ve cevap olarak bir çizim ya da $K_5$ veya $K_{3,3}$ çizgesinin bir altbölüntüsünü vermek;
- dört renk teoreminin yük boşaltma yöntemini açıklamak;
- bir döndürme sisteminin yüzlerini ve cinsini bulmak ve yüzeylerdeki boyamalar için Heawood sınırını ispatlamak.

## Ön koşullar

D1'den [[plane-graph|düzlem çizgeleri]] ve [[planar-graph|düzlemsel çizgeler]] (@def:plane-graph), [[face-of-plane-graph|yüzler]] (@def:face) ve çokgenler için Jordan eğri teoremi (@thm:col-jordan) gerekir. Ayrıca Euler formülü (@thm:euler-formula), ayrıt sayısı sınırı (@prop:planar-edge-bound) ve [[kempe-chain|Kempe zincirleriyle]] beş renk teoremi (@thm:five-color) gerekir. Bu ciltten 3-bağlantılı çizgeler (@def:kcon-k-connected), Thomassen lemmasıyla daraltmalar (@def:kcon-contraction, @thm:kcon-contractible-edge), kulak ayrışımları (@def:kcon-ear-decomposition), kritik çizgeler (@thm:vcol-critical-degree) ve Tait teoremi (@thm:ecol-tait) gerekir. Kısım 4, @eq:gmx-laplacian-form ile verilen Laplace kuadratik formunu kullanır.

Başka türlü söylemedikçe bütün çizgeler sonlu ve basittir. $K_5$ ve $K_{3,3}$ çizgelerine [Kuratowski çizgeleri]{.idx} denir.

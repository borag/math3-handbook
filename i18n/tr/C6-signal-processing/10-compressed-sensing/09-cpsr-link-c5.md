---
title: "İzdüşümler ve boşlukları olan tablolar"
source: content/C6-signal-processing/10-compressed-sensing/09-cpsr-link-c5.md
source_hash: "ede94fc5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

C5'teki iki veri bilimi yöntemi aynı fikirleri kullanır.

## Rastgele izdüşümler ve matris tamamlama {#sec:cpsr-c5-link link=C5}

*Rastgele izdüşümler.* Johnson ve Lindenstrauss'un lemması (@thm:jll-lemma) $\mathbb{R}^d$'nin $n$ noktasını rastgele bir matrisle küçük boyutlu bir uzaya gönderir ve bütün uzaklıkları bir $1 \pm \varepsilon$ çarpanı farkıyla korur. İspatı, orada bir ki-kare değişkeni için yazılmış olan (@thm:jll-chi-squared) @lem:cpsr-concentration lemmasının kuyruk sınırını, sonra da nokta çiftleri üzerinden birleşim sınırını kullanır. Orada vektörler, noktaların sonlu sayıdaki farklarıdır. Burada sonsuz çokluktaki seyrek vektörlerdir, dolayısıyla üçüncü bir araç olarak bir ağa ihtiyacımız vardır. C5'te tek bir alt uzay için aynı ağ akıl yürütmesi, $\frac{24}{\varepsilon^2} (d \log 9 + \log \frac2\delta)$ satırla, @thm:jll-subspace teoremindedir. @thm:cpsr-gaussian bu sınırın $\binom Ns$ alt uzay için birden olan hâlidir. Alt uzayların sayısının logaritması, yeni $s \log \frac{eN}{s}$ terimidir. Rastgele işaretler iki yerde de işler (@prop:jll-signs).

*Matris tamamlama.* Bir puan tablosunun birçok boşluğu vardır ve onları doldurmak isteriz. Tam tablo düşük ranklı bir $M$ matrisiyse, seyrek bir vektör gibi, serbestlik derecesi azdır. $M$'nin tekil değerleri seyrek bir vektör oluşturur ve sıfırdan farklı olanların sayısı ranktır. Tekil değerlerin toplamı olan [[nuclear-norm|nükleer norm]] (@def:mcp-nuclear) 1-normunun yerini alır. Geri kazanma problemi, bilinen elemanlarla uyuşan, nükleer normu en küçük olan matrisi bulmaktır.

| | Seyrek vektörler | Düşük ranklı matrisler |
| --- | --- | --- |
| küçük olan | $\lVert x \rVert_0$ | $\operatorname{rank} M$ |
| dışbükey problem | en küçük $\lVert z \rVert_1$ | en küçük $\lVert Z \rVert_*$ |
| veriler | $m$ rastgele çarpım | $m$ rastgele eleman |
| ters gidebilecek olan | sıfır uzayındaki seyrek vektörler | tek bir büyük elemanı olan matrisler |
| verilerin sayısı | $C k \log \frac Nk$ | $C r (n_1 + n_2) \log^2 n_2$ |

Bir fark önemlidir. Bir matrisin elemanları rastgele karışımlar değildir. Tek bir $1$'i olan matrisin rankı $1$'dir ve o elemanı görene kadar matris hakkında hiçbir şey öğrenmeyiz (@prop:mcp-unrecoverable). Demek ki ölçümlerin, düşük ranklı bütün matrisler için bir kısıtlı izometri özelliği yoktur. C5'in teoremi (@thm:mcp-recovery) $M$ üzerinde ek bir koşulu, eşevresizliği (@def:mcp-incoherence), gerektirir. Aynı şey vektörler için de olur: $x$'in tek tek elemanlarını ölçersek seyrek bir $x$'i yalnızca şansla buluruz. Tarayıcının şanslı olmasının nedeni budur. Fourier katsayılarını ölçer ve bunların her biri resmin bütün noktalarının bir karışımıdır.

::: check chk:cpsr-link-c5
1. Johnson ve Lindenstrauss'un lemması $n$ nokta için kaç farkı denetler?
2. Rankı $r$ olan bir $n \times n$ matrisin serbestlik derecesi $r(2n - r)$'dir. $n = 1000$ ve $r = 5$ için bu sayıyı elemanların sayısıyla karşılaştırın.
3. Fourier katsayılarını ölçtüğümüzde, tek bir $1$'i olan matrisin rolünü hangi vektör oynar?
:::

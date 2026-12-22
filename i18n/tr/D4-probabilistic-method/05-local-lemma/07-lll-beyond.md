---
title: "Yerel lemmanın ötesi"
source: content/D4-probabilistic-method/05-local-lemma/07-lll-beyond.md
source_hash: "fdaa03e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bölümden yola çıkan üç yönü anlatır: rastgele permütasyonlar, ayrıtların liste boyamaları ve yöntemin sınırları.

## Latin transversaller

$M$, $n \times n$ boyutunda bir eleman tablosu olsun. $M$'nin bir Latin transversali, her satırda bir ve her sütunda bir tane olmak üzere, $n$ farklı elemanı olan $n$ hücrelik bir kümedir. Böyle bir küme, $[n]$'nin bir $\pi$ permütasyonu için $(i, \pi(i))$ hücrelerinin kümesidir.

::: remark rem:lll-latin (Erdős ve Spencer)
$M$'nin hiçbir elemanı $(n - 1)/(4e)$'den çok kez geçmiyorsa $M$'nin bir Latin transversali vardır [@erdosspencer1991].
:::

İspat $\pi$'yi $n!$ permütasyon arasında düzgün dağılımla alır. $i \ne i'$, $j \ne j'$ olan ve elemanları aynı olan iki $(i, j)$ ve $(i', j')$ hücresi için $A$, $\pi(i) = j$ ve $\pi(i') = j'$ olması olayı olsun. O zaman $\mathbb{P}(A) = 1/(n(n - 1))$ olur ve böyle hiçbir olay gerçekleşmediğinde $\pi$ bir Latin transversal verir. Bu türden bir olay, kendinden uzaktaki olaylardan bağımsız değildir, çünkü bir permütasyon bütün satırları birbirine bağlar. Bu yüzden ispat @prop:lll-lopsided önermesini kullanır. $A$'yı, hücreleri $i, i'$ satırlarından ya da $j, j'$ sütunlarından biriyle kesişen her olayla birleştirin. Erdős ve Spencer, @prop:lll-lopsided önermesinin varsayımını bu çizge için, transpozisyonlarla yapılan bir sayma argümanıyla ispatladı.

Her eleman en çok $k$ kez geçsin. $A$'nın iki satırı ve iki sütunu en çok $4n$ hücre içerir ve bu hücrelerin her biri en çok $k - 1$ başka hücreyle bir olay oluşturur. Demek ki her olayın en çok $d = 4n(k - 1)$ komşusu vardır. @prop:lll-lopsided önermesinin, @cor:lll-symmetric sonucunun ispatındaki gibi $x = 1/(d + 1)$ ağırlıklarıyla elde edilen simetrik biçimi, $e \, (d + 1)/(n(n - 1)) \le 1$ olmasını ister. $k \le (n - 1)/(4e)$ olduğunda bu sağlanır, çünkü o zaman $d + 1 \le 4nk \le n(n - 1)/e$ olur. Örneğin her eleman en çok iki kez geçiyorsa $n \ge 23$ yeterlidir, çünkü $(23 - 1)/(4e) \approx 2.02$'dir.

## Ayrıtların liste boyamaları

D3, $\operatorname{ch}'(G)$ liste kromatik indeksini tanımladı (@def:lcol-list-chromatic-index) ve $\operatorname{ch}'(G) = \chi'(G)$ liste boyama sanısını ifade etti (@rem:lcol-list-conjecture). Galvin bunu iki parçalı çizgeler için ispatladı (@thm:lcol-galvin). J. Kahn 1996'da asimptotik bir biçimi ispatladı: en büyük derecesi $\Delta$ olan basit bir $G$ çizgesi için
$$ \operatorname{ch}'(G) \le (1 + o(1)) \, \Delta \quad \text{şu limitte: } \Delta \to \infty . $$
İspat ayrıtları birçok turda boyar. Her turda boyanmamış her ayrıt, listesinden rastgele bir renk alır ve yerel lemma, bütün listelerin uzun ve bütün derecelerin dengeli kaldığı bir sonuç bulunduğunu gösterir. Molloy ve Reed'in kitabı bu yarı rastgele boyama yöntemini tam olarak verir [@molloy2002].

## Yöntemin sınırları

Yerel lemma iyi bir noktanın var olduğunu ispatlar ve değişkenler ortamında @thm:lll-moser-tardos böyle bir nokta bulur. Yukarıdaki permütasyon örneğinde olduğu gibi, lemmanın kendisi değişken gerektirmez. Bu bölümün sınırları $e \, p \, (d + 1) \le 1$ biçimindedir ve @rem:lll-shearer, genel olaylar ve büyük $d$ için $e$ sabitinin küçültülemeyeceğini gösterir, çünkü $(d - 1)^{d - 1}/d^d$, $1/(ed)$'ye yakındır. Belirli bir problem için daha iyi sonuçlar, daha çok yapıdan gelir. $R(3, k)$ için üçgensiz süreç [@bohman2009] ve Kim'in yarı rastgele yöntemi [@kim1995], doğru $k^2/\ln k$ mertebesini verir; bu, @prop:lll-r3k önermesinin verdiği mertebenin $\ln k$ katıdır.

Lemma $\mathbb{P}\big( \bigcap_i A_i^c \big)$ için yalnızca, çoğu zaman üstel olarak küçük olan bir alt sınır verir. Bölüm 9, özel türden olaylar için bu olasılığa bir üst sınır veren Janson eşitsizliğini ispatlar. Bölüm 8, artan olaylar için, bağımlılıklar üzerinde hiçbir koşul olmadan $\prod_i \mathbb{P}(A_i^c)$ alt sınırını veren Harris korelasyon eşitsizliğini ispatlar.

::: check chk:lll-beyond
1. @rem:lll-latin açıklamasının ispatında @thm:lll-general neden yeterli değildir?
2. $100 \times 100$ boyutunda bir tablonun her elemanı en çok 9 kez geçer. @rem:lll-latin gereğince tablonun bir Latin transversali var mıdır?
3. @thm:lll-moser-tardos neden burada verilen biçimiyle rastgele permütasyonlara uygulanmaz?
:::

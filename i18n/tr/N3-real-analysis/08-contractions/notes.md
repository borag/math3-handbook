---
title: Notlar
source: content/N3-real-analysis/08-contractions/notes.md
source_hash: "92b52ca8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümün yöntemi, teoreminden daha eskidir. Carl Gustav Jacob Jacobi, 1845'te en küçük kareler yönteminin normal denklemlerini yineleme ile çözdü. Önce bir dönme ile köşegeni büyüttü, sonra her denklemi köşegen bilinmeyeni için sırayla çözdü [@jacobi1845]. Bu, @sec:cmap-linear içindeki yinelemedir. Émile Picard, 1890'da diferansiyel denklemlerin çözümlerinin var olduğunu ispatlamak için ardışık yaklaşımları kullandı [@picard1890]. Ernst Lindelöf, 1894'te yinelemelerin Picard'ın bulduğundan daha uzun bir aralıkta yakınsadığını gösterdi [@lindelof1894]. Ivar Fredholm, 1903'te ikinci tür integral denklemlerini, sonlu doğrusal denklem sistemlerinin determinantlarının limitleriyle çözdü [@fredholm1903]. Onun yöntemi, özdeğer olmayan her $\lambda$ için işe yarar. @sec:cmap-integral-equations içindeki yineleme ise $|\lambda|$ sayısının küçük olmasını ister.

Stefan Banach, büzülme ilkesini 1922 tarihli tezinde, tam normlu uzaylar için Teorem 6 olarak ifade etti ve onu integral denklemlerine uyguladı [@banach1922]. İspat yalnızca metriği ister. Renato Caccioppoli, 1930'da Banach'tan bağımsız olarak tam metrik uzaylar için biçimini buldu [@caccioppoli1930]. Birçok yazar bu sonuca Banach ve Caccioppoli teoremi der. Jacek Jachymski, Izabela Jóźwik ve Małgorzata Terepeta, teoremin yüzüncü yılı için yazdıkları derlemede bu hikâyeyi anlatır [@jachymski2024]. Adam Bielecki, @def:cmap-weighted-norm içindeki ağırlıklı normu 1956'da getirdi. Bu normla Picard operatörü bütün aralıkta bir büzülme dönüşümü olur [@bielecki1956]. Thomas Grönwall, @sec:cmap-parameters içindeki eşitsizliğini 1919'da, çözümlerin bir parametreye bağlılığı üzerine bir makalede ispatladı [@gronwall1919].

Felix Hausdorff, kümeler arasındaki uzaklığı 1914 tarihli kitabında tanımladı [@hausdorff1914]. John Hutchinson, bunu 1981'de büzülme ilkesiyle birleştirdi. @thm:cmap-hutchinson sonucunu ispatladı ve @exr:cmap-self-similar içindeki kendine benzer kümelerin boyutunu hesapladı [@hutchinson1981]. Michael Barnsley ve Stephen Demko, 1985'te yinelenen fonksiyon sistemlerine bu adı verdi ve çekicilerini rastgele yineleme ile çizdi [@barnsleydemko1985]. Barnsley'nin kitabı, kaos oyununu ve eğrelti otunu geniş kitlelere tanıttı [@barnsley1993].

Michael Edelstein, @prop:cmap-edelstein sonucunu 1962'de ispatladı [@edelstein1962]. Brouwer'in sabit nokta teoremi, Banach'ın teoreminden daha eskidir. Yukarıdaki derlemeye göre Luitzen Brouwer, teoremi $\mathbb{R}^3$ içindeki yuvar için 1909'da, Jacques Hadamard ise her boyut için bir yıl sonra ispatladı [@jachymski2024]. Sonra Brouwer, bir dönüşümün derecesini kullanarak her boyut için bir ispat verdi [@brouwer1911]. Bu ispatlar sabit noktayı bulmanın bir yolunu vermez. Büzülme ilkesi ise onu hesaplar.

## Buradan nereye

N4, Bölüm 3 bu bölümü, diferansiyel denklemlerin akışları ve çözümlerin verilere bağlılığı için hatırlatır. Bölüm 11, N2'de $\mathbb{R}^n$ içinde yapıldığı gibi, ters fonksiyon teoremini Banach uzaylarında bir büzülme ile ispatlar ve @cor:cmap-invertible-open sonucunu kullanır. C1, sabit nokta yinelemesi için büzülme ilkesini, C3 ise doğrusal denklem sistemlerinin yinelemeli yöntemleri için kullanır. N7, kompakt çekirdekli integral denklemlerini ele alır. Orada Fredholm teorisi her $\lambda$ için geçerlidir ve Schauder'in sabit nokta teoremi ispatlanır. G1, Brouwer'in teoremini dereceyle ispatlar ve topolojideki kullanımlarını verir.

## Başka kitaplar

[@rudin1976, Bölüm 9], büzülme ilkesini tam metrik uzaylar için ispatlar ve ters fonksiyon teoremi için kullanır. [@pugh2015, Bölüm 4], büzülme ilkesini sürekli fonksiyonlar uzayında ispatlar ve diferansiyel denklemlere uygular. [@tao2016b, Bölüm 6], büzülme ilkesini ispatlar ve $\mathbb{R}^n$ içinde ters fonksiyon teoremi için kullanır. [@searcoid2006], Banach teoremini metrik uzaylarda örneklerle ispatlar. [@barnsley1993], Hausdorff uzaklığını ve yinelenen fonksiyon sistemlerini birçok resimle uzun uzadıya ele alır. Mathlib, bir büzülme dönüşümüne `ContractingWith` der ve sabit noktasına `ContractingWith.fixedPoint` adını verir. Özellikleri `ContractingWith.fixedPoint_isFixedPt`, `ContractingWith.fixedPoint_unique` ve `ContractingWith.tendsto_iterate_fixedPoint` ile verilir. @thm:cmap-banach ve @prop:cmap-a-posteriori içindeki sınırlar `ContractingWith.apriori_dist_iterate_fixedPoint_le` ve `ContractingWith.dist_fixedPoint_le` ile verilir. Neumann serisi `NormedRing.inverse_one_sub` ile, `summable_geometric_of_norm_lt_one` ve `mul_neg_geom_series` kullanılarak ifade edilir. Picard ve Lindelöf teoreminin varsayımları `IsPicardLindelof` yapısını oluşturur. Hausdorff uzaklığı `Metric.hausdorffDist` ile gösterilir. Boş olmayan kompakt kümelerin uzayı `TopologicalSpace.NonemptyCompacts` ile gösterilir ve `EMetric.NonemptyCompacts.completeSpace` ile tamdır [@mathlib2026].

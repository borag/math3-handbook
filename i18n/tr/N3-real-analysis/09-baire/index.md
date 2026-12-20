---
title: Baire kategori teoremi ve hiçbir yerde türevlenemeyen fonksiyonlar
source: content/N3-real-analysis/09-baire/index.md
source_hash: "aaa5c611"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1872'de Weierstrass, Berlin Akademisi'ne hiçbir noktada türevi olmayan sürekli bir fonksiyon gösterdi. @fig:baire-opening içindeki resim, onun fonksiyonunu en büyük değerinin yakınında üç pencerede gösterir. Her pencere bir öncekinin üçte biri kadar geniş ve yarısı kadar yüksektir. Üç resim birbirine benzer ve her birinde her ölçekte köşeler vardır. Bu tür fonksiyonlar o zamanlar tuhaf görünüyordu. Bu bölüm, onların kural olduğunu gösterir. $C[0, 1]$ tam uzayında, bir noktada türevi olan fonksiyonlar küçük bir küme oluşturur.

::: figure fig:baire-opening {fig=n3-baire-opening width=1}
Weierstrass'ın $W(x) = \sum_{k \ge 0} 2^{-k} \cos(3^k \pi x)$ fonksiyonu, en büyük değeri $W(0) = 2$'nin yakınında. (a) $|x| \le \tfrac13$ penceresi. (b) (a)'daki kesikli kutu; onun üçte biri kadar geniş ve yarısı kadar yüksek. (c) (b)'deki kesikli kutu. $W(x) = \cos \pi x + \tfrac12 W(3x)$ olduğu için her pencere, bir öncekinin daha küçük bir kopyasını içerir ve grafiğin her ölçekte köşeleri vardır.
:::

“Küçük” sözcüğünün bir anlama ihtiyacı var. Her yuvar, kümeyi kesmeyen daha küçük bir yuvar içeriyorsa küme hiçbir yerde yoğun olmayan bir kümedir; hiçbir yerde yoğun olmayan kümelerin sayılabilir bir birleşimi ise birinci kategoriden bir kümedir. Baire teoremi, tam bir metrik uzayın birinci kategoriden olmadığını söyler: yoğun açık kümelerin sayılabilir bir kesişimi yoğundur. İspat, Bölüm 3'teki iç içe kapalı yuvarları kullanır.

Teoremin birçok kullanımı vardır ve bölüm ilk kullanımları verir. Yalıtılmış noktası olmayan tam bir uzay sayılamazdır. Rasyonel sayılar açık kümelerin sayılabilir bir kesişimi değildir, bu yüzden hiçbir fonksiyon rasyonel noktalarda sürekli ve irrasyonel noktalarda süreksiz olamaz. Weierstrass'ın kendi fonksiyonu için ispatı ve tipik fonksiyon için Banach'ın bir testere dişi akıl yürütmesi, hiçbir yerde türevlenemeyen fonksiyonların var olduğunu ve yoğun olduğunu gösterir. Sürekli fonksiyonların bir noktasal limiti, örneğin bir türev, noktaların çoğunda süreklidir. Son kısım, Banach ve Steinhaus'un düzgün sınırlılık ilkesini ispatlar ve bunu, Fourier serisi bir noktada ıraksayan sürekli bir fonksiyon bulmak için kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümenin hiçbir yerde yoğun olmayan, birinci kategoriden ya da rezidüel olup olmadığına karar vermek ve kümeleri $G_\delta$ ya da $F_\sigma$ kümeleri olarak yazmak;
- Baire kategori teoremini iç içe yuvarlarla ispatlamak ve onun yoğun açık kümelerle ve kapalı örtülerle verilen biçimlerini kullanmak;
- yalıtılmış noktası olmayan tam bir uzayın sayılamaz olduğunu ve rasyonel sayıların bir $G_\delta$ kümesi olmadığını göstermek;
- bir fonksiyonun süreklilik noktalarının bir $G_\delta$ kümesi oluşturduğunu ve sürekli fonksiyonların noktasal limitinin bir rezidüel küme üzerinde sürekli olduğunu ispatlamak;
- Weierstrass fonksiyonunun türevinin olmadığını ve hiçbir yerde türevlenemeyen fonksiyonların $C[0, 1]$'in bir rezidüel kümesi olduğunu ispatlamak;
- Weierstrass ve Takagi fonksiyonlarının fark bölümlerini birçok ölçekte bir programla hesaplamak;
- düzgün sınırlılık ilkesini ispatlamak ve Fourier serileri için kullanmak.

## Ön koşullar

Bölüm 2'den iç, kapanış, yoğun kümeler ve yalıtılmış noktalar gerekir (@def:mtop-interior, @def:mtop-closure, @def:mtop-dense, @def:mtop-isolated-point). Bölüm 3 ve 4'ten Cantor kesişim teoremi, $C[a, b]$'nin tamlığı ve Cantor kümesi gerekir (@thm:cmpl-cantor-intersection, @cor:cmpl-continuous-functions, @def:cpt-cantor-set). Bölüm 7'den Banach uzayları ve sınırlı doğrusal dönüşümler gerekir (@def:nsp-banach-space, @def:nsp-bounded-operator). N1'den Thomae ve Takagi fonksiyonları, M-testi ve Weierstrass yaklaşım teoremi gerekir (@prop:cont-thomae, @thm:fs-takagi-nowhere, @thm:weierstrass-m-test, @thm:weierstrass-approximation).

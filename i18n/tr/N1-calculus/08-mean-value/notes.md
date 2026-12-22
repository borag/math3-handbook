---
title: Notlar
source: content/N1-calculus/08-mean-value/notes.md
source_hash: "321d8819"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Pierre de Fermat, maksimum ve minimumları, $f(x)$ ile $f(x + e)$'i karşılaştıran, farkı $e$'ye bölen ve sonra $e = 0$ alan bir yöntemle buldu. Bu çalışmayı 1620'lerin sonunda Bordeaux'da, Newton ve Leibniz'in kalkülüsünden önce yaptı. Descartes yöntemi eleştirdi, ta ki Fermat'nın haklı olduğu gösterilene kadar [@oconnor2002f]. @thm:fermat-extremum bu nedenle onun adını taşır.

Michel Rolle teoremini 1691'de, denklemlerin kökleri üzerine bir çalışmada, polinomlar için ifade etti. Türevleri modern anlamda kullanmadı ve kalkülüsün bir eleştirmeniydi. “Rolle teoremi” adı ancak 1846'da Giusto Bellavitis'ten geldi [@oconnor2008r]. Lagrange ortalama değer teoremini 1797'de, Bölüm 9'daki Taylor polinomlarının hata terimini amaçlayarak ifade etti. Cauchy bu teoremi 1823 tarihli derslerinde ispatladı ve sonra @thm:cauchy-mean-value içindeki biçimi verdi. Hairer ve Wanner [@hairer2008] bu adımları özgün gerekçeleriyle izler.

Kalkülüsün ilk ders kitabı olan Marquis de L'Hôpital'in *Analyse des infiniment petits* adlı eseri 1696'da çıktı. Eserde $0/0$ oranı için kural vardır ama bu kural ve kitabın büyük bölümü, Johann Bernoulli'nin L'Hôpital'e ücret karşılığı verdiği derslerden geldi [@oconnor2008h]. Gaston Darboux 1875'te, bir türevin sürekli olmadığında da iki değeri arasındaki bütün değerleri aldığını ispatladı [@darboux1875]. Johan Jensen 1906'da dışbükey fonksiyonları inceledi ve bugün adını taşıyan eşitsizlikten ortalamalar arasındaki birçok eşitsizliği türetti [@jensen1906]. Edmund Landau, @exr:mvt-landau içindeki eşitsizliği 1913'te ispatladı ve sabitinin en iyi sabit olduğunu gösterdi [@landau1913].

## Buradan nereye

Bölüm 9, ortalama değer teoremini Taylor teoremine genişletir. Bu teorem, bir polinom yaklaşımının hatasını daha yüksek mertebeden bir türevle sınırlar. Bölüm 9 ayrıca yerel ekstremumlar için ikinci türev testini verir. Bölüm 11, bir fonksiyonun iki ters türevinin bir sabit kadar farklı olduğunu ispatlamak için @cor:mvt-same-derivative sonucunu kullanır ve bu, analizin temel teoremine giden bir adımdır. Bölüm 13, yinelemelerin ve Newton yönteminin yakınsadığını ispatlamak için, @exr:mvt-contraction içindeki gibi, @prop:mvt-lipschitz içindeki sınırı kullanır. Bölüm 16, üstel fonksiyonu karakterize etmek için @exr:mvt-exp-unique alıştırmasını, $\exp$, $\ln$, $\sin$ ve $\cos$ içeren limitler için ise @thm:lhopital teoremini kullanır. Çok değişkenli fonksiyonlarda ortalama değer teoremi her doğru parçası boyunca geçerlidir ve dışbükey fonksiyonlar dışbükey optimizasyonun konusu olur.

## Başka kitaplar

Spivak [@spivak2008, Bölüm 11], bu bölümün teoremlerini L'Hôpital kuralı, dışbükeylik ve grafik çizimiyle birlikte ve çok sayıda alıştırmayla verir. Abbott [@abbott2015, Bölüm 5], ortalama değer teoremlerini, Darboux teoremini ve L'Hôpital kuralını hem $0/0$ hem $\infty/\infty$ biçimleri için ispatlar. Rudin [@rudin1976, Bölüm 5], teoremleri birkaç sayfada ispatlar. L'Hôpital kuralını tek yönlü limitler için verir ve Landau sınırını alıştırma olarak sunar.

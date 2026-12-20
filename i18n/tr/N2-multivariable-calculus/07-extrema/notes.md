---
title: Notlar
source: content/N2-multivariable-calculus/07-extrema/notes.md
source_hash: "5af08839"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

En küçük kareler yöntemi, çok değişkenli analizin bugünkü biçiminden daha eskidir. Legendre yöntemi 1805'te, kuyruklu yıldızların yörüngeleri hakkında bir incelemenin ekinde yayımladı [@legendre1805]. Bilinmeyenleri, hataların karelerinin toplamını en küçük yapacak biçimde seçti ve her bilinmeyene göre türevleri sıfıra eşitledi. Bu da @sec:ext-least-squares kısmındaki normal denklemleri verir. Gauss, 1809 tarihli gezegenlerin hareketi teorisinde yönteme olasılığa dayanan bir temel kazandırdı ve orada yöntemi 1795'ten beri kullandığını yazdı [@gauss1809].

İkinci türev testini belirleyen kuadratik formun işaretleri, on dokuzuncu yüzyılda düzene sokuldu. Sylvester 1852'de, bir formdaki pozitif ve negatif karelerin sayısının değişkenlerin seçimine bağlı olmadığını ispatladı [@sylvester1852]. Bu eylemsizlik yasası, @sec:ext-quadratic kısmındaki türleri iyi tanımlı yapar. Peano, 1884 tarihli Genocchi analizinde, dönemin ders kitaplarına karşı örnekler içeren notlar ekledi [@genocchi1884]. Bunların arasında, bir noktadan geçen her doğru boyunca minimum olmasının o noktada minimum verdiği iddiasına yönelik bir eleştiri vardır. Bu iddia @ex:ext-peano örneğiyle çürütülür.

Cauchy gradyan inişini 1847'de bir notta, denklem sistemlerini çözmek için bir yöntem olarak önerdi: denklemlerin karelerinin toplamını adım adım küçülttü [@cauchy1847]. Yöntem yirminci yüzyılın bilgisayarlarıyla geri döndü. Rosenbrock, eğri vadisini bu tür yöntemler için zor bir test olarak 1960'ta tanıttı [@rosenbrock1960] ve Armijo geri izleme kuralını 1966'da yayımladı [@armijo1966].

@exr:ext-mountain-pass alıştırmasındaki dağ geçidi akıl yürütmesi, 1950 tarihli kitabında kararsız minimal yüzeyler için yollar üzerinde minimaks kullanan Courant'a dayanır [@courant1950]. Ambrosetti ve Rabinowitz, sonsuz boyutlu sürümü 1973'te ispatladı [@ambrosetti1973]. Bu, doğrusal olmayan diferansiyel denklemlerin çözümlerini bir enerjinin eyer noktaları olarak bulmak için standart bir araç oldu.

## Buradan nereye

Bölüm 8, $\mathbb{R}^n$ içinde Newton yönteminde Hesse matrisini yeniden kullanır. Bu yöntem, gradyan inişinin binlerce adım gerektirdiği yerde $\nabla f = \mathbf{0}$ denklemini birkaç adımda çözer. Bölüm 9, @ex:ext-disc örneğindeki sınır çemberi gibi bir eğri ya da yüzey üzerindeki fonksiyonun ekstremumlarını Lagrange çarpanlarıyla bulur. Optimizasyon ciltleri, dışbükey fonksiyonları ve birçok türüyle gradyan inişini ayrıntılı biçimde ele alır. İkinci türev testi, mekanik sistemlerin denge noktalarının incelenmesinde yeniden karşımıza çıkar. Orada enerjinin bir minimumu kararlı bir durumdur.

## Başka kitaplar

[@hubbard2015, Bölüm 3], kuadratik formları, kritik noktaların sınıflandırılmasını ve kısıtlı ekstremumları çok sayıda çözülmüş örnekle işler. [@spivak1965] ve [@rudin1976] daha kısadır ve bu konunun çoğunu alıştırmalara bırakır. [@nocedal2006], sayısal optimizasyon üzerine standart kitaptır: Armijo koşuluyla doğru aramalarını, gradyan inişinin ve Newton yönteminin yakınsama hızını kapsar. [@boyd2004], dışbükey fonksiyonları ve dışbükey problemleri derinlemesine işler ve metni çevrimiçi ücretsizdir.

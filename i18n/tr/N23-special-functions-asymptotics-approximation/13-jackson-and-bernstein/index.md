---
title: Jackson ve Bernstein teoremleri
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/index.md
source_hash: "7ccfd89e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[-1, 1]$ üzerinde iki sürekli fonksiyon alın, örneğin $|x|$ ve $|x|^3$. Weierstrass teoremi gereğince ikisinin de yakınında iyi polinomlar vardır. Ama 32. dereceden en iyi polinomun hatası $|x|$ için $0.0087$, $|x|^3$ için $0.000018$'dir. Dereceyi iki katına çıkarırsak birinci hata yaklaşık 2'ye, ikincisi yaklaşık 8'e bölünür. İki fonksiyonun da 0'da olmak üzere bir özel noktası vardır. Polinomların hissettiği, oradaki türevlerin sayısıdır. @fig:jkbn-rates bu hataları ve başka iki fonksiyonunkileri gösteriyor.

::: figure fig:jkbn-rates {fig=n23-jkbn-rates width=0.9}
2 ile 32 arasındaki on çift $n$ sayısı için $E_n(f)$ en iyi hataları, logaritmik ölçeklerde. $n^{-1}$ hızındaki iki yatık doğru $|x|$'e (üstteki) ve $\sqrt{1 - x}$'e (alttaki), $n^{-3}$ hızındaki dik doğru $|x|^3$'e aittir. Kesikli eğri $\frac{1}{1 + 25x^2}$'ye aittir. Bütün doğruların üstünde başlar ve ilk ikisini $n = 17$ ve $n = 20$ yakınında keser.
:::

Bu bölüm bu bağlantıyı kesinleştirir. Bir fonksiyon ne kadar pürüzsüzse en iyi hataları o kadar hızlı azalır (Jackson). Tersine, hataların hızı fonksiyonun ne kadar pürüzsüz olduğunu söyler (Bernstein). Bir çember üzerindeki fonksiyonlar için iki ifade birbirine boşluksuz uyar. Ters yön kendine özgü bir eşitsizlik gerektirir: değerleri $[-1, 1]$ içinde olan, $n$. dereceden bir trigonometrik polinomun eğimi en çok $n$'dir.

Bir aralığın uçlarında durum değişir ve holomorf fonksiyonlar için hatalar geometrik bir seri gibi azalır. Sonunda $|x|$'e döneriz. Hatalar, daha küçük terimler farkıyla $\frac\beta n$'dir; buradaki $\beta = 0.28017$ sayısı için hiçbir formül bulamadık.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Bernstein polinomlarının ne kadar hızlı yakınsadığını ve neden hiçbir pürüzsüzlüğün onlara $\frac1n$'den öteye yardım etmediğini söylemek;
- pürüzsüzlüğü birinci ve ikinci süreklilik modülüyle ölçmek ve bir fonksiyonu Steklov ortalamalarıyla pürüzsüzleştirmek;
- Favard ve Jackson sınırlarını ispatlamak ve onları bir çember ve bir aralık üzerinde kullanmak;
- bir polinomun türevini Bernstein ve Markov eşitsizlikleriyle sınırlamak;
- bir fonksiyonun pürüzsüzlüğünü, en iyi hatalarının hızından bulmak;
- holomorf bir fonksiyon için hızı, en yakın tekilliğinden bulmak;
- bazı doğrusal yöntemlerin bir en iyi hızı olduğunu ve en iyi hataların istenildiği kadar yavaş azalabildiğini göstermek;
- $E_n(|x|)$'in büyüklüğünün $\frac1n$ olduğunu ispatlamak ve Bernstein sabiti hakkında ne bilindiğini söylemek.

## Ön koşullar

Bölüm 12'den $E_n(f)$ sayılarına, bir en iyi yaklaşımın varlığına (@prop:chba-existence) ve dönüşümlü işaretlerle alt sınıra (@prop:chba-lower-bound) ihtiyacınız vardır. Metindeki hiçbir ispat 1'den 11'e kadar olan bölümleri kullanmaz.

N1'den Bernstein polinomlarına (@def:bernstein-polynomial) ve momentlerine (@lem:fs-bernstein-moments), Peano kalanlı Taylor formülüne (@thm:taylor-peano) ve Rolle teoremine (@thm:rolle) ihtiyacınız vardır. N3'ten süreklilik modülü (@def:mcont-modulus) ve $T_n$ polinomları (@def:sw-chebyshev-polynomial) gerekir. N6'dan mutlak sürekli fonksiyonlar (@def:ldiff-absolutely-continuous) gerekir. Bunlar türevlerinin integralleridir (@thm:ldiff-ftc). N8'den Fejér çekirdeği (@prop:fejr-fejer-formula), Parseval formülü (@thm:ltwo-parseval-fejer) ve Fejér ortalamalarının yakınsaması gerekir. Holomorf fonksiyonlar üzerine olan kısım, N5'ten Laurent serilerini (@thm:laur-laurent), maksimum ilkesini (@cor:cif-maximum-boundary) ve özdeşlik teoremini (@thm:cif-identity) kullanır.

Başka bir şey söylemediğimiz yerlerde fonksiyonların değerleri gerçektir ve $\lVert f \rVert$, $|f|$'nin tanım kümesindeki maksimumudur. Çember üzerinde bir fonksiyon, $\mathbb{R}$ üzerinde periyodu $2\pi$ olan bir fonksiyondur. $f$'nin $[-1, 1]$ üzerinde $\mathcal{P}_n$'ye uzaklığını $E_n(f)$ ile, derecesi en çok $n$ olan trigonometrik polinomlara uzaklığını $E_n^*(f)$ ile gösteririz. $n$ sayıları tam sayıdır.

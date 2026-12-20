---
title: "Bağlantı: simit üzerindeki akışlar ve sürekli kesirler"
source: content/N10-dynamical-systems/06-circle-homeomorphisms/07-rotn-link-t1.md
source_hash: "b493d9ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım Poincaré'nin simit üzerindeki akışlar hakkındaki sorusuna döner ve T1'deki gibi, bir irrasyonel dönmenin en yakın dönüşlerini dönme sayısının sürekli kesrinden bulur. Sonraki bölümler buna dayanmaz.

## Simit üzerindeki akışlar {#sec:rotn-torus-flows link=T1}

$v(x, y)$, hem $x$ hem de $y$ bakımından $1$ periyotlu bir $C^1$ fonksiyonu olsun ve $\mathbb{R}^2/\mathbb{Z}^2$ simiti üzerinde $x' = 1$, $y' = v(x, y)$ sistemini düşünün. $x(0) = 0$ olan bir çözümde $x(t) = t$ olur ve $y(t)$, $y' = v(t, y)$ denklemini çözer. $F(s)$, $y(0) = s$ olan çözümün $t = 1$ anındaki değeri olsun. O zaman $F$, $\{ x = 0 \}$ çemberi üzerindeki dönüş dönüşümünün yükseltmesidir. Çözümler kesişemeyeceği için $F$ sürekli ve artandır. $y$ bir çözüm olduğunda $y + 1$ de bir çözüm olduğu için $F(s + 1) = F(s) + 1$ olur. Yani $F$, @sec:rotn-homeomorphisms kısmındaki Prüfer dönüşümünde olduğu gibi bir çember homeomorfizmasının yükseltmesidir, hatta bir $C^1$ difeomorfizmanın yükseltmesidir. Dönme sayısı, yörüngelerin ortalama eğimidir:
$$ \rho(F) = \lim_{t \to \infty} \frac{y(t)}{t} . $$
@thm:rotn-rational gereğince $\rho$ rasyonel olduğunda simitte kapalı bir yörünge vardır. $\rho$ irrasyonel ve $v$ bir $C^2$ fonksiyonu olduğunda ise Denjoy teoremi gereğince her yörünge yoğundur. Bu, konuyu başlatan Poincaré sorusunu yanıtlar [@poincare1885; @denjoy1932].

En basit durum, $v = \alpha$ sabit olan doğrusal akıştır. Dönüş dönüşümü, @sec:orb-flows-maps kısmındaki gibi $R_\alpha$ dönmesidir. @fig:rotn-torus-flow içindeki resim bir yörüngeyi ve yörüngenin kesiti kestiği noktaları gösteriyor.

::: figure fig:rotn-torus-flow {fig=n10-rotn-torus-flow panels=2 width=1.0}
Simit üzerinde $x' = 1$, $y' = \alpha$ doğrusal akışı. Karşılıklı kenarları birleştirilmiş birim karede, $\alpha = (\sqrt5 - 1)/2$ altın oranı için çizilmiştir. (a) $(0, 0)$ noktasının $0 \le t \le 8$ için yörüngesi. Yörünge sol kenarı $y_n = n\alpha \bmod 1$ noktalarında keser. (b) Kesitin $y_0, \ldots, y_8$ noktaları, yani $R_\alpha$ yörüngesinin ilk adımları. $y_0 = 0$ noktasına en yakın dönüşler $n = 1, 2, 3, 5, 8$ için gelir.
:::

## En yakın dönüşler ve yakınsayanlar

$\rho$ irrasyonel olsun. @def:cfr-continued-fraction tanımındaki $\rho = [a_0; a_1, a_2, \ldots]$ sürekli kesrini ve @def:cfr-convergent tanımındaki $p_k/q_k$ yakınsayanlarını kullanın. $\rho$'nun en yakın dönüş zamanı @sec:rotn-denjoy kısmında tanımlanmıştı: $1 \le j < q$ için $\| q\rho \| < \| j\rho \|$ olan bir $q \ge 1$. Sürekli kesir bunları sıralar.

::: proposition prop:rotn-closest-returns (En yakın dönüşler, yakınsayanların paydalarıdır)
$\rho$ irrasyonel olsun ve yakınsayanları $p_k/q_k$ olsun.

1. $k \ge 1$ için her $q_k$ paydası $\rho$'nun bir en yakın dönüş zamanıdır ve $\| q_k \rho \| = |q_k \rho - p_k|$ olur.
2. $q \ge 2$ olan her en yakın dönüş zamanı $q_k$'lerden biridir.
3. $q_k \rho - p_k$ farkları sırayla işaret değiştirir. Bu yüzden $0$'ın $R_\rho$ altındaki yörüngesinin en yakın dönüşleri $0$'a sırayla iki yandan yaklaşır.
:::

::: proof
1. $k \ge 1$ ve $1 \le j < q_k$ olsun. $p_k/q_k$ en sade biçimde olduğu ve $j < q_k$ olduğu için, her $p$ tam sayısı için $p/j$ kesri $p_k/q_k$'den farklıdır. @thm:cfr-best-approximation, $n = k$ ile uygulandığında her $p$ için $|j\rho - p| > |q_k\rho - p_k|$ verir, dolayısıyla $\| j\rho \| > |q_k \rho - p_k|$ olur. @thm:cfr-error gereğince $k \ge 1$ için $|q_k\rho - p_k| < 1/q_{k+1} \le \frac12$ olur, bu yüzden bu sayı $\| q_k\rho \|$'dur.
2. Bu, her en iyi yaklaşımın bir yakınsayan olduğu önermesinin, yani T1'deki @exr:cfr-best-converse alıştırmasının çember dilindeki ifadesidir.
3. @thm:cfr-error gereğince $\rho - p_k/q_k$, $(-1)^k$ ile aynı işarete sahiptir.
:::

Altın oranda bütün kısmi bölümler $1$'dir ve $q_k$'ler Fibonacci sayılarıdır. $\sqrt2 = [1; 2, 2, 2, \ldots]$ için bunlar $1, 2, 5, 12, 29, 70, \ldots$ olur. `rotation` paketinin `ClosestReturns` fonksiyonu bir yörüngenin en yakın dönüşlerini doğrudan bulur ve iki listeyi de kontrol eder. Büyük bir $a_{k+1}$ kısmi bölümü, $q_k$'den $q_{k+1} = a_{k+1} q_k + q_{k-1}$'e kadar uzun bir bekleme demektir. Ayrıca $\| q_k \rho \| < 1/q_{k+1}$ olduğu için $q_k$'de çok yakın bir dönüş demektir. Yani altın oran gibi kısmi bölümleri sınırlı olan $\rho$ sayıları, rasyonel sayıların en kötü yaklaştığı sayılardır ve $R_\rho$ yörüngeleri en düzgün biçimde yayılır. Bunlar, Arnold ve Herman'ın pürüzsüz eşleniklik teoremlerindeki sayılardır.

## Üç uzaklık teoremi

$0, \rho, 2\rho, \ldots, (N - 1)\rho$ noktaları çemberi $N$ yaya böler. En yakın dönüşler bu yayların uzunluklarını belirler. Sonuç Steinhaus tarafından sanı olarak ortaya atıldı ve 1950'lerin sonunda Vera Sós, Stanisław Świerczkowski ve başkaları tarafından ispatlandı [@swierczkowski1958].

::: proposition prop:rotn-three-distance (Üç uzaklık teoremi)
Her gerçek $\rho$ ve her $N \ge 1$ için, $0 \le j < N$ olmak üzere $j\rho \bmod 1$ noktaları çemberi en çok üç farklı uzunlukta yaylara böler. Üç uzunluk olduğunda en büyüğü diğer ikisinin toplamıdır.
:::

Burada ispatlamıyoruz. En kısa uzunluğu bulmak kolaydır: noktalardan ikisi, $1 \le d < N$ için $d\rho$ kadar farklıdır. Bu yüzden en kısa yayın uzunluğu, $q < N$ olan en büyük en yakın dönüş zamanı $q$ için $\| q\rho \|$'dur ve @prop:rotn-closest-returns gereğince bu $q$, bir $q_k$'dir. @exr:rotn-three-gaps alıştırmasında $\rho = \sqrt2 - 1$ ve küçük $N$ için öbür uzunluklar hesaplanır. @fig:rotn-three-distance içindeki resim, altın oran için uzunlukları gösteriyor. `rotation` paketinin `Gaps` fonksiyonu bunları hesaplar ve testi teoremi $N \le 400$ için kontrol eder.

::: figure fig:rotn-three-distance {fig=n10-rotn-three-distance panels=1 width=0.8}
$\alpha = (\sqrt5 - 1)/2$ altın oranı ve $2 \le N \le 40$ için, $0 \le j < N$ olmak üzere $j\alpha \bmod 1$ noktalarının kestiği yayların uzunlukları, logaritmik ölçekte. Her $N$ için en çok üç uzunluk vardır ve ancak ve ancak $N$ bir Fibonacci sayısıysa ($2, 3, 5, 8, 13, 21, 34$) iki uzunluk vardır. Bütün uzunluklar, $\alpha$'nın $\alpha^j$ kuvvetleridir.
:::

::: check chk:rotn-link-t1
1. $\rho = \sqrt3 - 1 = [0; 1, 2, 1, 2, \ldots]$ için ilk beş en yakın dönüş zamanını bulun.
2. Simit üzerindeki $x' = 1$, $y' = \frac25$ akışının kapalı yörüngeleri vardır. Her biri kapanmadan önce $x$ yönünde kaç kez dolanır?
3. $0, \frac13, \frac23$ noktaları çemberden kaç farklı uzunlukta yay keser?
:::

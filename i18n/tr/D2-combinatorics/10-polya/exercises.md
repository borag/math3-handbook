---
title: Alıştırmalar
source: content/D2-combinatorics/10-polya/exercises.md
source_hash: "570ec950"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pol-fixed-points {level=1}
8 boncuklu kolyeleri ele alın.

1. $0 \le r < 8$ olmak üzere her $\rho^r$ çevirmesi için yerler üzerindeki devirlerini ve onun sabit bıraktığı ikili kelimelerin sayısını bulun.
2. 8 boncuklu ikili kolyeleri saymak için @thm:pol-burnside teoremini kullanın ve cevabı @eq:pol-necklaces ile kontrol edin.
3. $01010101$ kelimesini hangi çevirmeler sabit bırakır? Bu kelime için @thm:pol-orbit-stabilizer içindeki eşitliği kontrol edin.
:::

::: exercise exr:pol-necklaces-five {level=1 compute=true}
1. 3 renkli, 5 boncuklu kolyeleri sayın.
2. 2'si kırmızı, 2'si mavi, 1'i yeşil olan 5 boncuklu kolyeleri önce @thm:pol-polya teoremiyle, sonra doğrudan bir akıl yürütmeyle sayın.
3. `examples/D2/polya` içindeki `Necklaces` ve `BruteNecklaces` fonksiyonlarını $k = 3$ ve $n = 1, \dots, 7$ için çalıştırın ve sonuçları karşılaştırın.
:::

::: exercise exr:pol-bracelets-four {level=1}
1. 3 renkli, 4 boncuklu bileziklerin ve 3 renkli, 4 boncuklu kolyelerin sayısını bulun.
2. Yansımaların tek bir bilezikte birleştirdiği kolye çiftlerini bulun.
3. $n \le 5$ için $n$ boncuklu her ikili kolyenin kendi ayna görüntüsü olduğunu gösterin.
:::

::: exercise exr:pol-tetrahedron {level=2}
Düzgün bir dörtyüzlünün dönmeleri, onun 4 köşesi üzerinde bir permütasyon grubu oluşturur.

1. Grubun 12 dönmesi olduğunu gösterin. Bunlar birim dönme, bir köşeden ve karşı yüzün merkezinden geçen bir eksen etrafındaki 8 üçte bir dönme ve karşılıklı ayrıtların orta noktalarından geçen eksenler etrafındaki 3 yarım dönmedir.
2. Grubun köşeler üzerindeki ve 6 ayrıt üzerindeki devir indeksini bulun.
3. Köşelerin ve ayrıtların iki renkle boyamalarını sayın ve köşeler için örüntü envanterini bulun.
:::

::: exercise exr:pol-square-edges {level=2}
$D_4$ grubu bir karenin 4 köşesi üzerinde etki ettiği gibi 4 kenarı üzerinde de etki eder.

1. 8 elemanın her birinin kenarlar üzerindeki devir tipini bulun.
2. İki tür yansımanın rolleri değişmiş olsa da kenarlar üzerindeki devir indeksinin @eq:pol-square ile verilen polinom olduğunu gösterin.
3. Kenarların $k$ renkle, $D_4$ farkıyla boyamalarının sayısının köşelerinkine eşit olduğunu çıkarın.
:::

::: exercise exr:pol-graphs-four {level=2}
1. @eq:pol-pairs-4 eşitliğini @prop:pol-pairs-cycle-index önermesinden türetin.
2. @eq:pol-pairs-4 içinde $p_k = 1 + y^k$ koyun ve açarak @fig:pol-graphs-4 içindeki envanteri elde edin.
3. $Z(S_4^{(2)})$ ifadesinin neden $Z(S_6)$ olmadığını ve $Z(S_6)$ ifadesinin $p_k = 1 + y^k$ için neden $1 + y + \dots + y^6$ verdiğini açıklayın.
:::

::: exercise exr:pol-congruences {level=2}
1. Her $n, k \ge 1$ için $n$ sayısının $\sum_{d \mid n} \varphi(d) \, k^{n/d}$ toplamını böldüğünü gösterin.
2. Bölüm 9'daki Möbius fonksiyonuyla $n$ sayısının $\sum_{d \mid n} \mu(d) \, k^{n/d}$ toplamını böldüğünü gösterin.
3. $p$ bir asal olsun. Madde 2'yi $n = p^2$ ile kullanarak $k^{p^2} \equiv k^p \pmod{p^2}$ olduğunu gösterin.
4. Madde 1'i $n = 6$ ile kullanarak her $k$ için $6$ sayısının $k^6 + k^3 + 2 k^2 + 2 k$ ifadesini böldüğünü kontrol edin.
:::

::: exercise exr:pol-graph-counts {level=2 compute=true}
1. `examples/D2/polya` içindeki `GraphCount` fonksiyonunu $n \le 12$ için çalıştırın ve $g_n$ sayısının $2^{\binom{n}{2}}/n!$ sayısına oranını bulun.
2. `BruteGraphs` fonksiyonunu $n = 5$ için çalıştırın ve ayrıt sayılarına göre sayımları `Pairs(5)` için `Inventory` ile karşılaştırın.
3. @sec:pol-graphs kısmındaki çarpım formülüyle $g_1, \dots, g_5$ değerlerinden $c_5 = 21$ sayısını bulun.
:::

::: exercise exr:pol-polya-second-proof {level=3}
Bu alıştırma @thm:pol-polya teoremini ikinci bir yolla ispatlar. Toplamı $n = \lvert X \rvert$ olan $a_1, \dots, a_k \ge 0$ sayılarını sabitleyin ve $Y_a$, $i$ renginde $a_i$ noktası olan boyamaların kümesi olsun.

1. $G$ grubunun $Y_a$ üzerinde etki ettiğini gösterin.
2. $g \in G$ elemanının devir tipi $m$ olsun. $Y_a$ içinde $g$ tarafından sabit bırakılan boyamaların sayısının, @eq:pol-power-sum kuvvet toplamlarıyla $p_1^{m_1} \cdots p_n^{m_n}$ ifadesindeki $y_1^{a_1} \cdots y_k^{a_k}$ teriminin katsayısı olduğunu gösterin.
3. Her $a$ için @thm:pol-burnside teoremini $Y_a$ kümesine uygulayın ve @thm:pol-polya teoremini çıkarın.
:::

::: exercise exr:pol-pairs-five {level=3 compute=true}
1. $S_5$ grubunun 7 devir tipini yazın ve her birinin 10 ikili üzerindeki devir tipini bulun.
2. $Z(S_5^{(2)})$ ifadesini yazın ve $g_5 = 34$ verdiğini kontrol edin.
3. 5 köşeli ve $j$ ayrıtlı çizgelerin sayısının $j = 0, \dots, 10$ için $1, 1, 2, 4, 6, 6, 6, 4, 2, 1, 1$ olduğunu gösterin ve değerleri `Inventory(Pairs(5))` ile kontrol edin.
:::

::: exercise exr:pol-cube-colours {level=3}
1. Bir küpün yüzlerinin 3 renkle ve 4 renkle boyamalarını dönme farkıyla sayın.
2. $k$ renkle boyama sayısının $(k^6 + 3 k^4 + 12 k^3 + 8 k^2)/24$ olduğunu ve formülün her $k$ için tam sayı verdiğini gösterin.
3. Her yüze bir tane olmak üzere 6 farklı renkle yüzlerin boyamalarını @thm:pol-polya teoremiyle ve doğrudan bir akıl yürütmeyle sayın.
4. 4 köşesi siyah, 4 köşesi beyaz olan köşe boyamalarını sayın ve bunları betimleyin.
:::

::: exercise exr:pol-necklaces-ones {level=3}
1. $n$ boncuklu, $j$ tanesi siyah olan ikili kolyelerin sayısının şu olduğunu gösterin:
$$ \frac{1}{n} \sum_{d \mid \gcd(n, j)} \varphi(d) \binom{n/d}{j/d} . $$
2. $n = 6$ ve $j = 3$ için sayıyı bulun ve kolyeleri listeleyin.
3. $\gcd(n, j) = 1$ için sayının $\frac{1}{n} \binom{n}{j}$ olduğunu gösterin ve bunu Burnside lemması olmadan açıklayın.
4. $n = 2j + 1$ için madde 3'ü Bölüm 1'deki [[cycle-lemma|devir lemması]] ve Catalan sayılarıyla karşılaştırın.
:::

::: exercise exr:pol-alcohols {level=3}
1. @eq:pol-radicals eşitliğini, büyüklüğü 0 olan hidrojen atomu dâhil, ayrıntılı biçimde gerekçelendirin.
2. Denklemden $r_1, \dots, r_6$ değerlerini hesaplayın.
3. 8 pentil radikalini çizin ve hangilerinin aynı alkanı verdiğini söyleyin.
4. Her karbon atomunun en çok 2 karbon komşusu olduğu radikalleri sayın. Bunlar hangileridir?
:::

::: exercise exr:pol-frobenius {level=4 source=frobenius1887}
Burnside'ın 1897 tarihli kitabı @thm:pol-burnside teoremini Frobenius'un bu makalesine atfeder. $X$ üzerindeki bir $G$ permütasyon grubunun $X$ üzerinde tek bir yörüngesi varsa grup geçişlidir. Farklı noktaların sıralı $(x, x')$ ikilileri üzerinde, $g \cdot (x, x') = (g(x), g(x'))$ ile, tek bir yörüngesi varsa grup 2-geçişlidir.

1. $G$ grubunun bütün sıralı ikililer $X \times X$ üzerindeki yörünge sayısının, $g \in G$ üzerinden $\operatorname{fix}(g)^2$ ifadesinin ortalaması olduğunu gösterin.
2. $\lvert X \rvert \ge 2$ olduğunda $\operatorname{fix}(g)^2$ ortalamasının en az 2 olduğunu ve ortalamanın ancak ve ancak $G$ 2-geçişli ise 2 olduğunu çıkarın.
3. Madde 2'yi $S_n$ için kontrol edin ve ortalamayı hesaplayarak $n \ge 4$ için $C_n$ grubunun 2-geçişli olmadığını gösterin.
4. Geçişli bir $G$ grubunun rastgele bir elemanının sabit nokta sayısının varyansının, farklı noktaların sıralı ikilileri üzerindeki yörünge sayısı olduğunu gösterin.
:::

::: exercise exr:pol-redfield {level=4 source=redfield1927}
J. H. Redfield, Pólya'dan on yıl önce, iki grup altındaki dağılım sınıfları üzerine bir makalede Pólya teoremini buldu. $G$ ve $H$, her biri $n$ elemanlı $X$ ve $W$ kümeleri üzerinde permütasyon grupları olsun ve $G \times H$ grubu, $f : X \to W$ eşlemeleri üzerinde $(g, h) \cdot f = h \circ f \circ g^{-1}$ ile etki etsin.

1. Bunun bir etki olduğunu ve $h \circ f = f \circ g$ koşulunu sağlayan $f$ eşlemelerinin yalnızca $g$ ile $h$'nin devir tipi aynı bir $m$ ise var olduğunu gösterin. Bu durumda bunlardan $z_m$ tane olduğunu gösterin.
2. Redfield formülünü çıkarın: yörünge sayısı $\sum_m z_m \, c_m(G) \, c_m(H)$ olup burada $c_m(G)$, $Z(G)$ içindeki $p_1^{m_1} \cdots p_n^{m_n}$ teriminin katsayısıdır.
3. Formülü $G = H = C_3$ için kontrol edin ve yörüngeleri listeleyin.
4. $H = S_{a_1} \times \dots \times S_{a_k}$ grubu, büyüklükleri $a_i$ olan $k$ bloğun yerlerini permüte etsin. Formülün, $X$ kümesinin $i$ renginde $a_i$ noktası olan boyamalarını $G$ farkıyla saydığını gösterin.
:::

::: exercise exr:pol-polya-trees {level=4 source=polya1937}
Pólya'nın 1937 tarihli makalesi, köklü ağaçların $h_n$ sayısının büyümesini de bulur. $\rho$, $H(x)$ serisinin yakınsaklık yarıçapı olsun.

1. $h_n \le C_{n-1}$ olduğunu gösterin; burada $C_{n-1}$ Catalan sayısıdır. Buradan $\rho \ge 1/4$ sonucunu çıkarın.
2. $n$ köşeli her köklü ağacın en çok $n!$ etiketlemesi vardır. Etiketli köklü ağaçların Cayley sayımı $n^{n-1}$ değerini kullanarak $\rho \le 1/e$ olduğunu gösterin.
3. Bölüm 7'deki indirgeme bağıntısıyla $n \le 40$ için $h_n$ değerlerini hesaplayın ve $h_{n+1}/h_n$ oranlarından $1/\rho$ değerini tahmin edin. Pólya, $1/\rho = 2.9557\ldots$ olmak üzere $h_n \sim C \, \rho^{-n} n^{-3/2}$ olduğunu ispatladı; tahmini iyileştirmek için bunu kullanın.
:::

::: exercise exr:pol-cayley-isomers {level=4 source=cayley1875}
A. Cayley alkanları ağaçlarının merkezlerine göre saydı. Bir ağacın merkezi, başka bir köşeye en büyük uzaklığı en küçük olan köşelerin kümesidir. Bu küme tek bir köşe ya da iki komşu köşedir.

1. Bir ağacın merkezinin tek bir köşe ya da tek bir ayrıt olduğunu gösterin. (Bütün yaprakları kaldırın ve tümevarım kullanın.)
2. Merkezi bir köşe olan ağaçların ve merkezi bir ayrıt olan ağaçların sayısını, yüksekliği sınırlı radikallerden nasıl sayacağınızı açıklayın.
3. `examples/D2/polya` içindeki `Alkanes` fonksiyonunu $n \le 13$ için çalıştırın ve toplamları $n = 12$ ve $n = 13$ için 357 ve 799 olan Cayley tablosuyla karşılaştırın.
4. 4 karbon komşusu olan bir karbon atomu içeren $\mathrm{C}_8 \mathrm{H}_{18}$ izomerlerinin sayısını bulun.
:::

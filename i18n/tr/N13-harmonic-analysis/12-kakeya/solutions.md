---
title: "Çözümler"
source: content/N13-harmonic-analysis/12-kakeya/solutions.md
source_hash: "5dbd2baa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hkk-opening
1. $\frac\pi3$ ile, yani üçgenin açısıyla. Bir köşedeki $1$ yarıçaplı daire dilimi karşı kenara yalnızca onun orta noktasında ulaşır.
2. $e$ yönündeki çap bir birim doğru parçasıdır. Çapı $d < 1$ olan bir diskin iki noktasının uzaklığı en çok $d$'dir.
3. $K$ ile onun $\frac\pi2$ açısıyla dönmüşünün birleşimi. İkinci kümede, açısı $[\frac\pi2, \pi]$'de olan yönler vardır.
:::

::: answer chk:hkk-perron
1. Çarpanlar $\frac34$, $\frac23$ ve $\frac{11}{16}$'dır.
2. Lemma, yükseklikleri aynı ve tabanları eşit olan, aynı üçgenin iki yarısı içindir. Yükseklikleri farklı kalpler aynı üçgenin iki yarısı değildir, dolayısıyla lemma onlara uygulanmaz. İspatı, her yatay doğru üzerindeki iki aralığın uzunluklarının aynı olmasını kullanır.
3. Sağdan sola: $V_1$ sağdan birincidir, çünkü $t_1 > t_2 > \dots$'dır.
4. Bütün $R_j$'ler ortak köşeyi içerir, dolayısıyla ayrık değildirler.
:::

::: answer chk:hkk-besicovitch
1. $I + v_i$ doğru parçalarının limiti her $\overline{U_m}$'de olmalıdır. $I + v_i$ doğru parçası bütün $i \ge m$ için $U_m$'dedir, çünkü kümeler iç içedir; limit de $\overline{U_m}$'dedir, çünkü bu küme kapalıdır.
2. İnce üçgenler, kestiğimiz üçgenin tabanının uzunluğundan az yer değiştirir. Demek ki bu taban kısaysa $U$ komşuluğunda kalırlar.
3. $\frac{1}{\sin 0.001} = 1000$'dir.
4. Evet. O zaman $\overline{U_i}$ kümeleri kompakt ve bağlantılıdır ve azalan bir kompakt bağlantılı kümeler dizisinin kesişimi bağlantılıdır.
:::

::: answer chk:hkk-rectangles
1. $1$'dir: $|f|$'nin bir ortalaması en çok $\lVert f \rVert_\infty$'dur ve sabitler eşitlik verir.
2. $f = 1_E$ ve $\beta = \frac17$ için sol taraf en az $|T| = \frac12$, sağ taraf en çok $C 7^p \varepsilon$'dur.
3. $T_j \cup R_j$ çevresindeki dikdörtgenin alanı en çok $3w$'dir, dolayısıyla $T_j$ onun sabit bir payıdır. Geniş bir üçgenin çevresinde de böyle bir dikdörtgen vardır, ama ince üçgenler olmadan alanı küçük olan bir ağacımız olmaz.
:::

::: answer chk:hkk-maximal
1. $|f|$'nin her ortalaması en çok $\lVert f \rVert_\infty$'dur.
2. $\delta^2$, yani bir karenin alanıdır.
3. Burada $K_\delta 1_{E_\delta} = 1$'dir, dolayısıyla $2\pi \le C^2 \log \frac1\delta \, |E_\delta|$'dır. $|E_\delta| = \infty$ ise ispatlanacak bir şey yoktur.
4. Örtüşmelerin toplamı için olan sınırda. $\mathbb{R}^n$'de verilen bir yönle yaklaşık $m\delta$'lık bir açı yapan yaklaşık $m^{n-2}$ yön vardır ve toplam, $\frac1\delta$'nın bir kuvveti çarpı $|T_j|$ olur.
:::

::: answer chk:hkk-dimension
1. Tek bir büyüklükteki yuvarların $E_k$ kümeleri, her doğru parçasının yalnızca bir parçasını içerir ve bu parçanın uzunluğu $\frac{1}{2k^2}$'ye kadar küçülebilir. Demek ki yalnızca bir payı dolu olan tüpler için olan sınır gerekir.
2. @eq:hkk-restricted içindeki gibi, $\lambda^2 \sigma(S) \le C \delta^{-1/2} |E|$'dir. Demek ki $n - s_0 = \frac12$'dir ve boyut en az $\frac32$'dir.
3. $3$'tür: iki olgu gereğince en az $2 + 1$, $\mathbb{R}^3$'te en çok $3$.
:::

::: answer chk:hkk-ball
1. Bir kare dört yarı düzlemin kesişimidir, dolayısıyla yalnızca dört yön kullanır. İspattaki çelişki, her $k$ için, bir ağacın $2^k$ yönünü gerektirir.
2. @eq:hkk-upper-sum içinde $|E|$'nin $1 - \frac2p$ üssü pozitif olmalıdır. $p$ ve $p'$ için normlar, @prop:hml-rules önermesinin 2. kuralı gereğince eşittir, dolayısıyla $p < 2$ için bir sınır, $p' > 2$ için bir sınır verir.
3. Orada $t = 1$ ve $s = 0$'dır ve değer $\frac{1}{2\pi} \log 2 = 0.110$'dur.
4. Hayır. $\chi \in C_c^\infty$, $|\xi| \le \frac32$ için $1$ ve $|\xi| \ge 2$ için $0$ olsun. Bu bir çarpandır. $m$ verilen fonksiyonsa $\chi - \chi m = 1_{\{|\xi| < 1\}}$'dir. Demek ki $m$ yuvarı verirdi.
:::

::: answer chk:hkk-higher
1. Çalı $\frac32$, $2$ ve $\frac{11}{2}$ verir. Wolff'un teoremi $2$, $\frac52$ ve $6$ verir.
2. Örtüşme için olan sınırda: en çok $C\lambda^{-(n-1)}$ yön, $y - x$'in yönüne yakındır. Yönlerin $N$ sayısı da işe karışır.
3. $|T_j|$ ölçülerinin toplamı en az $c$'dir ve bütün tüpler $1$ yarıçaplı bir yuvarın içinde olabilir. Demek ki Hölder eşitsizliği gereğince $\int (\sum_j 1_{T_j})^{s/2} \, dx \ge c$'dir. $s < \frac{2n}{n-1}$ için @eq:hkk-square-tubes sınırının sağ tarafı $0$'a yakınsardı. $s > \frac{2n}{n-1}$ için $\delta$'nın negatif bir kuvvetidir ve sınır zayıflar.
:::

::: answer chk:hkk-computing
1. Böyle bir kenar birleşimin sınırı üzerinde değildir ve alan yalnızca sınır üzerinde bir integraldir.
2. $3 \cdot 1024 = 3072$ kenarı vardır. Her biri öteki $1023$ üçgenle karşılaştırılır; bu da en çok $3\,142\,656$ aralık verir.
:::

## Alıştırmalar

::: solution exr:hkk-triangle
$s$ kenar olsun. Yükseklik $\frac{\sqrt3}{2} s = 1$'dir, dolayısıyla $s = \frac{2}{\sqrt3}$ ve alan $\frac s2 = \frac{1}{\sqrt3}$'tür.

Üçgen $ABC$ olsun. Bir köşenin karşı kenara uzaklığı $1$'dir, dolayısıyla her köşedeki $1$ yarıçaplı daire dilimi üçgenin içindedir. İğneyi, birinci ucu $A$'da olacak biçimde $AB$ üzerine yerleştirin. $A$'nın çevresinde $\frac\pi3$ açısıyla $AC$ kenarına döner ve ikinci ucu $C$'ye gelinceye dek kayar. $C$'nin çevresinde $CB$ kenarına döner ve birinci ucu $B$'ye gelinceye dek kayar. $B$'nin çevresinde $BA$ kenarına döner ve ikinci ucu $A$'ya gelinceye dek kayar. Şimdi başlangıçta olduğu yerdedir, ama uçları yer değiştirmiştir.
:::

::: solution exr:hkk-three-steps
Sınır $(\frac34)^6 + 2 \cdot \frac14 = 0.678$'dir. @eq:hkk-step gereğince üç adımın kulaklarının alanları $|T|$'nin $\frac18$, $\frac18 \cdot \frac{9}{16}$ ve $\frac18 \cdot \frac{81}{256}$ katıdır. Demek ki kalple birlikte toplam $0.178 + 0.235 = 0.413$'tür.

$w$ tabanın sekizde biri olsun. Üç adımdan önceki kalplerin tabanları $w$, $\frac32 w$ ve $\frac94 w$'dir. Her adımda sağ grup, kalpler arasındaki boşluğu kapatır ve sonra bir kalbin tabanının $2 \cdot \frac14$ katı uzunluğunda ilerler. Boşluklar $0$, $2w - \frac32 w$ ve $4w - \frac94 w$'dir. Demek ki hareketler $\frac12 w$, $\frac54 w$ ve $\frac{23}{8} w$'dir.

Son üçgen her adımda sağ gruptadır, dolayısıyla yolu $\frac{37}{8} w$ toplamıdır. Bu, tabanın $\frac{37}{64} = 0.578$ katıdır. Kısa bir kontrol vardır: tabanı, son kalbin tabanının bittiği yerde, $T$'nin tabanının $(\frac34)^3 = \frac{27}{64}$'ünde biter ve $1 - \frac{27}{64} = \frac{37}{64}$'tür.

Toplam, farklı adımların ve grupların kulaklarını ayrıkmış gibi sayar. Bunların bazıları örtüşür ve bu yüzden alan daha küçüktür.
:::

::: solution exr:hkk-crossing
Kesişim bir paralelkenardır. İki yüksekliği, şeritlerin $\delta$ genişlikleridir. Bir şeridin sınırı üzerindeki bir kenar öteki şeridi $\theta$ açısıyla keser, dolayısıyla uzunluğu $\frac{\delta}{\sin\theta}$'dır. Alan $\frac{\delta}{\sin\theta} \cdot \delta = \frac{\delta^2}{\sin\theta}$'dır.
:::

::: solution exr:hkk-product
Kümenin ölçüsü $|B| \cdot 1 = 0$'dır. $\mathbb{R}^n$'deki her yön, $e \in S^1$, $r \ge 0$, $w \in \mathbb{R}^{n-2}$ ve $r^2 + |w|^2 = 1$ olmak üzere $(re, w)$'dir. $B$ kümesi bir $\{a + te : 0 \le t \le 1\}$ doğru parçası içerir. $w_i \ge 0$ ise $b_i = 0$, $w_i < 0$ ise $b_i = 1$ olsun. $r \le 1$ ve $|w_i| \le 1$ olduğundan, $0 \le t \le 1$ için $(a + tre, \, b + tw)$ noktaları $B \times [0, 1]^{n-2}$'dedir. Bunlar $(re, w)$ yönünde bir birim doğru parçası oluşturur.
:::

::: solution exr:hkk-deltoid
1. $z' = \frac i2 (e^{i\theta} - e^{-2i\theta})$ ve $\bar z = \frac12 e^{-i\theta} + \frac14 e^{2i\theta}$'dır. Çarpım, $\frac i2 (\frac12 - \frac14) = \frac i8$ artı, integralleri $0$ olan $e^{3i\theta}$ ve $e^{-3i\theta}$'nın katlarıdır. Demek ki alan $\frac12 \cdot 2\pi \cdot \frac18 = \frac\pi8$'dir.

2. $D$, ipucunun bütün $z = \frac14 (u_1 + u_2 + u_3)$ noktalarının kümesi olsun. $\bar u_i = u_i^{-1}$ ve $u_1 u_2 u_3 = 1$ olduğundan $u_1 u_2 + u_1 u_3 + u_2 u_3 = 4\bar z$'dir. Demek ki $u_i$'ler $X^3 - 4zX^2 + 4\bar z X - 1$'in kökleridir ve $z$ onları belirler. Eğri, $u_1 = u_2 = e^{i\theta}$ ve $u_3 = e^{-2i\theta}$ olan noktalardan oluşur. Çift katlı kökü $z$ belirler, dolayısıyla eğri kendisiyle kesişmez.

$u_1 = e^{i\theta}$, $u_2 = e^{-i\theta/2 + i\psi}$ ve $u_3 = e^{-i\theta/2 - i\psi}$ olsun. Bu, $\frac14 e^{i\theta} + \frac12 \cos\psi \, e^{-i\theta/2}$ noktasıdır ve doğru parçalarının bütün noktaları bu biçimdedir. Demek ki doğru parçaları $D$'nin içindedir.

$(\alpha, \beta) \mapsto \frac14 (e^{i\alpha} + e^{i\beta} + e^{-i(\alpha + \beta)})$ dönüşümünün kısmi türevleri $\frac i4 (u_1 - u_3)$ ve $\frac i4 (u_2 - u_3)$'tür. Bunlar $\mathbb{R}$ üzerinde yalnızca birim çemberin üç $u_i$ noktası aynı doğru üzerindeyse, yani ikisi eşitse doğrusal bağımlıdır. Demek ki $D$'nin eğrinin dışındaki her noktası $D$'nin bir iç noktasıdır. $U$, eğrinin tümleyeninin sınırsız bileşeni olsun. O zaman $D \cap U$ açıktır ve $U$'da kapalıdır, çünkü $D$ kompakttır. $U$ bağlantılı ve $D$ sınırlı olduğundan $D \cap U = \varnothing$'dir. Demek ki $D$, eğrinin içindeki kapalı bölgededir.
:::

::: solution exr:hkk-best-ratio
1. Fonksiyon $\alpha > 0$ için konvekstir. $2k\alpha^{2k-1} - 2$ türevi, $\alpha_k^{2k-1} = \frac1k$ için $0$'dır. En küçük değer $\frac{\alpha_k}{k} + 2(1 - \alpha_k)$'dır. $\alpha_k = \exp(-\frac{\log k}{2k-1})$ olduğundan ikinci terim $\frac{2\log k}{2k - 1} (1 + o(1))$'dir. Birinci terim en çok $\frac1k$'dir. Demek ki $\frac{\log k}{k}$'ye oran $1$'e yakınsar.

2. $i$'inci adımdan önce kalplerin, geldikleri üçgenlere oranı $P_{i-1}$'dir. @lem:hkk-step gereğince $i$'inci adımın kulaklarının birlikte alanı $2(1 - \alpha_i)^2 P_{i-1}^2 |T| = 2(P_{i-1} - P_i)^2 |T|$'dir. Son kalbin alanı $P_k^2 |T|$'dir.

3. $x = 1 - P_k = \sum_i (P_{i-1} - P_i)$ olsun. Cauchy-Schwarz eşitsizliği gereğince karelerin toplamı en az $\frac{x^2}{k}$'dir ve eşitlik, farklar eşit olduğunda geçerlidir. $(1 - x)^2 + \frac{2x^2}{k}$ fonksiyonu $x = \frac{k}{k+2}$ için en küçüktür ve değeri şudur:
$$ \frac{4}{(k+2)^2} + \frac{2k}{(k+2)^2} = \frac{2}{k+2} . $$
Demek ki farklar $\frac{1}{k+2}$, $P_i = \frac{k + 2 - i}{k + 2}$ ve $\alpha_i = \frac{k + 2 - i}{k + 3 - i}$'dir. Bu oranların hepsi en az $\frac23$'tür, dolayısıyla lemma uygulanır.
:::

::: solution exr:hkk-pal
1. Alan $\varphi = 0.01$'dir. İğne $A$'dan $A'$'ne, $\frac{1}{\sin 0.01} = 100$ uzunluğu boyunca kayar.

2. $K$'nin bir Borel kümesi olduğunu varsayabiliriz. $t \in [0, 1]$ anında iğne, $a$ ve $e$ sürekli olmak üzere, $a(t)$'den $a(t) + e(t)$'ye doğru parçası olsun. $t_0$'ı sabit tutun ve $a(t_0) = 0$ ve $e(t_0) = (1, 0)$ olan koordinatlar seçin. $t_0$ çevresindeki bir $J$ aralığındaki $t$'ler için doğru parçası, $[\frac14, \frac34]$ üzerinde bir $x \mapsto g(x, t)$ afin fonksiyonunun grafiğini içerir ve $g$ süreklidir. Sabit tutulan $x$ için $\{g(x, t) : t \in J\}$ kümesi bir aralıktır ve $K$, $y$'si bu aralıkta olan $(x, y)$ noktalarını içerir. Fubini teoremi gereğince aralığın uzunluğu hemen her $x$ için $0$'dır. Demek ki bu $x$'ler ve bütün $t \in J$ için $g(x, t) = g(x, t_0)$'dır. Afin fonksiyonu $x$'in iki değeri belirler. Demek ki iğnenin doğrusu bütün $t \in J$ için aynıdır ve süreklilik gereğince $e(t) = e(t_0)$'dır. Dolayısıyla $e$, $[0, 1]$ üzerinde yerel olarak sabittir ve bu yüzden sabittir.
:::

::: solution exr:hkk-kakeya-l1
1. $|f|$'nin bir ortalaması en çok $\lVert f \rVert_\infty$'dur. Aynı zamanda en çok $|T_\delta^e(a)|^{-1} \lVert f \rVert_1 = C \delta^{-(n-1)} \lVert f \rVert_1$'dir. Küre üzerindeki integral ikinci sınırı verir.

2. $f$, $0$ çevresindeki $\frac\delta2$ yarıçaplı yuvarın gösterge fonksiyonu olsun. $T_\delta^e(0)$ tüpü her $e$ için yuvarı içerir. Demek ki her $e$ için $K_\delta f(e) \ge c \, \delta^{-(n-1)} \lVert f \rVert_1$'dir.
:::

::: solution exr:hkk-lower
Kutupsal koordinatlarda
$$ \lVert f \rVert_2^2 = \pi\delta^2 \cdot \delta^{-2} + 2\pi \int_\delta^1 \frac{dr}{r} = \pi + 2\pi \log \frac1\delta . $$
$T_\delta^e(0)$'da $|t| \ge \delta$ olan $x = te + v$ için $|x| \le (t^2 + \frac{\delta^2}{4})^{1/2} \le \frac{\sqrt5}{2} |t| \le 1$'dir. Demek ki $f(x) \ge \frac{2}{\sqrt5 \, |t|}$'dir, çünkü bu sayı $\frac1\delta$'dan küçüktür. Tüp üzerindeki ortalama her $e$ için şunu verir:
$$ K_\delta f(e) \ge 2 \int_\delta^{1/2} \frac{2}{\sqrt5 \, t} \, dt = \frac{4}{\sqrt5} \log \frac{1}{2\delta} \ge \frac{2}{\sqrt5} \log \frac1\delta , $$
çünkü $\delta \le \frac14$ için $2\delta \le \delta^{1/2}$'dir. Demek ki $\lVert K_\delta f \rVert_{L^2(S^1)} \ge c \log \frac1\delta$ ve $\lVert f \rVert_2 \le C (\log \frac1\delta)^{1/2}$'dir. Oran en az $c (\log \frac1\delta)^{1/2}$'dir.
:::

::: solution exr:hkk-dimension
$B$ her yönde bir birim doğru parçası içersin ve $0 < s < s_0$ olsun. $\mathcal{H}^s(B) > 0$ olduğunu gösteririz. O zaman $\dim_H B \ge s$'dir ve lemma elde edilir. $\varepsilon = \frac{s_0 - s}{3}$ olsun ve $2^{-k_0} < \delta_\varepsilon$ olan bir $k_0$ seçin.

*Yuvarlar.* $U_1, U_2, \dots$, $B$'yi örten, çapları $d_i \le 2^{-k_0 - 1}$ olan boş olmayan kümeler ve $\eta > 0$ olsun. $d_i > 0$ ise $U_i$, yarıçapı $r_i = 2d_i$ olan bir açık yuvarın içindedir. $d_i = 0$ ise $r_i^s \le 2^{-i} \eta$ olan bir $r_i \le 2^{-k_0}$ yarıçapı alın. O zaman $\sum r_i^s \le 2^s \sum d_i^s + \eta$'dır. Demek ki öyle bir $c > 0$ bulmak yeter ki $B$'nin, $r_i \le 2^{-k_0}$ olan $B(x_i, r_i)$ açık yuvarlarıyla her örtüsü için $\sum r_i^s \ge c$ olsun.

*Tek bir ölçek.* $k > k_0$ için $I_k$, $2^{-k} < r_i \le 2^{-k+1}$ olan $i$'lerin kümesi olsun. $i \in I_k$ olmak üzere, $E_k$, $B(x_i, r_i)$ yuvarlarının birleşimi ve $E_k'$, $B(x_i, 2r_i)$ yuvarlarının birleşimi olsun. $\lambda_k = \frac{1}{2k^2}$ olsun ve $S_k$, bir $a$ için şunu sağlayan $e \in S^{n-1}$'lerin kümesi olsun:
$$ |\{ t \in [0, 1] : a + te \in E_k \}| > \lambda_k . $$
Sabit tutulan $a$ için sol taraf, Fatou lemması gereğince $e$'ye göre alttan yarı süreklidir, çünkü $E_k$ açıktır. Demek ki $S_k$ açıktır. Her $e$ için $B$ kümesi bu yönde bir birim doğru parçası içerir ve $E_k$'ler onu örter. Parçalarının $E_k$'lerdeki uzunluklarının toplamı en az $1$'dir, oysa $\sum_k \lambda_k \le \frac{\pi^2}{12} < 1$'dir. Demek ki her $e$ bir $S_k$'dedir. Dolayısıyla $c = \frac{6}{\pi^2} \sigma(S^{n-1})$ olmak üzere, $\sigma(S_k) \ge \frac{c}{k^2}$ olan bir $k$ vardır. Bu $k$'yi sabit tutarız.

*Sınır.* $\delta = 2^{-k}$, $e \in S_k$ ve $a$ yukarıdaki gibi olsun. $a + te \in E_k$ ve $|v| \le \frac\delta2$ ise $a + te + v \in E_k'$'dür, çünkü $i \in I_k$ için $\frac\delta2 < r_i$'dir. Demek ki merkezi $a + \frac e2$ olan tüpün ölçüsünün en az $\lambda_k$ payı $E_k'$'ndedir ve $K_\delta 1_{E_k'}(e) \ge \lambda_k$'dir. @eq:hkk-dimension varsayımı şunu verir:
$$ |E_k'| \ge c_\varepsilon \, 2^{-k(n - s_0 + \varepsilon)} \, \Big( \frac{1}{2k^2} \Big)^M \Big( \frac{c}{k^2} \Big)^M \ge c' \, 2^{-k(n - s_0 + 2\varepsilon)} , $$
çünkü $2^{\varepsilon k} k^{-4M}$'nin pozitif bir alt sınırı vardır. $m$, $I_k$'nin elemanlarının sayısı olsun. O zaman $|E_k'| \le C m 2^{-kn}$'dir, dolayısıyla $m \ge c \, 2^{k(s_0 - 2\varepsilon)}$'dur. Şunu elde ederiz:
$$ \sum_i r_i^s \ge m \, 2^{-ks} \ge c \, 2^{k(s_0 - 2\varepsilon - s)} = c \, 2^{k\varepsilon} \ge c . $$
$c$ sabiti $\varepsilon$, $n$ ve $M$'ye bağlıdır, ama örtüye bağlı değildir.
:::

::: solution exr:hkk-slices
$f, g \in \mathcal{S}(\mathbb{R}^{n-1})$, $\varphi(t) = e^{-t^2/p}$ ve $\psi(t) = e^{-t^2/p'}$ olsun. $\varepsilon > 0$ için $F(x) = \varepsilon^{1/p} f(x') \varphi(\varepsilon x_n)$ ve $G(x) = \varepsilon^{1/p'} g(x') \psi(\varepsilon x_n)$ olsun. $\int \varphi^p \, dt = \int \psi^{p'} \, dt = \int e^{-t^2} \, dt = \sqrt\pi$ olduğundan $\lVert F \rVert_p \lVert G \rVert_{p'} = \sqrt\pi \, \lVert f \rVert_p \lVert g \rVert_{p'}$'dir. $F$'nin dönüşümü $\varepsilon^{1/p - 1} \hat f(\xi') \hat\varphi(\frac{\xi_n}{\varepsilon})$'dur. Plancherel teoremi ve $\xi_n = \varepsilon\eta$ değişken değiştirmesi gereğince
$$ \int T_m F \, \overline{G} \, dx = \int_{\mathbb{R}^{n-1}} \int_{\mathbb{R}} m(\xi', \varepsilon\eta) \, \hat f(\xi') \, \overline{\hat g(\xi')} \, \hat\varphi(\eta) \, \overline{\hat\psi(\eta)} \, d\eta \, d\xi' . $$
Sol taraf en çok $\lVert m \rVert_{\mathcal{M}_p} \sqrt\pi \, \lVert f \rVert_p \lVert g \rVert_{p'}$'dir. $\varepsilon \to 0$ ve hemen her $\xi'$ için $m(\xi', \varepsilon\eta)$ çarpanı $m_0(\xi')$'ne yakınsar. $m$ fonksiyonu sınırlıdır, dolayısıyla baskın yakınsaklık uygulanır. Limit şudur:
$$ \int m_0 \, \hat f \, \overline{\hat g} \, d\xi' \int \hat\varphi \, \overline{\hat\psi} \, d\eta = \sqrt\pi \int T_{m_0} f \, \overline{g} \, dx' , $$
çünkü $\int \hat\varphi \, \overline{\hat\psi} \, d\eta = \int \varphi\psi \, dt = \int e^{-t^2} \, dt$'dir. $\sqrt\pi$ ile böleriz:
$$ \Big| \int T_{m_0} f \, \overline{g} \, dx' \Big| \le \lVert m \rVert_{\mathcal{M}_p} \lVert f \rVert_p \lVert g \rVert_{p'} \qquad (f, g \in \mathcal{S}(\mathbb{R}^{n-1})) . $$
Schwartz fonksiyonları $L^2 \cap L^p$'deki her fonksiyona iki normda da yaklaşır, $L^2 \cap L^{p'}$'ndeki her fonksiyona da öyle. Demek ki sınır bütün $f \in L^2 \cap L^p$ ve $g \in L^2 \cap L^{p'}$ için geçerlidir. @lem:hip-converse ile bu, $\lVert T_{m_0} f \rVert_p \le \lVert m \rVert_{\mathcal{M}_p} \lVert f \rVert_p$ verir.
:::

::: solution exr:hkk-tubes
1. $U$ birleşim olsun. Cauchy-Schwarz eşitsizliği ve @eq:hkk-overlap gereğince
$$ (N\delta)^2 = \Big( \int_U \sum_j 1_{T_j} \, dx \Big)^2 \le |U| \sum_{j, k} |T_j \cap T_k| \le |U| \cdot C N \delta \log \frac1\delta . $$

2. Bir doğrusal dönüşüm bütün alanları aynı çarpanla değiştirir ve ötelenmiş kopyaları korur. Demek ki $T$'yi, köşeleri $(-\frac12, 0)$, $(\frac12, 0)$ ve $(0, 1)$ olacak biçimde alabiliriz. $w = 2^{-k}$ olsun ve $u_j$, $j$'inci ince üçgenin tabanının $(x_j, 0)$ orta noktasından köşesine giden vektör olsun. Demek ki $u_j = (-x_j, 1)$ ve $1 \le |u_j| \le \frac{\sqrt5}{2}$'dir. $h = (1, 0)$ ile ince üçgen, şu noktaların paralelkenarını içerir:
$$ V_j - tu_j + sh , \qquad \tfrac12 \le t \le 1 , \quad |s| \le \tfrac w4 . $$
$n_j$, $u_j$'ye dik bir birim vektör olsun. O zaman $|\beta| \le \frac12$ olmak üzere $n_j = \pm |u_j| h + \beta u_j$'dir. Demek ki paralelkenar, $|\tau| \le \frac18$ ve $|\rho| \le \frac w8$ olan $V_j - \frac34 u_j + \tau \frac{u_j}{|u_j|} + \rho n_j$ noktalarını içerir. Bu, uzunluğu $\frac14$ ve genişliği $\frac w4$ olan bir dikdörtgendir. $4$ ile genleşme onu genişliği $\delta = w$ olan bir tüp yapar.

$i \ne j$ için $u_i$ ile $u_j$ arasındaki açının sinüsü $\frac{|x_i - x_j|}{|u_i| |u_j|} \ge \frac45 |i - j| w$'dir. Demek ki indisler birer atlanarak alınırsa yönlerin uzaklıkları en az $\delta$'dır. $N \ge \frac{1}{2\delta}$ tüple birinci madde, genleştirilmiş birleşimin alanının en az $\frac{c}{\log(1/\delta)} = \frac{c}{k \log 2}$ olduğunu gösterir. Genleşmenin $16$ çarpanı ve $|T| = \frac12$ yalnızca $c$'yi değiştirir.
:::

::: solution exr:hkk-partial-sums
$S_N f$'nin her $f$ için $L^p$'de yakınsadığını varsayın. @thm:omap-banach-steinhaus gereğince öyle bir $C$ sabiti vardır ki bütün $N$ ve $f$ için $\lVert S_N f \rVert_p \le C \lVert f \rVert_p$'dir. O zaman birim diskin gösterge fonksiyonunun bir $L^p$ çarpanı olduğunu gösteririz; bu, @thm:hkk-fefferman ile çelişir.

$f, g \in C_c^\infty(\mathbb{R}^2)$ olsun ve $N$, iki fonksiyon da $[-\frac N2, \frac N2]^2$ karesinin dışında $0$ olacak kadar büyük olsun. $F_N$, $[-\frac12, \frac12]^2$ üzerinde $f(Nx)$ olan periyodik fonksiyon ve $G_N$, aynı biçimde $g$ için olan fonksiyon olsun. Katsayıları $N^{-2} \hat f(\frac kN)$ ve $N^{-2} \hat g(\frac kN)$'dir. Normlar $\lVert F_N \rVert_p = N^{-2/p} \lVert f \rVert_p$ ve $\lVert G_N \rVert_{p'} = N^{-2/p'} \lVert g \rVert_{p'}$'dir. Demek ki
$$ \Big| N^{-4} \sum_{|k| \le N} \hat f \big( \tfrac kN \big) \, \overline{\hat g \big( \tfrac kN \big)} \Big| = \Big| \int_{\mathbb{T}^2} S_N F_N \, \overline{G_N} \, dx \Big| \le C N^{-2} \lVert f \rVert_p \lVert g \rVert_{p'} . $$
$N^2$ ile çarparız. O zaman sol taraf bir Riemann toplamıdır ve $N \to \infty$ için $\hat f \, \overline{\hat g}$'nin birim disk üzerindeki integraline yakınsar. $T$, sembolü diskin gösterge fonksiyonu olan operatörse bu integral $\int Tf \, \overline{g} \, dx$'tir. Demek ki
$$ \Big| \int Tf \, \overline{g} \, dx \Big| \le C \lVert f \rVert_p \lVert g \rVert_{p'} \qquad (f, g \in C_c^\infty(\mathbb{R}^2)) . $$
@exr:hkk-slices alıştırmasının çözümünün sonundaki gibi, yoğunluk ve @lem:hip-converse, $\lVert Tf \rVert_p \le C \lVert f \rVert_p$ verir. $p' = \infty$ için, bir basit $g$ fonksiyonuna, $L^2$'de, $|g|$ için olan aynı sınırı sağlayan pürüzsüz fonksiyonlarla yaklaşırız.
:::

::: solution exr:hkk-box
*Genişletme operatörü.* $\frac{2n}{n-1} < s < \infty$ olsun. @eq:hrs-restriction-conjecture gereğince küre üzerindeki bütün sınırlı $g$ Borel fonksiyonları için $\lVert Eg \rVert_s \le C \lVert g \rVert_\infty$'dur.

*Dalgalar.* $\delta > 0$ küçük olsun ve $e_1, \dots, e_N$, uzaklıkları en az $5\delta$ olan maksimal bir yön kümesi olsun. O zaman $N \ge c \, \delta^{-(n-1)}$'dir. $S_j = \{\xi \in S^{n-1} : |\xi - e_j| \le 2\delta\}$ takkeleri ayrıktır. $y_j \in \mathbb{R}^n$ noktaları için $g_j(\xi) = e^{-2\pi i y_j \cdot \xi} 1_{S_j}(\xi)$ olsun. O zaman $Eg_j(x) = E1_{S_j}(x - y_j)$'dir. $\delta$'nın yerinde $2\delta$ ile, @eq:hrs-knapp gereğince şu küme üzerinde $|Eg_j| \ge c \, \delta^{n-1}$'dir:
$$ P_j = \Big\{ y_j + \tau e_j + x' : |\tau| \le \frac{1}{24\delta^2} , \ x' \perp e_j , \ |x'| \le \frac{1}{24\delta} \Big\} . $$
$r_1, \dots, r_N$, @thm:hlp-khinchin teoremindeki Rademacher fonksiyonları olsun. Her $t$ için $g = \sum_j r_j(t) g_j$ fonksiyonu $|g| \le 1$'i sağlar. Demek ki $\int |\sum_j r_j(t) Eg_j|^s \, dx \le C$'dir. $t$ üzerinden integral alır, sırayı değiştirir ve Khinchin eşitsizliğini kullanırız:
$$ c \, \delta^{(n-1)s} \int \Big( \sum_j 1_{P_j} \Big)^{s/2} dx \le \int \Big( \sum_j |Eg_j|^2 \Big)^{s/2} dx \le C . $$
$12\delta^2$ ile genleşme $P_j$'yi, $e_j$ yönünde, uzunluğu $1$ ve genişliği $\delta$ olan bir $T_j$ tüpüne gönderir. Bunun $12\delta^2 y_j$ merkezi keyfîdir. $x$ üzerindeki integral, yenisinin $(12\delta^2)^{-n}$ katıdır. Bu, @eq:hkk-square-tubes sınırıdır.

*Küme.* $B$ sınırlı olsun ve her yönde bir birim doğru parçası içersin. $T_j$ için, $e_j$ yönündeki doğru parçasının çevresindeki tüpü alın. Bu tüp kapalı $\frac\delta2$ komşuluğu $B_\delta$'nın içindedir. $|T_j|$ ölçülerinin toplamı en az $c$'dir. $\frac s2 > 1$ üssüyle Hölder eşitsizliği şunu verir:
$$ c \le \int_{B_\delta} \sum_j 1_{T_j} \, dx \le |B_\delta|^{1 - 2/s} \, \big( C \, \delta^{2n - (n-1)s} \big)^{2/s} . $$
Demek ki $\kappa = \frac{2((n-1)s - 2n)}{s - 2}$ ile $|B_\delta| \ge c \, \delta^\kappa$'dır. Kenarı $\delta$ olan $N_\delta(B)$ ızgara küpü $B$ ile kesişiyorsa bunların merkezleri çevresindeki $(\sqrt n + 1)\delta$ yarıçaplı yuvarlar $B_\delta$'yı örter. Demek ki $N_\delta(B) \ge c \, \delta^{-n} |B_\delta| \ge c \, \delta^{\kappa - n}$'dir ve alt kutu sayma boyutu en az $n - \kappa$'dır. $s \to \frac{2n}{n-1}$ için $\kappa \to 0$'dır. Üst kutu sayma boyutu en çok $n$'dir. Demek ki ikisi de $n$'dir.
:::

::: solution exr:hkk-wolff
Bu çözümde $c$ ve $C$, $c_0$ ve $\theta_0$'a bağlıdır. $E = \bigcup T_j$ ve $A = \sum |T_j|$ olsun. O zaman $A \ge c$'dir ve yönler ayrılmış olduğundan $N \le C\delta^{-2}$'dir.

*İki tüp.* $x$ ve $x + h$, $T_j \cap T_k$'deyse $h$'nin $e_j$'ye ve $e_k$'ye dik parçaları en çok $\delta$'dır. Demek ki $|h| \sin\theta_{jk} \le C\delta$'dır ve
$$ |T_j \cap T_k| \le \frac{C\delta^3}{\delta + \theta_{jk}} . $$

*Bir gövde.* Cauchy-Schwarz eşitsizliği $A^2 \le |E| \sum_{j,k} |T_j \cap T_k|$ verir. Varsayım gereğince $\theta_{jk} \ge \theta_0$ olan çiftlerin toplamı en az $\frac{A^2}{2|E|}$'dir. Demek ki öteki indis üzerinden toplamın en az $\frac{A^2}{2N|E|} \ge \frac{c \, \delta^2}{|E|}$ olduğu bir tüp, *gövde* $T_0$, vardır. Her terim en çok $C\delta^3$'tür. Demek ki en az $m = \frac{c}{\delta |E|}$ tüp, gövdeyle en az $\theta_0$ açısıyla kesişir. Bu tüpler *kıllar*dır.

*Düzlemler.* $e_0$ gövdenin yönü ve $\ell$ ekseni olsun. $P_1, \dots, P_L$, $\ell$'den geçen düzlemler olsun, öyle ki $\ell$'den geçen her düzlem bunlardan biriyle en çok $\delta$ açısı yapsın, $L \le \frac C\delta$ olsun ve aralarındaki açılar en az $\frac\delta2$ olsun. $e$ yönündeki bir kıl, bir $p \in \ell$ noktasına uzaklığı en çok $\frac\delta2$ olan bir nokta içerir. Demek ki kıl, $p + \operatorname{span}(e_0, e)$ düzlemine en çok $C\delta$ uzaklığında ve bir $P_i$'ye en çok $C\delta$ uzaklığındadır. Onu bu $i$'ye atarız. $m_i$, $P_i$'nin kıllarının sayısı olsun, dolayısıyla $\sum m_i \ge m$'dir.

*Gövdeden uzakta.* $\rho = c \, \theta_0$ olsun ve $T_j'$, bir $T_j$ kılının $\ell$'ye uzaklığı en az $\rho$ olan parçası olsun. $T_j$'nin $\ell$'ye uzaklığı en çok $\rho$ olan parçasının uzunluğu en çok $\frac{C(\rho + \delta)}{\sin\theta_0}$'dır. Demek ki küçük bir $c$ ve küçük $\delta$ için $|T_j'| \ge \frac12 |T_j|$'dir. $\ell$'ye uzaklığı en az $\rho$ olan bir nokta, $P_i$ düzlemlerinin en çok $C$ tanesine en çok $C\delta$ uzaklığındadır. $E_i$, $P_i$'nin $T_j$ kılları için $T_j'$'lerin birleşimi olsun. Demek ki her nokta $E_i$ kümelerinin en çok $C$ tanesindedir ve $|E| \ge c \sum_i |E_i|$'dir.

*Tek bir düzlem.* $P_i$'nin kıllarının yönleri bir büyük çembere en çok $C\delta$ uzaklığındadır ve birbirlerine uzaklıkları en az $\delta$'dır. Demek ki sabit tutulan $j$ için, her $r \ge 0$ tam sayısında, bunların en çok $C$ tanesi için $\theta_{jk} \in [r\delta, (r+1)\delta)$'dır. @eq:hkk-overlap içindeki gibi, $|T_j \cap T_k|$'nin $P_i$'nin $k$ kılları üzerinden toplamı en çok $C\delta^2 \log \frac1\delta$'dır. Cauchy-Schwarz eşitsizliği şunu verir:
$$ (c \, m_i \delta^2)^2 \le |E_i| \cdot C m_i \delta^2 \log \frac1\delta , \qquad |E_i| \ge \frac{c \, m_i \delta^2}{\log \frac1\delta} . $$

*Son.* Bu sınırları toplarız:
$$ |E| \ge \frac{c \, m \, \delta^2}{\log \frac1\delta} \ge \frac{c \, \delta}{|E| \log \frac1\delta} . $$
Demek ki $|E|^2 \ge \frac{c \, \delta}{\log(1/\delta)}$'dır. Küçük olmayan $\delta$ için $|E| \ge |T_1|$ yeter.

[@wolff1995] kaynağındaki tam teorem açılar üzerine hiçbir varsayım gerektirmez ve $\mathbb{R}^n$'de ve her tüpün yalnızca bir parçasını içeren $E$ kümeleri için geçerlidir. İspatı küçük açıları bir ölçek değişikliğiyle ele alır. Bunu burada ispatlamıyoruz. Sonuç $\frac{n+2}{2}$ boyutunu ve $n = 3$ için $\frac52 = 3 - \frac12$'yi verir.
:::

::: solution exr:hkk-finite-fields
$V$, $F$ üzerinde $n$ değişkenli, derecesi en çok $q - 1$ olan bütün polinomların uzayı olsun. $i_1 + \dots + i_n \le q - 1$ olan $x_1^{i_1} \cdots x_n^{i_n}$ tek terimlileri bir tabandır, dolayısıyla $\dim V = \binom{q + n - 1}{n}$'dir.

$|K| < \dim V$ olduğunu varsayın. $x \in K$ için $P(x) = 0$ koşulları, $P$'nin katsayıları için $|K|$ doğrusal denklemdir. Demek ki $K$ üzerinde sıfır olan bir $P \in V$, $P \ne 0$ vardır. $d$ onun derecesi olsun. $K$ boş olmadığından $1 \le d \le q - 1$'dir. $P_d$, derecesi $d$ olan terimlerin toplamı olsun, dolayısıyla $P_d \ne 0$'dır.

$b \ne 0$ olsun ve $a$ varsayımdaki gibi olsun. $t \mapsto P(a + tb)$ polinomunun derecesi en çok $d < q$'dur ve $q$ tane $t \in F$ elemanının hepsinde $0$'dır. Demek ki bütün katsayıları $0$'dır. $t^d$'nin katsayısı $P_d(b)$'dir. Dolayısıyla bütün $b \ne 0$ için $P_d(b) = 0$'dır ve $d \ge 1$ olduğundan $P_d(0) = 0$'dır.

Ama her değişkendeki derecesi $q$'dan küçük olan bir $Q \ne 0$ polinomu $F^n$'nin tümünde sıfır olamaz. $n = 1$ için $q$'dan az sıfırı vardır. $n > 1$ için $Q = \sum_i Q_i(x_1, \dots, x_{n-1}) x_n^i$ yazarız. Bir $Q_i$, $0$ değildir ve tümevarım gereğince bir $(x_1, \dots, x_{n-1})$ noktasında $0$ değildir. O zaman $Q$, $x_n$'ye göre, $q$'dan az sıfırı olan, sıfırdan farklı bir polinomdur. Bu, $F^n$ üzerinde $P_d = 0$ olmasıyla çelişir.

Demek ki $|K| \ge \binom{q+n-1}{n} = \frac{q(q+1) \cdots (q + n - 1)}{n!} \ge \frac{q^n}{n!}$'dir.
:::

::: solution exr:hkk-search
`examples/N13/kakeya` paketinin `Search` fonksiyonunun ilk adımı $0.02$'dir ve adım $0.001$ toleransından küçük olmadığı sürece onu yarıya indirir, dolayısıyla son adım $0.00125$'tir. Alan $0.280 \, |T|$'den $0.250 \, |T|$'ye düşer; bu, $k = 6$ için $\frac{2}{k+2}$'dir. O zaman oranlar yaklaşık $0.862$, $0.870$, $0.823$, $0.810$, $0.705$ ve $0.710$'dur. @exr:hkk-best-ratio alıştırmasının oranları $\frac78$, $\frac67$, $\frac56$, $\frac45$, $\frac34$ ve $\frac23$'tür. İki liste birbirinden uzak değildir ve bu noktanın yakınında alan az değişir.

Arama orada durur, ama $\frac{2}{k+2}$ en küçük alan değildir. Bu, kulakları ayrıkmış gibi sayan sınırın en küçük değeridir. $k = 3$ ve $\frac23$, $\frac78$, $\frac23$ oranları için alan $\frac{1553}{3888} |T| = 0.3994 \, |T|$'dir, $\frac25 |T|$'den küçüktür. $k = 4$ ve $\frac45$, $\frac23$, $\frac{9}{10}$, $\frac23$ için $\frac{3731}{11250} |T| = 0.3316 \, |T|$'dir, $\frac13 |T|$'den küçüktür. $k = 6$ ve $0.856$, $0.760$, $0.945$, $0.660$, $0.894$, $0.681$ için yaklaşık $0.248 \, |T|$'dir. Bu oranlar için sınır $\frac{2}{k+2}$'den büyüktür, ama kulakların kesişimlerinin alanı bu farktan fazladır.
:::

::: solution exr:hkk-lean
$\frac{\log k}{k}$ oranı $0$'a yakınsar. $k \ge 1$ için $0 \le 1 - \frac{\log k}{k}$ ve $\big( 1 - \frac{\log k}{k} \big)^k \le e^{-\log k} = \frac1k$'dir. Demek ki birinci terim $0$ ile $\frac{1}{k^2}$ arasındadır.

```lean
import Mathlib.Analysis.Complex.Exponential
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Analysis.SpecialFunctions.Pow.Asymptotics
import Mathlib.Analysis.SpecificLimits.Basic

open Filter Topology Real

/-- For `α = 1 - log k / k`, the bound `α ^ (2k) + 2(1 - α)` of the tree tends to 0. -/
theorem tree_bound_tendsto : Tendsto
    (fun k : ℕ => (1 - log k / k) ^ (2 * k) + 2 * (1 - (1 - log k / k))) atTop (𝓝 0) := by
  have h1 : Tendsto (fun k : ℕ => log k / k) atTop (𝓝 0) :=
    isLittleO_log_id_atTop.tendsto_div_nhds_zero.comp tendsto_natCast_atTop_atTop
  have h2 : Tendsto (fun k : ℕ => (1 / (k : ℝ)) ^ 2) atTop (𝓝 0) := by
    simpa using (tendsto_one_div_atTop_nhds_zero_nat (𝕜 := ℝ)).pow 2
  have h3 : Tendsto (fun k : ℕ => (1 - log k / k) ^ (2 * k)) atTop (𝓝 0) := by
    refine squeeze_zero' (Eventually.of_forall fun k => ?_) ?_ h2
    · rw [pow_mul]
      positivity
    · filter_upwards [eventually_ge_atTop 1] with k hk
      have hk' : (0 : ℝ) < k := by exact_mod_cast hk
      have hle : log k ≤ k := (log_le_sub_one_of_pos hk').trans (by linarith)
      have hq : (0 : ℝ) ≤ 1 - log k / k := by
        rw [sub_nonneg, div_le_one hk']
        exact hle
      have he : (1 - log k / k) ^ k ≤ 1 / k := by
        calc (1 - log k / k) ^ k ≤ exp (-log k) := one_sub_div_pow_le_exp_neg hle
          _ = 1 / k := by rw [exp_neg, exp_log hk', one_div]
      calc (1 - log k / k) ^ (2 * k) = ((1 - log k / k) ^ k) ^ 2 := by rw [mul_comm, pow_mul]
        _ ≤ (1 / (k : ℝ)) ^ 2 := pow_le_pow_left₀ (pow_nonneg hq k) he 2
  simpa using h3.add (h1.const_mul 2)
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

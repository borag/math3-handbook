---
title: Simetrizasyon
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/02-isop-steiner.md
source_hash: "6e1d4e9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1'de Steiner simetrizasyonu bir kümeyi aynı hacimli simetrik bir kümeye dönüştürdü. Orada çapa ihtiyacımız vardı. Şimdi çevreyi inceliyoruz.

$\mathbb{R}^n$'nin bir noktasını $z \in \mathbb{R}^{n-1}$ ve $t \in \mathbb{R}$ olmak üzere $x = (z, t)$ biçiminde yazarız. $E$ ölçülebilir ve $|E| < \infty$ olsun. $E$'nin $z$ üzerindeki *kesiti* $E_z = \{ t : (z, t) \in E \}$ kümesidir ve $v(z) = |E_z|$ kesitin uzunluğudur. Tonelli teoremi gereğince $v$ ölçülebilirdir ve $\int v = |E|$ olur. $e_n$ yönündeki simetrizasyon şudur:
$$ E^s = \{ (z, t) : |t| < \tfrac12 v(z) \} . $$ {#eq:isop-symmetrization}
Bu, bir sıfır kümesi farkıyla @def:hcov-steiner ile tanımlanan kümedir. Başka bir yön için önce uzayı döndürürüz. @fig:isop-steiner, çeşitli yönlerdeki birkaç simetrizasyondan sonra bir çokgeni gösteriyor.

::: figure fig:isop-steiner {fig=n20-isop-steiner width=0.95}
Bir çokgen ve rastgele yönlerdeki bir, iki ve altı simetrizasyondan sonraki kümeler. Kesikli çizgi son simetrizasyonun eksenidir. Alan her seferinde aynıdır ve çevre azalır.
:::

## Kesitlerin bildikleri

Pürüzsüz bir küme için çevre, birim normal $\nu = (\nu', \nu_n)$ vektörünün uzunluğunun sınır üzerindeki integralidir. Sınırın $\mathbb{R}^{n-1}$ üzerine izdüşümü, $|\nu_n|$'yi $z$ üzerindeki sınır noktalarının sayısına dönüştürür. $\nu'$ kısmı $v$'nin değişimine aittir. Bu yüzden her iki sayıyı aynı vektör ölçüsünde toplarız. $h \in L^1(\mathbb{R}^{n-1})$ ve $v \in BV(\mathbb{R}^{n-1})$ için $(h \, dz, Dv)$, $\mathbb{R}^{n-1}$ üzerinde $\mathbb{R} \times \mathbb{R}^{n-1}$ değerli, birinci bileşeninin yoğunluğu $h$ olan ve öbür bileşenleri $Dv$'nin bileşenleri olan ölçü olsun.

::: lemma lem:isop-sections (Çevre ve kesitler)
$|E| < \infty$ ve $P(E) < \infty$ olsun ve $N(z) \in [0, \infty]$, $E_z$ kesitinin doğru üzerindeki çevresi olsun. O zaman $N$ ölçülebilirdir, $\int N \le P(E)$ ve $v \in BV(\mathbb{R}^{n-1})$ olur. Ayrıca:

1. Her $W \subset \mathbb{R}^{n-1}$ açık kümesi için $|(N \, dz, Dv)|(W) \le P(E; W \times \mathbb{R})$ olur.
2. $\{v > 0\}$ kümesinin ölçüsü sonludur ve $P(E^s) \le |(2 \cdot 1_{\{v > 0\}} \, dz, Dv)|(\mathbb{R}^{n-1})$ olur.
:::

::: proof
$E$'yi bir Borel kümesi olarak alabilir ve her yerde $v < \infty$ olduğunu varsayabiliriz, çünkü bir sıfır kümesini çıkarabiliriz.

*Madde 1.* $|\varphi| \le 1$ koşulunu sağlayan $\varphi \in C_c^1(\mathbb{R})$ fonksiyonları, $\sup |\varphi| + \sup |\varphi'|$ normu için ayrılabilir bir uzay oluşturur. $\varphi_1 = 0, \varphi_2, \varphi_3, \dots$ bu uzayda yoğun olsun ve $a_j(z) = \int_{E_z} \varphi_j' \, dt$ olsun. Bu fonksiyonlar ölçülebilirdir ve en çok $C_j v$ kadardır, dolayısıyla integrallenebilirdir. $|E_z| < \infty$ olduğu için türevlerin düzgün yakınsaklığı bu integrallerin yakınsaması için yeterlidir. Bu yüzden $N(z) = \sup_j a_j(z)$ olur ve $N$ ölçülebilirdir. $N_k = \max_{j \le k} a_j \ge 0$ olsun. Birleşimi $\mathbb{R}^{n-1}$ olan öyle ayrık ölçülebilir $A_1, \dots, A_k$ kümeleri vardır ki $N_k = a_j$ eşitliği $A_j$ üzerinde sağlanır.

$\eta \in C_c^1(W)$ ve $Y \in C_c^1(W; \mathbb{R}^{n-1})$ fonksiyonlarını $\eta \ge 0$ ve $\eta^2 + |Y|^2 \le 1$ olacak şekilde alalım. $g_j = 1_{A_j} * \rho_\varepsilon$ olsun. Böylece $g_j \ge 0$ ve $\sum_j g_j = 1$ olur. $\chi \in C_c^1(\mathbb{R})$ fonksiyonu $0 \le \chi \le 1$ koşulunu ve $\chi = 1$ eşitliğini $[-1, 1]$ üzerinde sağlasın. Şu alanı ele alalım:
$$ X(z, t) = \Big( \chi \big( \tfrac tR \big) Y(z) , \ \eta(z) \sum_{j \le k} g_j(z) \varphi_j(t) \Big) $$ {#eq:isop-test-field}
Bu alan $C_c^1(W \times \mathbb{R}; \mathbb{R}^n)$ uzayındadır ve $|X| \le 1$ olur. Bu yüzden şunu elde ederiz:
$$ P(E; W \times \mathbb{R}) \ge \int_E \operatorname{div} X = \int_W \int_{E_z} \chi \big( \tfrac tR \big) \operatorname{div} Y \, dt \, dz + \int_W \eta \sum_{j \le k} g_j a_j \, dz . $$
$R \to \infty$ olsun. Sonra $\varepsilon \to 0$ limitini, hemen her yerde $g_j \to 1_{A_j}$ olan bir dizi boyunca alalım ve en sonunda $k \to \infty$ olsun. Yakınsaklık teoremleri şunu verir:
$$ P(E; W \times \mathbb{R}) \ge \int_W v \operatorname{div} Y \, dz + \int_W \eta N \, dz . $$ {#eq:isop-sections}
$\eta = 0$ alınca $v \in BV(\mathbb{R}^{n-1})$ olduğunu, $Y = 0$ alınca da $\int N \le P(E)$ olduğunu görürüz. Böylece @eq:isop-sections eşitsizliğinin sağ tarafı, $(\eta, Y)$'nin $\lambda = (N \, dz, -Dv)$ vektör ölçüsüne göre integralidir. @eq:hcov-variation-sup gereğince $|\lambda|(W)$ sayısı, $\int \psi \cdot d\lambda$ integralinin $|\psi| \le 1$ koşulunu sağlayan bütün $\psi \in C_c(W; \mathbb{R}^n)$ üzerinden supremumudur. $\psi$'nin birinci bileşeninin yerine mutlak değerini koyarsak integral azalmaz. Bir yumuşatma $\psi$'yi pürüzsüz yapar. Bu yüzden ispattaki $(\eta, Y)$ ikilileri supremumun tamamını verir. Dolayısıyla $|\lambda|(W) \le P(E; W \times \mathbb{R})$ olur ve $|\lambda| = |(N \, dz, Dv)|$ eşitliği geçerlidir.

*Madde 2.* $0 < v(z) < \infty$ ise ne $E_z$ ne de tümleyeni bir sıfır kümesidir. Bu yüzden @prop:fper-line gereğince $N(z) \ge 2$ ve $|\{v > 0\}| \le \frac12 P(E)$ olur. $g = 1_{\{v > 0\}}$ ve $\lambda_2 = (2g \, dz, Dv)$ yazalım.

Önce $w \ge 0$, $\mathbb{R}^{n-1}$ üzerinde kompakt destekli bir Lipschitz fonksiyonu olsun ve $E_w = \{ |t| < \frac12 w(z) \}$ olsun. Şunu gösterelim:
$$ P(E_w) \le \int_{\{w > 0\}} \sqrt{4 + |\nabla w|^2} \, dz . $$ {#eq:isop-two-graphs}
$X = (X', X_n) \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$ ve $|X| \le 1$ olsun. $I(z) = \int_{-w/2}^{w/2} X'(z, t) \, dt$ alanı kompakt destekli ve Lipschitz'dir, bu yüzden $\int \operatorname{div} I = 0$ olur. $X$'in $(z, \pm \frac12 w(z))$ noktalarındaki değerleri için $X^\pm$ yazarız. Uçları hareket eden bir integralin türevi şunu verir:
$$ \int_{E_w} \operatorname{div} X = \int_{\{w > 0\}} \Big( X_n^+ - X_n^- - \tfrac12 \nabla w \cdot (X'^+ + X'^-) \Big) \, dz . $$
İki işaretin her birinin katkısı en çok $\sqrt{1 + \frac14 |\nabla w|^2}$ olur. Bu, @eq:isop-two-graphs eşitsizliğini ispatlar.

Şimdi $v_\varepsilon = v * \rho_\varepsilon$ ve $g_\varepsilon = g * \rho_\varepsilon$ olsun ve $\delta > 0$ sayısını sabit tutalım. $v$ integrallenebilir olduğu için pürüzsüz $v_\varepsilon$ fonksiyonu sonsuzda $0$'a yakınsar. Bu yüzden $w = (v_\varepsilon - \delta)^+$ kompakt destekli ve Lipschitz'dir ve $\nabla w = \nabla v_\varepsilon$ eşitliği $\{v_\varepsilon > \delta\}$ üzerinde geçerlidir. $(2 g_\varepsilon, \nabla v_\varepsilon)$ fonksiyonu $\lambda_2$'nin yumuşatılmasıdır, bu yüzden uzunluğunun integrali en çok $|\lambda_2|(\mathbb{R}^{n-1})$ olur. $\{v_\varepsilon > \delta\}$ üzerinde $g_\varepsilon$'den $1$'e geçmenin bedeli en çok $2(1 - g_\varepsilon) = 2(1 - g) + 2(g - g_\varepsilon)$ olur. Dolayısıyla şu geçerlidir:
$$ P(E_w) \le |\lambda_2|(\mathbb{R}^{n-1}) + 2 \, |\{v_\varepsilon > \delta, \, v = 0\}| + 2 \int |g - g_\varepsilon| \, dz . $$
Ortadaki terim en çok $\frac2\delta \int |v_\varepsilon - v|$ kadardır. Bu yüzden $\varepsilon \to 0$ için son iki terim $0$'a yakınsar. $E_w \Delta E_{w'}$ kümesinin hacmi $\int |w - w'|$ olur. Bu yüzden @prop:fper-semicontinuous gereğince $E_{(v - \delta)^+}$ kümesinin çevresi en çok $|\lambda_2|(\mathbb{R}^{n-1})$ olur. $\delta \to 0$ olsun ve yarı sürekliliği yeniden kullanalım.
:::

## Teorem

::: theorem thm:isop-steiner (Simetrizasyon ve çevre)
$E \subset \mathbb{R}^n$ ölçülebilir ve $|E| < \infty$ olsun. O zaman $|E^s| = |E|$ ve $P(E^s) \le P(E)$ olur. $P(E^s) = P(E) < \infty$ ise $v(z) > 0$ koşulunu sağlayan hemen her $z$ için $E_z$ kesiti, bir sıfır kümesi farkıyla bir aralıktır.
:::

::: proof
Hacimler Tonelli teoremi gereğince eşittir. $P(E) < \infty$ olsun. Her bileşenin pozitif ve negatif kısmı için Lebesgue ayrışımını (@thm:radn-lebesgue-decomposition) kullanırız. Böylece $p \in L^1(\mathbb{R}^{n-1}; \mathbb{R}^{n-1})$ ve bir sıfır kümesi üzerinde yaşayan bir $\mu$ ölçüsü ile $Dv = p \, dz + \mu$ olur. Bu, $h \in L^1$ için şunu verir:
$$ |(h \, dz, Dv)|(\mathbb{R}^{n-1}) = \int \sqrt{h^2 + |p|^2} \, dz + |\mu|(\mathbb{R}^{n-1}) . $$ {#eq:isop-variation-pair}
$h_0 = 2 \cdot 1_{\{v > 0\}}$ olsun. $N \ge h_0$ olur, çünkü $N(z) \ge 2$ eşitsizliği $v(z) > 0$ için geçerlidir. Bu yüzden @lem:isop-sections ve @eq:isop-variation-pair şunu verir:
$$ P(E) - P(E^s) \ge \int \Big( \sqrt{N^2 + |p|^2} - \sqrt{h_0^2 + |p|^2} \Big) \, dz \ge 0 . $$ {#eq:isop-steiner-gap}
$P(E) = P(E^s)$ ise $N = 2$ eşitliği $\{v > 0\}$ üzerinde hemen her yerde geçerlidir. @prop:fper-line gereğince doğru üzerinde çevresi $2$, uzunluğu sonlu ve pozitif olan bir küme, bir sıfır kümesi farkıyla bir aralıktır.
:::

::: example ex:isop-kept-perimeter (Çevre aynı kalabilir)
Düzlemde $E = ([0, 1] \times [0, 1]) \cup ([1, 2] \times [y, y + 2])$ ve $-1 \le y \le 0$ olsun ve düşey yönde simetrizasyon yapalım. Her düşey doğru $E$'yi bir doğru parçasında keser. Yatay kenarların toplam uzunluğu $4$'tür. Düşey kenarların uzunlukları $1$ ve $2$'dir ve iki dikdörtgen arasındaki basamak $|y| + |y + 2 - 1| = 1$ verir. Bu yüzden $P(E) = 8$ olur. $E^s$ kümesi, sınırı farkıyla, $[0, 1] \times [-\frac12, \frac12]$ ile $[1, 2] \times [-1, 1]$ kümelerinin birleşimidir ve bir kaydırmadan sonra $y = -\frac12$ durumudur. Bu yüzden $P(E^s) = 8$ de geçerlidir. $y = 0$ için $E$ kümesi L harfi biçimindedir ve hiçbir yatay doğru simetri ekseni değildir.

$y = \frac12$ için basamak $\frac12 + \frac32 = 2$ verir, bu yüzden $P(E) = 9$ olur. Bütün kesitler doğru parçasıdır ve çevre yine de $8$'e iner. Demek ki @thm:isop-steiner içindeki koşul eşitlik için gereklidir ama yeterli değildir.
:::

Köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan dik üçgenin çevresi $2 + \sqrt2 = 3.414$ olur. Düşey simetrizasyon, köşeleri $(0, \pm\frac12)$ ve $(1, 0)$ olan üçgendir. Bunun çevresi $1 + \sqrt5 = 3.236$ olur. Aynı alanlı diskin çevresi $\sqrt{2\pi} = 2.507$ olur. Demek ki bir simetrizasyon daha iyi bir küme verir ama en iyisini hemen vermez.

::: check chk:isop-steiner
1. Yarıçapı $1$ olan iki ayrık disk üst üste duruyor. $N(z)$ hangi sayıdır ve $E^s$ kümesinin çevresi nedir?
2. Aynı iki disk, izdüşümleri ayrık olacak şekilde yan yana duruyor. $E^s$ nedir?
3. @lem:isop-sections içindeki madde 2'nin ispatı, $\{v > 0\}$ kümesinin ölçüsünün sonlu olduğunu nerede kullanır?
:::

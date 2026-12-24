---
title: Yaklaşım ve kompaktlık
source: content/N20-geometric-measure-theory/06-finite-perimeter/03-fper-compactness.md
source_hash: "e97cea8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çevreleri sınırlı olan bir dizinin bir limiti olmalıdır. Pürüzsüz fonksiyonlar, Rellich ve Kondrachov teoremi gereğince bu özelliği taşır. Bunu kullanmak için bir BV fonksiyonunun yerine, değişimi onunkiyle neredeyse aynı olan pürüzsüz fonksiyonlar koyarız.

::: theorem thm:fper-approximation (Pürüzsüz fonksiyonlarla yaklaşım)
$u \in L^1_{\mathrm{loc}}(U)$ ve $|Du|(U) < \infty$ olsun. Öyle $u_h \in C^\infty(U)$ fonksiyonları vardır ki
$$ \int_U |u_h - u| \, dx \to 0 \qquad \text{ve} \qquad \int_U |\nabla u_h| \, dx \to |Du|(U) . $$ {#eq:fper-strict}
$u \in BV(U)$ ise $u_h \in W^{1,1}(U)$ olur.
:::

$u$ fonksiyonunun $U$'nun sınırı yakınında integrallenebilir olması gerekmez. Bu yüzden orada küçülen bir yarıçapla yumuşatırız. Kesme fonksiyonlarının gradyanları büyüktür ve ispat, bu terimlerin birbirini götürdüğünü gösterir.

::: proof
$\varepsilon > 0$ olsun. Birleşimi $U$ olan ve $|Du|(U \setminus \overline{U_1}) < \varepsilon$ koşulunu sağlayan $U_1 \Subset U_2 \Subset \dots$ açık kümelerini seçelim. $V_1 = U_2$ ve $j \ge 2$ için $V_j = U_{j+1} \setminus \overline{U_{j-1}}$ olsun. Bu kümeler $U$'yu örter ve her nokta bunların en çok ikisinde bulunur. $\zeta_j \in C_c^\infty(V_j)$, $\zeta_j \ge 0$ fonksiyonları, $U$ üzerinde $\sum_j \zeta_j = 1$ olan bir birimin ayrışımı olsun.

$\rho_\delta$ çift bir yumuşatıcı olsun. $\delta_j > 0$ sayısını o kadar küçük seçelim ki $\rho_{\delta_j} * (u \zeta_j)$ fonksiyonunun desteği $V_j$ içinde olsun ve şunlar sağlansın:
$$ \int_U |\rho_{\delta_j} * (u \zeta_j) - u \zeta_j| \, dx < 2^{-j} \varepsilon , \qquad \int_U |\rho_{\delta_j} * (u \nabla \zeta_j) - u \nabla \zeta_j| \, dx < 2^{-j} \varepsilon . $$ {#eq:fper-small-errors}
$v = \sum_j \rho_{\delta_j} * (u \zeta_j)$ olsun. Her noktanın yakınında toplamın sonlu sayıda terimi vardır, dolayısıyla $v \in C^\infty(U)$ ve $\int_U |v - u| < \varepsilon$ olur.

*Değişim.* $X \in C_c^\infty(U; \mathbb{R}^n)$, $|X| \le 1$ olsun ve $\zeta_j$'nin desteğinin bir komşuluğunda $X_j = \rho_{\delta_j} * X$ olsun. Yumuşatıcı çifttir. Dolayısıyla şu elde edilir:
$$ \begin{aligned} \int_U v \operatorname{div} X \, dx &= \sum_j \int_U u \, \zeta_j \operatorname{div} X_j \, dx \\ &= \sum_j \int_U u \operatorname{div} (\zeta_j X_j) \, dx - \sum_j \int_U X \cdot \big( \rho_{\delta_j} * (u \nabla \zeta_j) \big) \, dx . \end{aligned} $$ {#eq:fper-split-variation}
Yalnızca sonlu sayıda terim $0$'dan farklıdır, çünkü $X$'in desteği kompakttır. $\sum_j \nabla \zeta_j = 0$ eşitliği geçerlidir. Bu yüzden her terimde $u \nabla \zeta_j$ çıkarırsak son toplam değişmez ve @eq:fper-small-errors gereğince en çok $\varepsilon$ olur. İlk toplamda $|\zeta_1 X_1| \le 1$ olur ve $j = 1$ terimi en çok $|Du|(U)$'dur. Öteki terimler en çok $\sum_{j \ge 2} |Du|(V_j) \le 2 |Du|(U \setminus \overline{U_1}) < 2\varepsilon$ olur. Hepsi birlikte $\int_U |\nabla v| \le |Du|(U) + 3\varepsilon$ verir.

$\varepsilon = \frac1h$ için bu, $\limsup_h \int_U |\nabla u_h| \le |Du|(U)$ koşulunu sağlayan $u_h$ fonksiyonlarını verir. Alt limit, @prop:fper-semicontinuous gereğince en az $|Du|(U)$'dur.
:::

@eq:fper-strict içindeki yakınsaklığa *kesin* yakınsaklık deriz. Bu, bir normda yakınsaklıktan daha zayıftır. Cantor'un $c$ fonksiyonu ve pürüzsüz $u_h$ fonksiyonları için $Dc - Du_h$ ölçüsünün, bir sıfır kümesi üzerinde $Du_h$'nin götüremediği bir parçası vardır. Bu yüzden her $h$ için $|D(c - u_h)|(0, 1) \ge |Dc|(0, 1) = 1$ olur. $\int |\nabla u| < \infty$ koşulunu sağlayan pürüzsüz fonksiyonlar $\int_U |u| + |Du|(U)$ normuna göre yoğun değildir. Bir yarı uzay da aynı şeyi gösterir.

::: theorem thm:fper-compactness (Kompaktlık)

1. $u_h \in BV_{\mathrm{loc}}(U)$ fonksiyonları şunu sağlasın:
$$ \sup_h \Big( \int_V |u_h| \, dx + |Du_h|(V) \Big) < \infty \qquad \text{her küme için: } V \Subset U . $$ {#eq:fper-bounded}
O zaman öyle bir alt dizi ve öyle bir $u \in BV_{\mathrm{loc}}(U)$ vardır ki bu alt dizi boyunca $L^1_{\mathrm{loc}}(U)$ içinde $u_h \to u$ ve zayıf yıldız anlamında $Du_h \to Du$ olur.
2. $E_h$ kümeleri her $V \Subset U$ için $\sup_h P(E_h; V) < \infty$ koşulunu sağlasın. O zaman bir alt dizi, $L^1_{\mathrm{loc}}(U)$ içinde, $U$'da yerel sonlu çevreli bir $E$ kümesine yakınsar.
3. Bütün $E_h$ kümeleri aynı $B(0, R)$ yuvarının içinde bulunsun ve $\sup_h P(E_h) < \infty$ olsun. O zaman öyle bir alt dizi ve öyle bir $E \subset B(0, R)$ kümesi vardır ki bu alt dizi boyunca $|E_h \Delta E| \to 0$ ve $P(E) \le \liminf_h P(E_h)$ olur.
:::

::: proof
*Madde 1.* $B \Subset U$ bir yuvar olsun. @thm:fper-approximation gereğince $\int_B |v_h - u_h| < \frac1h$ ve $\int_B |\nabla v_h| \le |Du_h|(B) + 1$ koşullarını sağlayan $v_h \in C^\infty(B) \cap W^{1,1}(B)$ fonksiyonları vardır. Dolayısıyla $(v_h)$, $W^{1,1}(B)$ içinde sınırlıdır. Bir yuvar bir Lipschitz bölgesidir ve $W^{1,1}(B)$'nin $L^1(B)$ içine gömülmesi @thm:esm-rellich-kondrachov gereğince kompakttır. Demek ki $(v_h)$'nin bir alt dizisi $L^1(B)$ içinde yakınsar ve $(u_h)$'nin aynı alt dizisi de yakınsar. Sayılabilir sayıda $B \Subset U$ yuvarı $U$'yu örter ve her kompakt küme bunların sonlu sayıdasının birleşiminde bulunur. Bir köşegen dizi, $L^1_{\mathrm{loc}}(U)$ içinde bir $u$ fonksiyonuna yakınsar. @prop:fper-semicontinuous gereğince $u \in BV_{\mathrm{loc}}(U)$ ve zayıf yıldız anlamında $Du_h \to Du$ olur.

*Madde 2.* $1_{E_h}$ fonksiyonları @eq:fper-bounded koşulunu sağlar. Bu alt dizinin de bir alt dizisi hemen her yerde yakınsar, dolayısıyla limit hemen her yerde yalnızca $0$ ve $1$ değerlerini alır. Bu limit, bir $E$ kümesi için $1_E$'dir.

*Madde 3.* Madde 2'yi $U = \mathbb{R}^n$ ile kullanalım. Burada bir sıfır kümesi farkıyla $E_h \Delta E \subset B(0, R)$ olur, dolayısıyla $|E_h \Delta E| \to 0$. Son eşitsizlik @prop:fper-semicontinuous ile verilir.
:::

::: example ex:fper-escape (Kompaktlığı yitirmenin üç yolu)
*Kütle sonsuza gidebilir.* $E_h = B(h e_1, 1)$ yuvarlarının hepsinin çevresi aynıdır. Bunlar $L^1_{\mathrm{loc}}(\mathbb{R}^n)$ içinde $\emptyset$ kümesine yakınsar, ama $|E_h \Delta \emptyset| = \omega_n$ olur. Bu yüzden madde 3, bütün kümeleri içeren ortak bir yuvar gerektirir.

*Çevre sınıra gidebilir.* $U$ düzlemdeki birim disk olsun. Büyük $h$ için $E_h$, $U$ içinde yarıçapı $\frac{1}{4h^2}$ olan $h^3$ ayrık diskten oluşsun ve her birinin $\partial U$'ya uzaklığı $\frac1h$'den küçük olsun. Bunlar için yer vardır, çünkü genişliği $\frac1h$ olan halkanın alanı yaklaşık $\frac{2\pi}{h}$'dir. $V \Subset U$ için, büyük $h$ değerlerinde $P(E_h; V) = 0$ olur ve $E_h \to \emptyset$. Ama $P(E_h; U) = \frac{\pi h}{2} \to \infty$ olur. Her $V \Subset U$ için bir sınır, $U$ için bir sınırdan daha zayıftır.

*Kümeler salınabilir.* $E_h = \{ x \in (0, 1) : \sin(2\pi h x) > 0 \}$ kümelerinin $(0, 1)$ içindeki çevresi $2h - 1$'dir. Hiçbir alt dizi yakınsamaz, çünkü bütün $a < b$ için $\int_a^b 1_{E_h} \to \frac{b - a}{2}$ olur ve bir limit $\frac12$ değerlerini alırdı. Çevre üzerindeki sınır bunu dışlar.
:::

::: check chk:fper-compactness
1. @thm:fper-approximation ispatındaki hangi eşitsizlik, her noktanın $V_j$ kümelerinin en çok ikisinde bulunmasını gerektirir?
2. Bir $E$ yarı uzayı ve $U = B(0, 1)$ için $u_h$, $1_E$'ye @eq:fper-strict içindeki gibi yaklaşsın. $\int_U |\nabla u_h|$ integralinin limiti nedir?
3. @thm:fper-compactness içindeki madde 2 neden $\int_V |u_h|$ için bir sınır gerektirmez?
:::

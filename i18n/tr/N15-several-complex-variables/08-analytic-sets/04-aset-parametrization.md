---
title: "Yerel parametreleme"
source: content/N15-several-complex-variables/08-analytic-sets/04-aset-parametrization.md
source_hash: "33a30aa7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$w^2 = z^3$ sivri noktalı eğrisinin küçük her $z \ne 0$ üzerinde iki noktası, $0$ üzerinde bir noktası vardır. $z \ne 0$ olan yerde iki nokta, yerel olarak, $z$'nin iki holomorf fonksiyonunun değerleridir. Bu kısım, her indirgenemez filizin böyle bir betimlemesi olduğunu gösterir: bir $\mathbb{C}^d$'nin açık bir kümesi üzerinde, sonlu sayıda yaprakla. Birden çok denklem gerektiren bir eğriyle başlıyoruz.

::: example ex:aset-space-curve (Uzayda bir eğri)
$A$, $t \mapsto (t^3, t^4, t^5)$'in $\mathbb{C}^3$'teki görüntüsü ve $\mathfrak{p} = \mathcal{I}(A_0)$ olsun. Bu, $f \mapsto f(t^3, t^4, t^5)$'in çekirdeğidir, dolayısıyla bir asal idealdir. Elemanlarından üçü şunlardır:
$$ f_1 = z_2^2 - z_1z_3 , \quad f_2 = z_2z_3 - z_1^3 , \quad f_3 = z_3^2 - z_1^2z_2 . $$ {#eq:aset-space-curve}
Bunlar $\mathfrak{p}$'yi üretir. $I = (f_1, f_2, f_3)$ olsun. $I$ modülünde $z_2^3 = z_1z_2z_3 = z_1^4$ ve $z_3^3 = z_1^2z_2z_3 = z_1^5$'tir. Demek ki $I$ şu Weierstrass polinomlarını içerir:
$$ W_2 = z_2^3 - z_1^4 , \qquad W_3 = z_3^3 - z_1^5 . $$ {#eq:aset-curve-weierstrass}
Bunlara, önce $z_3$'e, sonra $z_2$'ye göre böleriz. Demek ki her filiz $I$ modülünde, katsayıları $z_1$'e göre filizlerin $\mathcal{O}_1$ halkasında olan, $z_2, z_3$'e göre bir polinomdur. $f_i$'leri kullanarak $z_2^2$, $z_2z_3$ ve $z_3^2$'nin yerine $I$ modülündeki eşitlerini koyarız. Geriye $a, b, c \in \mathcal{O}_1$ ile $a + bz_2 + cz_3$ kalır. Bu $\mathfrak{p}$'deyse
$$ a(t^3) + b(t^3) \, t^4 + c(t^3) \, t^5 = 0 . $$
Üç terimdeki üslerin 3 modülündeki kalanları farklıdır, dolayısıyla $a = b = c = 0$'dır. O hâlde $\mathfrak{p} = I$'dır.

Şimdi eğriye, @fig:aset-cover içindeki gibi, $z_1$-ekseninden bakın. $z_1 \ne 0$ üzerinde üç nokta vardır: $t^3 = z_1$'in her $t$ kökü için bir tane. $z_2 = t^4$ koordinatının üç noktadaki değerleri farklıdır. Demek ki $z_2$, $W_2(z_1, \cdot)$'nin bir köküdür ve noktayı belirler: $z_3 = z_2^2/z_1$.
:::

::: figure fig:aset-cover {fig=n15-aset-cover width=1.0 panels=2}
@ex:aset-space-curve içindeki eğri, $|z_1| < 1$ diski üzerinde. Solda: $\frac12$'nin çevresinde küçük bir $U'$ diski. Sağda: $U'$'nin noktaları üzerindeki $z_2$ değerleri. Bunlar, her yaprak için bir tane olmak üzere, üç küçük bölgeyi doldurur. $z_1 \to 0$ iken üçü de $0$'da birleşir.
:::

Genel olarak iyi koordinatlara ihtiyacımız vardır. Bu kısımda, $0 \le d \le n$ olan bir $d$ sayısı için, $z' = (z_1, \dots, z_d)$ ve $z'' = (z_{d + 1}, \dots, z_n)$'dir; $\mathcal{O}_d$ ise $z'$'ye göre filizlerin halkasıdır.

::: lemma lem:aset-coordinates (Bir asal ideal için koordinatlar) {lean="none: rests on thm:wprp-noether"}
$\mathfrak{p} \subseteq \mathcal{O}_n$ bir asal ideal, $R = \mathcal{O}_n/\mathfrak{p}$ ve $d = \dim R$ olsun. $x_j \in R$, $z_j$'nin sınıfı olsun.

1. Birim dönüşüme istediğimiz kadar yakın, doğrusal bir koordinat değişiminden sonra $\mathcal{O}_d \to R$ birebirdir ve $R$, $\mathcal{O}_d$ üzerinde sonlu üreteçli bir modüldür. $d = n$ için $\mathfrak{p} = 0$'dır.
2. Koordinatlar 1. maddedeki gibi ve $d < n$ olsun. $K$ ve $L$, $\mathcal{O}_d$ ve $R$'nin kesirler cisimleri ve $k = [L : K]$ olsun. $z_{d + 1}$'in yerine, istediğimiz kadar küçük uygun $c_j$ sabitleriyle, $z_{d + 1} + \sum_{j > d + 1} c_jz_j$ koyarsak $L = K(x_{d + 1})$'dir. Her $j > d$ için $x_j$'nin $K$ üzerindeki $W_j$ minimal polinomu $\mathcal{O}_d[z_j]$'de bir Weierstrass polinomudur ve $W_j \in \mathfrak{p}$'dir. $W_{d + 1}$'in derecesi $k$'dir.
3. 2\. maddenin koordinatlarında $\delta \in \mathcal{O}_d$, $W_{d + 1}$'in diskriminantı olsun. O zaman $\delta \ne 0$'dır. Her $g \in \mathcal{O}_n$ için, derecesi $k$'den küçük ve şunu sağlayan tam olarak bir $G \in \mathcal{O}_d[t]$ polinomu vardır:
$$ \delta \, g - G(z_{d + 1}) \in \mathfrak{p} . $$ {#eq:aset-primitive}
:::

::: proof
1. Birinci cümle @thm:wprp-noether teoremidir. $d = n$ için $\mathcal{O}_n \to \mathcal{O}_n/\mathfrak{p}$ dönüşümü birebirdir, dolayısıyla $\mathfrak{p} = 0$'dır.

2. *$W_j$ polinomları.* $j > d$ olsun. $R$, $\mathcal{O}_d$ üzerinde sonlu olduğundan $x_j$ elemanı monik bir $F \in \mathcal{O}_d[t]$ polinomunun bir sıfırıdır (@thm:intx-integral-criteria). @lem:wprp-hensel gereğince, $F_0$ bir Weierstrass polinomu ve $F_1(0, 0) \ne 0$ olmak üzere, $F = F_0F_1$'dir. Demek ki $F_1(z', z_j)$, $\mathcal{O}_n$'nin tersinir bir elemanıdır ve $F_0(z', z_j) \in \mathfrak{p}$'dir. $\mathcal{O}_d$ halkası faktöriyeldir, dolayısıyla $F_0$, $\mathcal{O}_d[t]$'de indirgenemez monik polinomların bir çarpımıdır. @lem:wprp-factors gereğince bunlar Weierstrass polinomlarıdır. $\mathfrak{p}$ asal olduğundan bunlardan biri, $W_j$, için $W_j(x_j) = 0$'dır. @prop:pring-irreducible-over-fraction-field gereğince $W_j$, $K$ üzerinde indirgenemezdir, dolayısıyla minimal polinomdur.

   *İlkel eleman.* Bir $g$ filizini $W_n$'ye, sonra kalanın katsayılarını $W_{n - 1}$'e böler ve böyle devam ederiz. Bu şunu gösterir:
   $$ \mathcal{O}_n = \mathcal{O}_d[z_{d + 1}, \dots, z_n] + (W_{d + 1}, \dots, W_n) . $$ {#eq:aset-successive-division}
   Demek ki $L = K(x_{d + 1}, \dots, x_n)$'dir. Karakteristik $0$'dır. @thm:sepn-primitive-element gereğince, sonlu sayıda $c$ dışında bütün $c \in \mathbb{C}$ için, $K(\alpha, \beta) = K(\alpha + c\beta)$'dır. Bunu $x_{d + 1}$ ve $x_{d + 2}$'ye, sonra yeni elemana ve $x_{d + 3}$'e uygularız ve böyle devam ederiz. Değişim $z'$'ye dokunmaz, dolayısıyla 1. madde doğru kalır. Yukarıdaki akıl yürütme yeni koordinat için $W_{d + 1}$'i verir. Derecesi $[K(x_{d + 1}) : K] = k$'dir.

3. $W_{d + 1}$, karakteristiği $0$ olan bir cisim üzerinde indirgenemezdir, dolayısıyla $K$'nin bir genişlemesinde $k$ farklı $\alpha_1, \dots, \alpha_k$ kökü vardır (@thm:sepn-multiple-root) ve $\delta = \prod_{i < l} (\alpha_i - \alpha_l)^2 \ne 0$'dır. $\sigma_i$, $L$'den bu genişlemeye giden, $\sigma_i(x_{d + 1}) = \alpha_i$ olan ve $K$ üzerinde birim dönüşüm olan homomorfizma olsun. $\gamma \in R$, $g$'nin sınıfı olsun. O zaman tek türlü belirli $c_l \in K$'lerle $\gamma = \sum_{l < k} c_lx_{d + 1}^l$'dir, dolayısıyla
   $$ \sigma_i(\gamma) = \sum_{l = 0}^{k - 1} c_l \, \alpha_i^l \qquad (i = 1, \dots, k) . $$ {#eq:aset-conjugates}
   Bu, $c_l$'ler için bir doğrusal denklem sistemidir. $V = \det(\alpha_i^l)$ determinantı için $V^2 = \delta$'dır. Cramer kuralı gereğince $Vc_l$, $\alpha_i$'lerin ve $\sigma_i(\gamma)$'ların bir determinantıdır. Bu elemanlar $\mathcal{O}_d$ üzerinde tamdır. Demek ki $\delta c_l = V \cdot Vc_l$, $\mathcal{O}_d$ üzerinde tamdır ve $K$'dedir. $\mathcal{O}_d$ halkası tam kapalıdır (@cor:wprp-dimension), dolayısıyla $\delta c_l \in \mathcal{O}_d$'dir. $G = \sum_l \delta c_lt^l$ alırız. Tek türlü belirlidir, çünkü $x_{d + 1}$, $K$ üzerinde derecesi $k$'den küçük, $0$'dan farklı hiçbir polinomun sıfırı değildir.
:::

3\. madde gereğince $j > d + 1$ için, derecesi $k$'den küçük ve $\delta z_j - Q_j(z_{d + 1}) \in \mathfrak{p}$ olan $Q_j \in \mathcal{O}_d[t]$ polinomları vardır. @ex:aset-space-curve içinde $d = 1$, $k = 3$ ve $\delta = -27z_1^8$'dir. $z_3 = z_2^2/z_1$'den $Q_3 = -27z_1^7z_2^2$ elde ederiz.

Sürekli bir dönüşüm, her kompakt kümenin ters görüntüsü kompakt ise *hastır*.

::: theorem thm:aset-parametrization (Yerel parametreleme teoremi) {lean="none: rests on lem:aset-coordinates"}
$\mathfrak{p} \subseteq \mathcal{O}_n$, $d = \dim \mathcal{O}_n/\mathfrak{p} < n$ olan bir asal ideal olsun ve koordinatlar @lem:aset-coordinates lemmasının 2. maddesindeki gibi olsun. $A$, $0$'ın bir komşuluğunda $A_0 = \mathcal{V}(\mathfrak{p})$ olan bir analitik küme olsun. O zaman $P' \subseteq \mathbb{C}^d$, $P'' \subseteq \mathbb{C}^{n - d}$ ile, $0$ merkezli, istediğimiz kadar küçük ve aşağıdaki özellikleri olan $P = P' \times P''$ polidiskleri vardır. $P'_\delta = \{z' \in P' : \delta(z') \ne 0\}$ koyarız ve $A_\delta$, $A \cap P$'nin $P'_\delta$ üzerindeki kısmıdır.

*Denklemler.* $\delta$ fonksiyonu ve bütün $W_j$ ve $Q_j$'lerin katsayıları $P'$ üzerinde holomorftur. $j > d$ için $W_j(z', z_j)$ ve $j > d + 1$ için $\delta(z') \, z_j - Q_j(z', z_{d + 1})$ fonksiyonları $A \cap P$ üzerinde sıfırdır. $z' \in P'$ için $W_j(z', \cdot)$'nin bütün sıfırları $P''$'nin $z_j$'ye ait diskindedir.

1. $\pi : A \cap P \to P'$, $\pi(z) = z'$ izdüşümü hastır ve örtendir. Her lifin en çok $k$ noktası vardır ve $\pi^{-1}(0) = \{0\}$'dır.
2. $A_\delta$, $z' \in P'_\delta$ olan ve şunları sağlayan bütün $z$'lerin kümesidir:
$$ W_{d + 1}(z', z_{d + 1}) = 0 , \qquad z_j = \frac{Q_j(z', z_{d + 1})}{\delta(z')} \quad (j > d + 1) . $$ {#eq:aset-sheets}
Bu küme $d$ boyutlu bağlantılı bir karmaşık altmanifolddur. $P'_\delta$'nın her noktasının öyle bir $U'$ komşuluğu vardır ki $A_\delta$'nın $U'$ üzerindeki kısmı, holomorf $U' \to P''$ dönüşümlerinin $k$ tane ayrık grafiğinden oluşur.
3. $A_\delta$, $A \cap P$'de yoğundur.
4. $g \in \mathcal{O}(P')$ özdeş olarak $0$ olmasın. $A_\delta$'nın $g(z') \ne 0$ olan noktalar üzerindeki kısmı da bağlantılıdır ve $A \cap P$'de yoğundur.
:::

Bu, **yerel parametreleme teoremi**dir (local parametrization theorem). $k$ sayısına *yaprak sayısı* denir. 2. madde, $A_\delta \to P'_\delta$'nın $k$ yapraklı bir örtü dönüşümü olduğunu söyler. $d = n$ için $\mathfrak{p} = 0$'dır ve $A$, $0$'ın bir komşuluğudur. O zaman $W_j$'ler ve $Q_j$'ler yoktur; $A$'da bir $P = P'$ polidiski, $A_\delta = P$, $\delta = 1$ ve $k = 1$ alırız. Bütün maddeler bu durumda da geçerlidir, 2. madde denklemsiz olarak. 4. madde @cor:hart-connected ve @thm:hsev-identity gereğince çıkar.

İspatın planı: $P'_\delta$ üzerinde @eq:aset-sheets denklemleri bütün ötekileri gerektirir, çünkü her $f \in \mathfrak{p}$ için $\delta^Nf$ onların bir bileşimidir. $A_\delta$'nın iki parçası olsaydı $W_{d + 1}$ polinomu bir çarpım olurdu. Yoğunluk için, $A$'nın, $A_\delta$'nın noktalarının bir limiti olmayan bir noktasını ele alırız. Doğrusal bir form onu bu limitlerden ayırır ve $\mathfrak{p}$'de, noktada $0$ olmayan bir fonksiyon verir.

::: proof
*$d = 0$ durumu.* Burada $P'$ bir noktadır. $\mathcal{O}_n/\mathfrak{p}$ halkasının sıfır böleni yoktur ve halka $\mathbb{C}$ üzerinde sonludur. Demek ki $\mathbb{C}$'dir ve $\mathfrak{p}$ maksimal idealdir. O hâlde $k = 1$, $W_j = z_j$, $\delta = 1$, $Q_j = 0$'dır ve $A$, $0$ yakınında $\{0\}$'dır. Bütün iddialar geçerlidir. Bundan sonra $d \ge 1$ olsun.

*$P$'nin seçimi.* $f_1, \dots, f_m$, $\mathfrak{p}$'yi üretsin. @eq:aset-successive-division gereğince $f_i$, $(W_{d + 1}, \dots, W_n)$ modülünde bir $F_i \in \mathcal{O}_d[z'']$ polinomudur. $F_i$'yi bir $\delta^N$ kuvvetiyle çarpar, $j > d + 1$ olan her $\delta z_j$'nin yerine $Q_j(z_{d + 1})$ koyar ve $W_{d + 1}$'e böleriz. Kalan, $z_{d + 1}$'e göre, derecesi $k$'den küçük bir polinomdur. $\mathfrak{p}$'dedir, dolayısıyla @lem:aset-coordinates lemmasındaki teklik gereğince $0$'dır. Demek ki filizler arasında şu özdeşlikler vardır:

$$ \delta^Nf_i = \sum_{j > d} a_{ij}W_j + \sum_{j > d + 1} b_{ij} (\delta z_j - Q_j) . $$ {#eq:aset-generic-equations}

Ayrıca $j > d + 1$ için $\delta^{\deg W_j}W_j(z', Q_j/\delta)$, $\mathcal{O}_d$ üzerinde $z_{d + 1}$'e göre bir polinomdur ve $x_{d + 1}$ onun bir sıfırıdır. Demek ki bu polinom, $\mathcal{O}_d[z_{d + 1}]$'de $W_{d + 1}$'in bir katıdır. Bütün bu özdeşlikler, üzerinde bütün fonksiyonların holomorf ve $A = \{f_1 = \dots = f_m = 0\}$ olduğu bir $P_0$ polidiski üzerinde geçerlidir. $j > d$ için $W_j$ ve $j > d + 1$ için $\delta z_j - Q_j(z_{d + 1})$ filizleri $\mathfrak{p}$'dedir. Demek ki $P_0$'ı, bu fonksiyonlar $A \cap P_0$ üzerinde sıfır olacak kadar küçük alabiliriz. @lem:wprp-good gereğince önce $j > d$ için küçük $\rho_j$ yarıçaplarını, sonra $P'$'yi, her $j > d$ için $P' \times D(0, \rho_j)$ polidiski $W_j$ için iyi olacak biçimde seçeriz. $P'' = \prod_{j > d} D(0, \rho_j)$ ile $P = P' \times P''$ polidiski $P_0$'dadır ve istediğimiz kadar küçüktür. Bu, denklemler üzerine iddiaları da verir.

*Madde 2, denklemler.* $A \cap P$ üzerinde $W_{d + 1}$ ve $\delta z_j - Q_j(z_{d + 1})$ fonksiyonları sıfırdır. Demek ki @eq:aset-sheets, $A_\delta$ üzerinde geçerlidir. Tersine, $z$, @eq:aset-sheets denklemlerini sağlasın. O zaman ikinci özdeşlik gereğince bütün $j > d$ için $W_j(z', z_j) = 0$'dır. $W_j(z', \cdot)$'nin bütün sıfırları $D(0, \rho_j)$'dedir, dolayısıyla $z \in P$'dir. @eq:aset-generic-equations gereğince bütün $i$'ler için $f_i(z) = 0$'dır, dolayısıyla $z \in A$'dır.

*Madde 2, yapraklar.* $c' \in P'_\delta$ olsun. @prop:wprp-discriminant gereğince $c'$'nin çevresinde bir $U' \subseteq P'_\delta$ yuvarı ve $U'$ üzerinde, her noktadaki değerleri birbirinden farklı olan holomorf $h_1, \dots, h_k$ fonksiyonları vardır; öyle ki $h_i(z')$'ler $W_{d + 1}(z', \cdot)$'nin sıfırlarıdır. Demek ki $A_\delta$'nın $U'$ üzerindeki kısmı şu dönüşümlerin grafiklerinin birleşimidir:
$$ s_i(z') = \left( h_i(z'), \ \frac{Q_{d + 2}(z', h_i(z'))}{\delta(z')}, \ \dots, \ \frac{Q_n(z', h_i(z'))}{\delta(z')} \right) . $$ {#eq:aset-sections}
Bu, $A_\delta$'yı $d$ boyutlu bir karmaşık altmanifold yapar.

*Madde 1, $k$ üst sınırı dışında.* $C \subseteq P'$ kompakt olsun. Bütün $j > d$ için $W_j(z', z_j) = 0$ olan bütün $z \in C \times \bar P''$'lerin kümesi kompakttır. $C \times P''$'dedir, çünkü $W_j(z', \cdot)$'nin $|z_j| = \rho_j$ çemberi üzerinde sıfırı yoktur. $\pi^{-1}(C)$ kümesi onun kapalı bir alt kümesidir, dolayısıyla kompakttır. $0$ üzerinde $W_j(0, z_j) = z_j^{\deg W_j}$'dir, dolayısıyla lif $\{0\}$'dır. $\pi$'nin görüntüsü, $P'$'de yoğun olan $P'_\delta$'yı içerir. Has bir dönüşümün görüntüsü kapalıdır, dolayısıyla $\pi$ örtendir.

*Madde 2 ve 4, bağlantılılık.* $g$, 4. maddedeki gibi ya da $g = 1$ olsun. $P'_* = \{\delta g \ne 0\} \subseteq P'$ ve $A_*$, $A$'nın onun üzerindeki kısmı olsun. @cor:hart-connected gereğince $P'_*$ bağlantılıdır. Ayrık, açık ve boş olmayan $B$ ve $C$ kümeleriyle $A_* = B \cup C$ olduğunu varsayalım. Küçük bir $U' \subseteq P'_*$ yuvarı üzerinde $k$ grafiğin her biri $B$'dedir ya da $C$'dedir. Demek ki $B$'nin $z'$ üzerindeki noktalarının $b$ sayısı yerel olarak sabittir, dolayısıyla sabittir ve $0 < b < k$'dir.
$$ p_B(z', t) = \prod_{y \in B, \ \pi(y) = z'} (t - y_{d + 1}) , $$
olsun ve $p_C$'yi aynı biçimde tanımlayın. Katsayılar $P'_*$ üzerinde holomorftur, çünkü $B$'ye ait $h_i$ fonksiyonlarına göre simetriktirler. $|y_{d + 1}| < \rho_{d + 1}$ olduğundan sınırlıdırlar. @thm:hart-riemann gereğince $P'$ üzerinde holomorf fonksiyonlara genişlerler. O zaman $P'_*$ üzerinde $W_{d + 1} = p_Bp_C$ geçerlidir, dolayısıyla @thm:hsev-identity gereğince $P'$ üzerinde de geçerlidir. Bu, pozitif dereceli iki monik polinomun bir çarpımıdır, ama $W_{d + 1}$ indirgenemezdir. Bu çelişki $A_*$'ın bağlantılı olduğunu gösterir.

*Madde 3, 4 ve $k$ üst sınırı.* Bir $s$ sayısı için $\ell_s(z'') = \sum_{j > d} s^{j - d - 1}z_j$ olsun. $v \ne 0$ olan bir $v \in \mathbb{C}^{n - d}$ vektörü için $\ell_s(v)$ sayısı, $s$'ye göre derecesi en çok $n - d - 1$ olan bir polinomdur ve $0$ polinomu değildir. Demek ki, $q = k(n - d - 1)$ ile, böyle herhangi $k$ vektör için $s = 0, 1, \dots, q$ sayıları arasında, vektörlerin hepsi için $\ell_s(v) \ne 0$ olan ortak bir $s$ vardır.

$z' \in P'_\delta$ için $s_1(z'), \dots, s_k(z')$, $A$'nın $z'$ üzerindeki noktalarının $z''$-koordinatları olsun. Önceki gibi, @thm:hart-riemann, şu polinomların katsayılarının $\mathcal{O}(P')$'nin elemanlarına genişlediğini gösterir:
$$ H_s(z', t) = \prod_{i = 1}^{k} \left( t - \ell_s(s_i(z')) \right) \qquad (s = 0, 1, \dots, q) $$ {#eq:aset-separating}
$h_s(z) = H_s(z', \ell_s(z''))$ olsun. Bu fonksiyon $A_\delta$ üzerinde sıfırdır. *Onun $0$'daki filizi $\mathfrak{p}$'dedir.* @eq:aset-primitive gereğince, derecesi $k$'den küçük ve $\delta h_s - G(z_{d + 1}) \in \mathfrak{p}$ olan bir $G$ polinomu vardır. $0$ yakınındaki $z' \in P'_\delta$ için $A$'nın $z'$ üzerindeki $k$ noktasının hepsi $0$ yakınındadır, çünkü $W_j(z', \cdot)$'lerin sıfırları öyledir. Demek ki $G(z', \cdot)$, birbirinden farklı $k$ tane $h_i(z')$ sayısında sıfırdır ve $G(z', \cdot) = 0$'dır. O hâlde $G = 0$ ve $\delta h_s \in \mathfrak{p}$'dir. $\mathcal{O}_d \to \mathcal{O}_n/\mathfrak{p}$ birebir olduğundan $\delta \notin \mathfrak{p}$'dir. Demek ki $h_s \in \mathfrak{p}$'dir.

Bunlar sonlu sayıda fonksiyondur, dolayısıyla $0$'ın bir komşuluğunda $A$ üzerinde sıfırdırlar. $P$'yi, onu seçtiğimiz yolla, bu fonksiyonlar $A \cap P$ üzerinde sıfır olacak biçimde küçültürüz. @eq:aset-sheets betimlemesi gereğince yeni $P$ için $H_s$ fonksiyonları eskilerinin kısıtlamalarıdır.

Şimdi $a = (a', a'') \in A \cap P$ olsun ve $g$, 4. maddedeki gibi ya da $g = 1$ olsun. $P'_*$'da $c^{(m)} \to a'$ noktaları seçin. 1. madde gereğince $A$'nın $c^{(m)}$'ler üzerindeki noktaları $A \cap P$'nin kompakt bir alt kümesinde kalır. Bir alt diziye geçtikten sonra $i = 1, \dots, k$ için $s_i(c^{(m)}) \to y_i \in P''$ elde ederiz. O zaman bütün $s$'ler için $H_s(a', t) = \prod_i (t - \ell_s(y_i))$'dir. Bütün $i$'ler için $a'' \ne y_i$ ise bir $s \le q$ için $\ell_s(a'' - y_i)$ sayılarının hiçbiri $0$ değildir ve $h_s(a) = H_s(a', \ell_s(a'')) \ne 0$'dır. Bu, $A \cap P$ üzerinde $h_s = 0$ olmasıyla çelişir. Demek ki bir $i$ için $a'' = y_i$'dir. Bu, $a$'nın $A$'nın $P'_*$ üzerindeki noktalarının bir limiti olduğu ve $A$'nın $a'$ üzerinde en çok $k$ noktası olduğu anlamına gelir.
:::

Sık sık $A$ üzerinde bir fonksiyonumuz vardır ve onun $0$ olmadığı yerde kalmak isteriz.

::: corollary cor:aset-generic (Sıfırsız büyük bir kısım) {lean="none: rests on thm:aset-parametrization"}
@thm:aset-parametrization teoreminde $f$, $P$ üzerinde sınırlı ve holomorf olsun ve $0$'daki filizi $\mathfrak{p}$'de olmasın. O zaman özdeş olarak $0$ olmayan öyle bir $g \in \mathcal{O}(P')$ vardır ki $A_\delta$'nın $\{g \ne 0\}$ üzerindeki $S$ kısmı üzerinde $f$'nin sıfırı yoktur. $S$ kümesi $d$ boyutlu bağlantılı bir karmaşık altmanifolddur, $A$ içinde açıktır ve $A \cap P$'de yoğundur.
:::

::: proof
$d = 0$ için $f(0) \ne 0$'dır ve $g = 1$ alırız. $d \ge 1$ olsun. $z' \in P'_\delta$ için $g(z')$, $f$'nin, $A$'nın $z'$ üzerindeki noktalarında aldığı $k$ değerin çarpımı olsun. Holomorf ve sınırlıdır, dolayısıyla @thm:hart-riemann gereğince $P'$'ye genişler. $g = 0$ olduğunu varsayalım. Küçük bir $U'$ yuvarı üzerinde $k$ tane $f(z', s_i(z'))$ fonksiyonunun çarpımı $0$'dır, dolayısıyla bunlardan en az biri $0$'dır. O zaman $\{f = 0\}$, $A_\delta$'nın açık bir kısmını içerir. @lem:aset-identity gereğince $A_\delta$ üzerinde $f = 0$'dır. Son ispattaki $h_s$ fonksiyonları için olduğu gibi, $f$'nin filizinin $\mathfrak{p}$'de olduğu çıkar. Bu bir çelişkidir, dolayısıyla $g$, $0$ değildir. Öteki ifadeler teoremin 2. ve 4. maddeleridir.
:::

::: check chk:aset-parametrization
1. $x^2 = y^2z$ şemsiyesi için $z' = (y, z)$ alın. $k$'yi, $\delta$'yı ve üzerlerinde $k$'den az nokta bulunan noktaları bulun.
2. $w^2 = z^3$ sivri noktalı eğrisi, $0$'ı çıkarılmış $z$-ekseni üzerinde ve ayrıca $0$'ı çıkarılmış $w$-ekseni üzerinde bir örtüdür. Her durumda kaç yaprak vardır?
:::

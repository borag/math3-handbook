---
title: De Giorgi yapı teoremi
source: content/N20-geometric-measure-theory/06-finite-perimeter/07-fper-degiorgi.md
source_hash: "73146029"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İndirgenmiş sınırın bir noktasında normaller küçük yuvarlarda birbiriyle uyuşur. Bu kısım, o zaman kümenin kendisinin de bir yarı uzaya benzediğini ve $|D1_E|$ ölçüsünün indirgenmiş sınırın alanı olduğunu gösterir.

$x \in U$ ve $r > 0$ için $E_{x,r} = \{ \frac{y - x}{r} : y \in E \}$ olsun. Bu, $E$'nin $x$'teki bir büyüteçle görünen hâlidir ve $\frac{U - x}{r}$ kümesinin bir alt kümesidir. Bir $\nu$ birim vektörü için $H_\nu = \{ z \in \mathbb{R}^n : z \cdot \nu < 0 \}$ olsun, $\nu^\perp$ de onun sınır düzlemi olsun.

::: theorem thm:fper-degiorgi (De Giorgi)
$n \ge 2$ olsun ve $E$, $U \subset \mathbb{R}^n$ açık kümesinde yerel sonlu çevreli olsun.

1. $x \in \partial^*E$ ve $\nu = \nu_E(x)$ olsun. $r \to 0$ için $L^1_{\mathrm{loc}}(\mathbb{R}^n)$ içinde $E_{x,r} \to H_\nu$ olur ve şu yakınsama geçerlidir:
$$ r^{1-n} \int_U \varphi \Big( \frac{y - x}{r} \Big) \, d|D1_E|(y) \to \int_{\nu^\perp} \varphi \, d\mathcal{H}^{n-1} \qquad \text{her fonksiyon için: } \varphi \in C_c(\mathbb{R}^n) . $$ {#eq:fper-blow-up}
Özel olarak $\frac{P(E; B(x, r))}{\omega_{n-1} r^{n-1}} \to 1$ olur.
2. İndirgenmiş sınır $(n-1)$-doğrultulabilirdir ve şu eşitlikler geçerlidir:
$$ |D1_E| = \mathcal{H}^{n-1} \llcorner \partial^*E , \qquad D1_E = -\nu_E \, \mathcal{H}^{n-1} \llcorner \partial^*E . $$ {#eq:fper-structure}
Her $x \in \partial^*E$ noktasında $\nu_E(x)^\perp$ düzlemi, $\partial^*E$'nin yaklaşık teğet düzlemidir.
:::

Bu teoreme **De Giorgi yapı teoremi** (De Giorgi's structure theorem) denir. Sonlu çevreli bir kümenin indirgenmiş sınırı, bir sıfır kümesi farkıyla, $C^1$ sınıfından sayılabilir çoklukta yüzeyle örtülür (@thm:rcfb-c1). Alanı çevreye eşittir. @fig:fper-blowup birinci maddeyi gösterir.

::: figure fig:fper-blowup {fig=n20-fper-blowup width=0.95}
@ex:fper-bubbles içindeki kümenin $0$ çevresindeki birim diskte $1$, $4$ ve $16$ kat büyütülmüş hâli. Bunlar $r = 1, \frac14, \frac1{16}$ için $E_{0,r}$ kümeleridir. Son resim, $\nu = (0, 1)$ olmak üzere $H_\nu$ yarı düzlemidir. İlk üç resmin her birinde $0$ yakınında diskler vardır, ama bunlar resme kıyasla küçülür.
:::

*İspatın planı.* $E_{x,r}$ kümelerinin çevreleri her yuvarda sınırlıdır, bu yüzden bu kümelerin limitleri vardır. Limitte normal, $\nu$ sabitidir ve bu, bir yarı uzayı zorunlu kılar. Yoğunluk sınırları $0$'ı bu yarı uzayın sınırına yerleştirir. Sonra Bölüm 4 doğrultulabilirliği verir.

::: proof
*Adım 1: ölçekleme.* $x \in \partial^*E$, $\nu = \nu_E(x)$ olsun ve $F_r = E_{x,r}$ yazalım. $X \in C_c^1(\frac{U - x}{r}; \mathbb{R}^n)$ için $Y(y) = X(\frac{y - x}{r})$ koyalım. O zaman $\operatorname{div} Y = \frac1r (\operatorname{div} X)(\frac{y - x}{r})$ olur ve bir değişken değiştirme $\int_{F_r} \operatorname{div} X \, dz = r^{1-n} \int_E \operatorname{div} Y \, dy$ eşitliğini verir. Böylece kapanışı kompakt olan her $A$ Borel kümesi ve küçük $r$ için şunlar geçerlidir:
$$ D1_{F_r}(A) = r^{1-n} D1_E(x + rA) , \qquad |D1_{F_r}|(A) = r^{1-n} |D1_E|(x + rA) . $$ {#eq:fper-scaling}
@eq:fper-blow-up bağıntısının sol tarafı $\int \varphi \, d|D1_{F_r}|$ integralidir.

*Adım 2: bir limit.* $r_j \to 0$ olsun. @lem:fper-density gereğince her $R$ ve bütün büyük $j$ için $P(F_{r_j}; B(0, R)) \le 2n \omega_n R^{n-1}$ olur. O hâlde @thm:fper-compactness gereğince $F_{r_j}$ dizisinin bir alt dizisi $L^1_{\mathrm{loc}}(\mathbb{R}^n)$ içinde yerel sonlu çevreli bir $F$ kümesine yakınsar ve zayıf yıldız anlamında $D1_{F_{r_j}} \to D1_F$ olur. @thm:hcov-weak-compactness gereğince, bir $\lambda$ Radon ölçüsü için zayıf yıldız anlamında $|D1_{F_{r_j}}| \to \lambda$ olduğunu da varsayabiliriz.

$\lambda(\partial K) = 0$ olmak üzere $K = \overline{B}(0, R)$ olsun; bu koşul, sayılabilir çoklukta $R$ dışında bütün $R$ için sağlanır. @prop:hcov-weak-limits gereğince $D1_{F_{r_j}}(K) \to D1_F(K)$ ve $|D1_{F_{r_j}}|(K) \to \lambda(K)$ olur. @eq:fper-scaling ve @eq:fper-normal-limit gereğince $-\nu \cdot D1_{F_{r_j}}(K)$ sayısının $|D1_{F_{r_j}}|(K)$ sayısına oranı $1$'e yakınsar. Dolayısıyla şu elde edilir:
$$ \lambda(K) = -\nu \cdot D1_F(K) \le |D1_F|(K) \le \lambda(K) . $$ {#eq:fper-no-loss}
Son eşitsizlik, bütün Borel kümeleri için $|D1_F| \le \lambda$ olduğunu söyleyen @prop:hcov-weak-limits içindeki madde 3'tür. Demek ki eşitlik vardır. $R$ istenildiği kadar büyük olabildiği için $\lambda = |D1_F|$ olur. Ayrıca $\int_K (1 - \nu \cdot \nu_F) \, d|D1_F| = 0$ olur, bu yüzden $|D1_F|$ ölçüsüne göre hemen her yerde $\nu_F = \nu$ ve $D1_F = -\nu \lambda$ olur.

*Adım 3: sabit bir normal bir yarı uzay verir.* $u_\varepsilon = 1_F * \rho_\varepsilon$ olsun. @eq:fper-parts gereğince $\nabla u_\varepsilon(z) = -\nu \int \rho_\varepsilon(z - y) \, d\lambda(y)$ olur. Bu yüzden $u_\varepsilon$, $\nu$'ye ortogonal yönlerde değişmez ve $\nu$ yönünde artmaz. Azalan bir $g_\varepsilon$ fonksiyonu ile $u_\varepsilon(z) = g_\varepsilon(z \cdot \nu)$ biçimindedir. Bir $\varepsilon \to 0$ dizisi için hemen her yerde $u_\varepsilon \to 1_F$ olur. Böylece yalnızca $0$ ve $1$ değerlerini alan azalan bir $g$ ile hemen her yerde $1_F(z) = g(z \cdot \nu)$ olur. Dolayısıyla en az bir $a \in [-\infty, \infty]$ için $F = \{ z \cdot \nu < a \}$ olur.

*Adım 4: düzlem $0$'ı içerir.* @eq:fper-volume-density sınırları, büyük $j$ için $B(x, r_j R)$ içinde $E$ için geçerlidir. Ölçekledikten sonra limitte, her $R > 0$ için $|F \cap B(0, R)| \ge c R^n$ ve $|B(0, R) \setminus F| \ge c R^n$ olur. $a > 0$ ise ikincisi $R < a$ için bozulur. $a < 0$ ise birincisi $R < |a|$ için bozulur. O hâlde $a = 0$, $F = H_\nu$ ve @prop:fper-lipschitz gereğince $\lambda = \mathcal{H}^{n-1} \llcorner \nu^\perp$ olur.

Her $r_j \to 0$ dizisinin limiti bu aynı limit olan bir alt dizisi vardır. Demek ki yakınsama $r \to 0$ için geçerlidir. $\partial B(0, 1)$ küresi $\lambda$ için bir sıfır kümesidir ve @prop:hcov-weak-limits içindeki madde 2, $r^{1-n} P(E; B(x, r)) \to \mathcal{H}^{n-1}(\nu^\perp \cap B(0, 1)) = \omega_{n-1}$ yakınsamasını verir.

*Adım 5: ölçü.* @prop:fper-reduced-full ve madde 1 gereğince $\mu = |D1_E|$ ölçüsü, $m = n - 1$, $T_x = \nu_E(x)^\perp$ ve $\Theta(x) = 1$ ile @thm:rcfb-measure teoreminin varsayımını sağlar. @sec:rcfb-area kısmında söylendiği gibi, teorem açık bir küme üzerindeki bir Radon ölçüsü için de geçerlidir. O hâlde $\mu = \mathcal{H}^{n-1} \llcorner M$ olacak şekilde $(n-1)$-doğrultulabilir bir $M \subset U$ Borel kümesi vardır. $M$'yi $\partial^*E$ ile karşılaştıralım. Birincisi, $\mathcal{H}^{n-1}(M \setminus \partial^*E) = \mu(M \setminus \partial^*E) = 0$ olur. İkincisi, $N = \partial^*E \setminus M$ olsun. O zaman $\mu(N) = 0$ olur. Her $x \in N$ noktasında $\Theta^{n-1}(\mu, x)$ yoğunluğu madde 1 gereğince $1$'dir. Bu yüzden @thm:hcov-density-comparison içindeki madde 1, $\mathcal{H}^{n-1}(N) \le \mu(N) = 0$ verir. Dolayısıyla $\mu = \mathcal{H}^{n-1} \llcorner \partial^*E$ olur ve $\partial^*E$ doğrultulabilirdir. Şimdi @eq:fper-blow-up, her $x \in \partial^*E$ noktasında $\nu_E(x)^\perp$ düzleminin yaklaşık teğet düzlem olduğunu söyler.
:::

İndirgenmiş sınırın işe karıştığı yer Adım 2'dir. Genel olarak ölçülerin bir limiti, piksel kümelerinin gösterdiği gibi, değişim kaybedebilir. Burada hiçbir şey kaybolmaz, çünkü normaller birbiriyle uyuşur.

$n = 1$ için teorem, sayma ölçüsü olan $\mathcal{H}^0$ ile geçerlidir. @prop:fper-line gereğince, $\partial^*E$'nin bir noktası yakınında küme bir yarı doğrudur.

::: example ex:fper-bubbles (Bir noktanın yakınında birçok küçük disk)
$E \subset \mathbb{R}^2$, $\{ y < \frac{x^2}{2} \}$ kümesi ile $j \ge 1$ için merkezleri $(0, 2^{-j})$, yarıçapları $\frac12 4^{-j}$ olan $D_j$ disklerinin birleşimi olsun. Diskler ayrıktır ve parabolle kesişmezler. $0 \in \partial^*E$ midir?

Bir $D_j$ diski $\overline{B}(0, r)$ ile ancak $2^{-j} - \frac12 4^{-j} \le r$ ise, dolayısıyla ancak $2^{-j} \le 2r$ ise kesişir. Bu çemberlerin uzunluklarının toplamı için şu geçerlidir:
$$ \sum_{2^{-j} \le 2r} \pi 4^{-j} \le \tfrac43 \pi (2r)^2 = \tfrac{16}{3} \pi r^2 . $$
$D1_E$ ölçüsü, parçaların ölçülerinin toplamıdır, çünkü sonlu birleşimler $E$'ye yakınsar ve bütün uzunlukların toplamı sonludur. Parabolün disk içindeki yayının uzunluğu $2r + O(r^3)$ olur ve normalleri $(0, 1)$'e yakınsar. Bu yüzden @eq:fper-normal-limit içindeki oran $(0, 1)$'e yakınsar ve $\nu_E(0) = (0, 1)$ olmak üzere $0 \in \partial^*E$ olur. Ama $0$'ın hiçbir komşuluğunda sınır tek bir eğri değildir. İndirgenmiş sınırın, her noktasının yakınında bir yüzey olduğu doğru değildir. Yalnızca ölçüler anlamında bir yüzeye benzer.
:::

::: check chk:fper-degiorgi
1. İspatın hangi adımı bir karenin köşesinde bozulur ve orada $E_{x,r}$'nin limiti nedir?
2. Bir $x \in \partial^*E$ noktasında $E$'nin yoğunluğunu bulun.
3. $E$, @ex:fper-bubbles içindeki küme olsun. Teoremin 2. maddesi $P(E; B(0, 1))$ hakkında ne söyler?
:::

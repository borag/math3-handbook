---
title: Çevreyi en küçükleyen kümeler
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/02-mnsr-minimizers.md
source_hash: "1c31e822"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bundan sonra $n \ge 2$ olsun ve $U \subset \mathbb{R}^n$ açık olsun. $U$ içinde yerel sonlu çevreli bir $E \subset \mathbb{R}^n$ kümesinin dış normali $\nu_E$ ve indirgenmiş sınırı $\partial^*E \subset U$, @def:fper-reduced-boundary içindeki gibidir.

## Önemli olan sınır

Çevre sıfır ölçülü kümeleri görmez, ama topolojik sınır görür. Bu yüzden önce, $E$ ile hemen her yerde aynı olan bütün kümelerin sınıfında iyi bir küme seçeriz. $U_1$, en az bir $r > 0$ için $|B(x, r) \setminus E| = 0$ olan bütün $x \in U$ noktalarının kümesi olsun. $U_0$ da en az bir $r > 0$ için $|B(x, r) \cap E| = 0$ olan bütün $x \in U$ noktalarının kümesi olsun. Bu iki küme açık ve ayrıktır, $U_1 \setminus E$ ve $U_0 \cap E$ ise sıfır ölçülü kümelerdir. $E$'ye $U_1$'i ekler ve $U_0$'ı çıkarırız. Yine $E$ dediğimiz yeni küme için şu geçerlidir:
$$ U \cap \partial E = \{ x \in U : 0 < |E \cap B(x, r)| < |B(x, r)| \text{ her sayı için: } r > 0 \} . $$ {#eq:mnsr-boundary}
Bu küme, $|D1_E|$ ölçüsünün $U$ içindeki desteğidir. Gerçekten, bir $B \subset U$ yuvarı için $|D1_E|(B) = 0$ ise @thm:fper-relative gereğince $|E \cap B| = 0$ veya $|B \setminus E| = 0$ olur. Tersine, $U_0$ içinde ve $U_1$ içinde $D1_E = 0$'dır. *Bu bölümdeki bütün kümeler, şu eşitliği sağlayan Borel kümeleridir:* @eq:mnsr-boundary. Bir Borel kümesi her zaman seçilebilir, çünkü her ölçülebilir küme, sıfır ölçülü bir küme farkıyla bir Borel kümesiyle aynıdır.

::: definition def:mnsr-minimizer (Çevreyi en küçükleyen küme) {lean="none: Mathlib has no sets of finite perimeter"}
$E$, $U$ içinde yerel sonlu çevreli olsun. Şu eşitsizlik aşağıdaki bütün $W$ ve $F$ kümeleri için sağlanıyorsa, $E$ kümesine $U$ içinde bir **çevreyi en küçükleyen küme** (perimeter minimizer) denir:
$$ P(E; W) \le P(F; W) $$ {#eq:mnsr-minimizer}
Burada $W \Subset U$ herhangi bir açık küme, $F$ ise $E \Delta F$'nin kapanışı $W$'nin kompakt bir alt kümesi olacak şekilde herhangi bir ölçülebilir kümedir. Böyle bir $F$ kümesine $W$ içinde bir *rakip* denir.
:::

Kısaca *en küçükleyen* deriz. $P(F; W) = \infty$ değerine izin verilir. Bu değer sonluysa $F$, $U$ içinde yerel sonlu çevrelidir, çünkü $F$, kompakt $A = \overline{E \Delta F}$ kümesinin dışında $E$'dir. $U \setminus A$ üzerinde $|D1_E|$ ve $|D1_F|$ ölçüleri aynıdır. Buna göre @eq:mnsr-minimizer şunu söyler:
$$ P(E; A) \le P(F; A) , $$ {#eq:mnsr-compact-form}
ve $W \supset A$ seçiminin önemi yoktur. Boş küme ve $\mathbb{R}^n$ en küçükleyendir. Bir yarı uzay $\mathbb{R}^n$ içinde bir en küçükleyendir (@exr:mnsr-half-space) ve $E$ en küçükleyen ise tümleyeni de en küçükleyendir. Kısım 11.1'deki kümeler en küçükleyen değildir.

::: example ex:mnsr-strip (Bir şerit)
Düzlemde $E = \{ 0 < x_2 < d \}$ olsun. $E$'den $[0, L] \times (0, d)$ dikdörtgenini çıkarın. Sınır, uzunluğu $L$ olan iki kenar kaybeder ve uzunluğu $d$ olan iki kenar kazanır. Bu yüzden $U$, $L > d$ olan kapalı bir $[p, p + L] \times [0, d]$ dikdörtgeni içeriyorsa şerit $U$ içinde bir en küçükleyen değildir. İki doğrunun her biri bir en küçükleyenin sınırıdır, ama birleşimleri değildir. *En küçük çevre, sınırın küçük parçalarının değil, bütün sınırın bir özelliğidir.*
:::

## Küçük yuvarlarda sınırlar

$x \in U$ ve $\overline{B}(x, R) \subset U$ olsun. $r < R$ için $B_r = B(x, r)$ yazarız. $E \setminus B_r$ kümesinin çevresine ihtiyacımız var. $r$, @lem:fper-cut içindeki yarıçaplardan biri olsun; bunlar hemen hemen bütün yarıçaplardır. $X$, $C^1$ sınıfından, desteği açık bir $W$ kümesinde kompakt olan bir vektör alanı olsun; burada $\overline{B}_r \subset W \Subset U$'dur ve $|X| \le 1$ olsun. $E$ için yazılan @eq:fper-normal formülünden @eq:fper-cut formülünü çıkarırız:
$$ \int_{E \setminus B_r} \operatorname{div} X \, dy = \int_{W \setminus B_r} X \cdot \nu_E \, d|D1_E| - \int_{E \cap \partial B_r} X \cdot \frac{y - x}{r} \, d\mathcal{H}^{n-1} . $$
$X$ üzerinden supremum şunu verir:
$$ P(E \setminus B_r; W) \le P(E; W \setminus B_r) + \mathcal{H}^{n-1}(E \cap \partial B_r) . $$ {#eq:mnsr-outside}
$E$ bir en küçükleyen ise $E \setminus B_r$ bir rakiptir ve şunu elde ederiz:
$$ P(E; B_r) \le \mathcal{H}^{n-1}(E \cap \partial B_r) . $$ {#eq:mnsr-cap-bound}
Sözle söylersek: sınırın yuvar içindeki parçasının alanı, en çok deliği kapatan kapağın alanı kadardır (@fig:mnsr-density).

::: figure fig:mnsr-density {fig=n20-mnsr-density width=0.95}
(a) Bir $E$ kümesi ve bir sınır noktasının çevresinde bir yuvar. (b) $E \setminus B_r$ rakibi. Yuvar içindeki sınırı kaybeder ve $E \cap \partial B_r$ yayını kazanır. (c) Bir yarı düzlemin $|E \cap B_r|$ hacmi ve @prop:mnsr-density ile verilen $r^2/2$ alt sınırı.
:::

::: proposition prop:mnsr-density (Yoğunluk sınırları) {lean="none: Mathlib has no sets of finite perimeter"}
$E$, $U$ içinde bir en küçükleyen olsun ve $\overline{B}(x, r) \subset U$ olsun.

1. $P(E; B(x, r)) \le n \omega_n r^{n-1}$.
2. $x \in \partial E$ ise $|E \cap B(x, r)| \ge c_n r^n$ ve $|B(x, r) \setminus E| \ge c_n r^n$ olur; burada $c_n = n^{-n/2}$'dir.
3. $x \in \partial E$ ise $P(E; B(x, r)) \ge c'_n r^{n-1}$ olur; burada $c'_n > 0$ yalnızca $n$'ye bağlıdır.
:::

::: proof
*Madde 1.* $\overline{B}(x, R) \subset U$ olan bir $R > r$ alın. @eq:mnsr-cap-bound gereğince hemen her $\rho \in (r, R)$ için $P(E; B_\rho) \le \mathcal{H}^{n-1}(\partial B_\rho) = n \omega_n \rho^{n-1}$ olur. $\rho \to r$ alın.

*Madde 2.* $0 < \rho \le r$ için $m(\rho) = |E \cap B_\rho|$ olsun. Bu fonksiyon Lipschitz'dir ve hemen her $\rho$ için $m'(\rho) = \mathcal{H}^{n-1}(E \cap \partial B_\rho)$'dur. @eq:mnsr-boundary gereğince $m(\rho) > 0$'dır. İzoperimetrik eşitsizlik (@cor:fper-isoperimetric), @lem:fper-cut ve @eq:mnsr-cap-bound hemen her $\rho$ için şunu verir:
$$ m^{(n-1)/n} \le \frac{P(E \cap B_\rho)}{2\sqrt n} = \frac{P(E; B_\rho) + m'}{2\sqrt n} \le \frac{m'}{\sqrt n} . $$ {#eq:mnsr-volume-ode}
Böylece $\big( m^{1/n} \big)' = \frac1n m^{1/n - 1} m' \ge \frac{1}{\sqrt n}$ olur. $m^{1/n}$ fonksiyonu, $\rho_0 > 0$ olan her $[\rho_0, r]$ aralığında Lipschitz'dir ve $\rho \to 0$ için $0$'a gider. Dolayısıyla $m(r)^{1/n} \ge \frac{r}{\sqrt n}$ olur. $E$'nin tümleyeni aynı sınıra sahip bir en küçükleyendir, bu yüzden onun için de aynı alt sınır geçerlidir.

*Madde 3.* Madde 2 ve @thm:fper-relative gereğince $(c_n r^n)^{(n-1)/n} \le C(n) \, P(E; B(x, r))$ olur.
:::

Bölüm 7'nin bulduğu en iyi izoperimetrik sabit, madde 2'de $n^{-n/2}$ yerine $2^{-n} \omega_n$ sınırını verir. $n = 2$ için bu $0.785$'tir, $0.5$ değil. Bize yalnızca sınırların pozitif olması gerekir.

::: example ex:mnsr-half-space (Bir yarı uzay için sabitler)
$E$ bir yarı uzay ve $x \in \partial E$ olsun. O zaman $|E \cap B(x, r)| = \frac{\omega_n}{2} r^n$ ve $P(E; B(x, r)) = \omega_{n-1} r^{n-1}$ olur.

| $n$ | $n^{-n/2}$ | $\omega_n / 2$ | $\omega_{n-1}$ | $n \omega_n$ |
| --- | --- | --- | --- | --- |
| $2$ | $0.50000$ | $1.57080$ | $2.00000$ | $6.28319$ |
| $3$ | $0.19245$ | $2.09440$ | $3.14159$ | $12.56637$ |
| $4$ | $0.06250$ | $2.46740$ | $4.18879$ | $19.73921$ |
| $8$ | $0.00024$ | $2.02936$ | $4.72477$ | $32.46970$ |

@prop:mnsr-density ile verilen sınırlar bu değerlerden uzaktır. Kısım 11.5'te çevre için en iyi alt sınırı buluruz: bu sınır $\omega_{n-1} r^{n-1}$'dir. @exr:mnsr-upper-bound üst sınırı $\frac12$ çarpanıyla iyileştirir.
:::

::: corollary cor:mnsr-boundary (Bütün sınırlar aynıdır)
$E$, $U$ içinde bir en küçükleyen olsun. O zaman $\mathcal{H}^{n-1}\big( (U \cap \partial E) \setminus \partial^*E \big) = 0$ ve $|D1_E| = \mathcal{H}^{n-1} \llcorner (U \cap \partial E)$ olur.
:::

::: proof
@prop:mnsr-density içindeki madde 2 gereğince $U \cap \partial E$'nin hiçbir noktasında $E$'nin yoğunluğu $0$ veya $1$ değildir. Bu yüzden $U \cap \partial E \subset \partial^eE$ olur ve @thm:fper-federer birinci iddiayı verir. Bu iddia, @thm:fper-degiorgi ile birlikte ikincisini gerektirir.
:::

Genel bir sonlu çevreli küme için bu yanlıştır. @ex:fper-dense içindeki kümenin topolojik sınırının alanı sonsuzdur.

## En küçükleyenlerin limitleri

Her kompakt $K \subset U$ için $|(E_j \Delta E) \cap K| \to 0$ ise, $L^1_{\mathrm{loc}}(U)$ içinde $E_j \to E$ deriz. Kümeler farklı açık kümelerde en küçükleyen olabilir. Bu, pencerenin büyüdüğü büyütülmüş resimler için önemlidir.

::: theorem thm:mnsr-compactness (En küçükleyenlerin kompaktlığı) {lean="none: Mathlib has no sets of finite perimeter"}
$U_j$ ve $U$ açık kümeleri, $U$'nun her kompakt alt kümesi bütün büyük $j$'ler için $U_j$ içinde kalacak şekilde verilsin. $E_j$, $U_j$ içinde bir en küçükleyen olsun.

1. $E_j$'nin bir alt dizisi $L^1_{\mathrm{loc}}(U)$ içinde bir $E$ kümesine yakınsar.

Şimdi $L^1_{\mathrm{loc}}(U)$ içinde $E_j \to E$ olduğunu varsayalım.

2. $E$ kümesi $U$ içinde bir en küçükleyendir.
3. $U$ üzerindeki ölçüler olarak $D1_{E_j} \to D1_E$ ve $|D1_{E_j}| \to |D1_E|$ zayıf yıldız yakınsar. Bu yüzden $P(E; \partial B) = 0$ olan her $B \Subset U$ yuvarı için $P(E_j; B) \to P(E; B)$ olur.
4. $x_j \in \partial E_j$ ve $x_j \to x \in U$ ise $x \in \partial E$ olur. $U \cap \partial E$'nin her noktası, $x_j \in \partial E_j$ noktalarının bir limitidir. Kompakt bir $K \subset U$ kümesi ve $\varepsilon > 0$ için, bütün büyük $j$'ler için şu geçerlidir: $K \cap \partial E_j$'nin her noktasının $\partial E$'ye uzaklığı $\varepsilon$'dan küçüktür ve $K \cap \partial E$'nin her noktasının $\partial E_j$'ye uzaklığı $\varepsilon$'dan küçüktür.
:::

En önemli durumlar, $U_j = U$ durumu ile $U_j = B(0, R_j)$ ve $R_j \to \infty$ olmak üzere $U = \mathbb{R}^n$ durumudur.

::: proof
*Madde 1.* Kompakt bir $K \subset U$ kümesinin, $\overline{B}(x, r) \subset U$ olan $B(x, r)$ yuvarlarından oluşan sonlu bir örtüsü vardır. @prop:mnsr-density içindeki madde 1 gereğince $P(E_j; B(x, r))$ sayıları büyük $j$'ler için sınırlıdır. Bu yüzden @thm:fper-compactness içindeki madde 2, büyüyen kompakt kümeler için bir köşegen dizisiyle birlikte, yerel sonlu çevreli bir $E$ limiti verir.

*Karşılaştırma.* $F$, $U$ içinde yerel sonlu çevreli ve $A = \overline{E \Delta F}$ kümesi $U$'nun kompakt bir alt kümesi olacak şekilde bir küme olsun. $W \Subset U$, $A \subset W$ olan açık bir küme olsun. $0 \le \eta \le 1$ ve $A$'nın bir komşuluğunda $\eta = 1$ olan bir $\eta \in C_c^\infty(W)$ alın. Kümeleri değil, fonksiyonları yapıştırırız:
$$ u_j = \eta \, 1_F + (1 - \eta) \, 1_{E_j} , \qquad |Du_j| \le \eta \, |D1_F| + (1 - \eta) \, |D1_{E_j}| + |\nabla\eta| \, |1_F - 1_{E_j}| \, dx . $$ {#eq:mnsr-glue}
İkinci formül, $D(\eta v) = \eta \, Dv + v \nabla\eta \, dx$ çarpım kuralından çıkar. $0 \le u_j \le 1$'dir. @thm:fper-coarea gereğince $|Du_j|(W) = \int_0^1 P(\{ u_j > t \}; W) \, dt$ olur. $0 < t < 1$ için $\{ u_j > t \}$ kümesi, $\eta$'nın desteğinin dışında $E_j$ ile aynıdır, bu yüzden $\overline{W} \subset U_j$ olduğunda $W$ içinde $E_j$ için bir rakiptir. Dolayısıyla $P(E_j; W) \le |Du_j|(W)$ olur. $P(E_j; W)$ sayısı sonludur. $\int_W (1 - \eta) \, d|D1_{E_j}|$ integralini çıkarır ve şunu elde ederiz:
$$ \int \eta \, d|D1_{E_j}| \le \int \eta \, d|D1_F| + \sup |\nabla\eta| \cdot \big| (E_j \Delta E) \cap \operatorname{supp} \eta \big| . $$ {#eq:mnsr-comparison}
Son terimde, $A$ dışında $F = E$ ve $A$ üzerinde $\nabla\eta = 0$ olduğunu kullandık. Bu terim $0$'a gider.

*Madde 3.* $F = E$ ve $A = \emptyset$ alın. O zaman @eq:mnsr-comparison, $0 \le \eta \le 1$ olan her $\eta \in C_c^\infty(U)$ için geçerlidir ve $\limsup_j \int \eta \, d|D1_{E_j}| \le \int \eta \, d|D1_E|$ olur. Öte yandan $\{ \eta > t \}$ kümeleri açıktır. Bu yüzden @prop:fper-semicontinuous ve Fatou lemması (@thm:mct-fatou) şunu verir:
$$ \int \eta \, d|D1_E| = \int_0^1 |D1_E|(\{ \eta > t \}) \, dt \le \liminf_{j \to \infty} \int \eta \, d|D1_{E_j}| . $$
Dolayısıyla integraller pürüzsüz $\eta \ge 0$ için yakınsar. Kütleler kompakt kümeler üzerinde sınırlıdır ve $C_c(U)$ içindeki her fonksiyon, destekleri aynı kompakt kümede olan böyle $\eta$'ların farklarının düzgün limitidir. Bu yüzden $|D1_{E_j}| \to |D1_E|$ zayıf yıldız yakınsar ve @prop:fper-semicontinuous gereğince $D1_{E_j} \to D1_E$ olur. Yuvarlarla ilgili kısım @prop:hcov-weak-limits gereğince doğrudur.

*Madde 2.* $F$, $E$ için $P(F; W) < \infty$ olan bir rakip olsun. @eq:mnsr-comparison eşitsizliğinde $j \to \infty$ alın. Madde 3 gereğince $\int \eta \, d|D1_E| \le \int \eta \, d|D1_F|$ elde ederiz. $A$ dışında iki ölçü aynıdır ve $A$ üzerinde $\eta = 1$'dir. Bu yüzden $P(E; A) \le P(F; A)$ olur, bu da @eq:mnsr-compact-form eşitsizliğidir.

*Madde 4.* $x_j \in \partial E_j$ ve $x_j \to x \in U$ olsun. $\overline{B}(x, 2r) \subset U$ olan bir $r > 0$ alın. Büyük $j$'ler için $B(x_j, r)$ yuvarı $B(x, 2r)$ içinde kalır. Bu yüzden @prop:mnsr-density gereğince $|E_j \cap B(x, 2r)| \ge c_n r^n$ ve $|B(x, 2r) \setminus E_j| \ge c_n r^n$ olur. Limitte $E$ için aynı sınırlar geçerlidir. Bu, bütün küçük $r$'ler için doğrudur ve böylece $x \in \partial E$ olur. Şimdi $x \in U \cap \partial E$ olsun ve bir $B(x, r) \Subset U$ yuvarının sonsuz çoklukta $j$ için $\partial E_j$'nin hiçbir noktasını içermediğini varsayalım. O zaman bu $j$'ler için $P(E_j; B(x, r)) = 0$ olur ve @prop:fper-semicontinuous gereğince $P(E; B(x, r)) = 0$ olur. Ama $x$, $|D1_E|$'nin desteğindedir. Düzgün önermeler, $K \cap \partial E$ ve $K$ kompakt olduğu için çıkar: bunlardan birini bozan bir nokta dizisinin $K$ içinde bir yığılma noktası vardır ve bu, ispatladığımızla çelişir.
:::

Sonlu çevreli kümelerin bir limiti, @ex:vrfd-zigzag içindeki zikzaklarda olduğu gibi, çevre kaybedebilir. *En küçükleyenler limitte hiçbir şey kaybetmez*. Bu bölümün hemen hemen her ispatı madde 3'ü kullanır.

::: check chk:mnsr-minimizers
1. Düzlemdeki bir disk $\mathbb{R}^2$ içinde bir en küçükleyen midir? Sınır noktalarından birinin çevresindeki küçük bir diskte en küçükleyen midir?
2. $E$, $U$ içinde bir en küçükleyen ve $V \subset U$ açık olsun. $E$, $V$ içinde bir en küçükleyen midir?
3. @thm:mnsr-compactness içindeki madde 4'ün ispatı, en küçükleyen olma özelliğini nerede kullanır? $L^1_{\mathrm{loc}}(\mathbb{R}^2)$ içinde $E_j \to \emptyset$ ve bütün $j$'ler için $0 \in \partial E_j$ olan sonlu çevreli $E_j$ kümeleri verin.
:::

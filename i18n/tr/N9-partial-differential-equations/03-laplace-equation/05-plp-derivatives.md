---
title: "Türevler"
source: content/N9-partial-differential-equations/03-laplace-equation/05-plp-derivatives.md
source_hash: "fe0878c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gradyan sınırı

Bir harmonik fonksiyon, kendi değerlerinin bir ortalamasıdır. Yuvarı biraz kaydırırsak ortalama yalnızca biraz değişir. Bu, türevleri fonksiyonun büyüklüğüyle sınırlar.

::: proposition prop:plp-gradient (Türevler için sınırlar) {lean="none: needs the mean value property for harmonic functions on balls of R^n, which Mathlib has only in the plane"}
$u$, $U$ üzerinde harmonik ve $\bar B(x, r) \subseteq U$ olsun.

1. $\displaystyle |\nabla u(x)| \le \frac{2 \omega_{n-1}}{\omega_n r} \max_{\partial B(x, r)} |u| \le \frac{n}{r} \max_{\partial B(x, r)} |u|$.
2. $|\alpha| = k \ge 1$ olan her $\alpha$ çoklu indisi için şu geçerlidir:
$$ |D^\alpha u(x)| \le \Big( \frac{nk}{r} \Big)^k \max_{\bar B(x, r)} |u| . $$ {#eq:plp-derivative-bound}
:::

::: proof
*Madde 1.* $e$ bir birim vektör olsun ve $h > 0$, $\bar B(x, r + h) \subseteq U$ olacak kadar küçük olsun. $M_h$, $|u|$'nun $\bar B(x, r + h)$ üzerindeki maksimumu olsun. $B = B(x, r)$ ve $B' = B(x + he, r)$ alın. İki yuvar üzerindeki ortalama değer özelliği gereğince şu geçerlidir:
$$ u(x + he) - u(x) = \frac{1}{\omega_n r^n} \Big( \int_{B' \setminus B} u \, dy - \int_{B \setminus B'} u \, dy \Big) , $$
çünkü $B \cap B'$ parçası sadeleşir. $e$'ye paralel bir doğru $B$ ile bir aralıkta kesişir, $B'$ ile de bu aralığın $h$ kadar kaydırılmış hâlinde kesişir. Demek ki $B' \setminus B$ ile, uzunluğu en çok $h$ olan bir kümede kesişir. $B$ ile kesişen doğrular, boyutu $n - 1$ ve yarıçapı $r$ olan bir yuvar oluşturur. Dolayısıyla $B' \setminus B$'nin hacmi en çok $h \omega_{n-1} r^{n-1}$'dir ve aynısı $B \setminus B'$ için de geçerlidir. Buradan şu çıkar:
$$ \frac{|u(x + he) - u(x)|}{h} \le \frac{2 \omega_{n-1} r^{n-1}}{\omega_n r^n} \, M_h = \frac{2 \omega_{n-1}}{\omega_n r} \, M_h . $$
$h \to 0$ olsun. Düzgün süreklilik gereğince $M_h$, $|u|$'nun $\bar B(x, r)$ üzerindeki maksimumuna yakınsar. $u$ ve $-u$ için @thm:plp-strong-maximum teoreminin 2. maddesi gereğince bu, $\partial B(x, r)$ üzerindeki maksimumdur. Demek ki birinci sınır $|e \cdot \nabla u(x)|$ için geçerlidir. $\nabla u(x) \ne 0$ ise $e = \nabla u(x)/|\nabla u(x)|$ alın.

İkinci sınır için $2\omega_{n-1} \le n\omega_n$ gerekir. Birim yuvar, $y \in \mathbb{R}^{n-1}$ ve $|y| < 1 - |t|$ olan $(y, t)$ noktalarının çift konisini içerir. Bunun hacmi $\omega_{n-1} \int_{-1}^1 (1 - |t|)^{n-1} \, dt = \frac{2 \omega_{n-1}}{n}$'dir.

*Madde 2.* $k$ üzerinden tümevarım kullanıyoruz. $k = 1$ için madde 1'den çıkar. $k \ge 2$ olsun ve $|\beta| = k - 1$ olmak üzere $D^\alpha u = \partial_i (D^\beta u)$ yazın. $D^\beta u$ fonksiyonu @cor:plp-smooth gereğince harmoniktir. $M = \max_{\bar B(x, r)} |u|$ olsun. $\frac{r}{k}$ yarıçaplı yuvar üzerinde madde 1 şunu verir:
$$ |D^\alpha u(x)| \le \frac{nk}{r} \max_{\bar B(x, r/k)} |D^\beta u| . $$
$y \in \bar B(x, \frac{r}{k})$ için, $y$ çevresindeki $\frac{(k-1) r}{k}$ yarıçaplı kapalı yuvar $\bar B(x, r)$ içindedir. Bu yuvar üzerinde tümevarım varsayımı gereğince şu geçerlidir:
$$ |D^\beta u(y)| \le \Big( \frac{n(k - 1) k}{(k - 1) r} \Big)^{k-1} M = \Big( \frac{nk}{r} \Big)^{k-1} M . $$
İki sınırın çarpımı @eq:plp-derivative-bound sınırıdır.
:::

Birinci sabit düzlemde $\frac{4}{\pi} \cdot \frac1r$, $\mathbb{R}^3$'te $\frac32 \cdot \frac1r$'dir. @exr:plp-gradient, $\frac{n}{r}$ sınırını diverjans teoremiyle ispatlar.

::: example ex:plp-gradient-numbers (Bir sıcaklık gradyanı)
Kaynağı olmayan bir cisimde bütün sıcaklıklar $0$ ile $100$ derece arasındadır. Yüzeye uzaklığı $2$ cm olan bir noktada gradyan ne kadar büyük olabilir? Madde 1'i, büyüklüğü en çok $50$ olan $u - 50$'ye uygulayın. $n = 3$ ve her $r < 2$ için gradyan en çok $\frac{3}{2r} \cdot 50$'dir. Demek ki cm başına en çok $37.5$ derecedir.
:::

## Analitiklik

::: proposition prop:plp-analytic (Harmonik fonksiyonlar analitiktir) {lean="none: this library has only the case of the plane, not that of `ℝⁿ`"}
$u$, $U$ üzerinde harmonik ve $\bar B(x_0, r) \subseteq U$ olsun. O zaman $|h| < \frac{r}{2 e n^{3/2}}$ için $u$'nun $x_0$'daki Taylor serisi mutlak yakınsar ve şu geçerlidir:
$$ u(x_0 + h) = \sum_\alpha \frac{D^\alpha u(x_0)}{\alpha!} \, h^\alpha . $$ {#eq:plp-taylor}
:::

::: proof
$M = \max_{\bar B(x_0, r)} |u|$ ve $s = \frac{r}{2}$ olsun. O zaman $|h| < s$'dir. $x_0$'dan $x_0 + h$'ye giden doğru parçası üzerindeki her $y$ noktası için $\bar B(y, s)$ yuvarı $\bar B(x_0, r)$ içindedir. @eq:plp-derivative-bound ve çok terimli teoremi gereğince şu geçerlidir:
$$ \sum_{|\alpha| = k} \frac{|D^\alpha u(y)|}{\alpha!} \, |h^\alpha| \le M \Big( \frac{nk}{s} \Big)^k \sum_{|\alpha| = k} \frac{|h^\alpha|}{\alpha!} = M \Big( \frac{nk}{s} \Big)^k \frac{(|h_1| + \dots + |h_n|)^k}{k!} . $$
Burada $|h_1| + \dots + |h_n| \le \sqrt n \, |h|$'dir ve $\frac{k^k}{k!}$, $e^k$'nin serisinin bir terimi olduğundan $\frac{k^k}{k!} \le e^k$'dir. Demek ki sol taraf, şu $q$ ile en çok $M q^k$'dir:
$$ q = \frac{e n^{3/2} |h|}{s} = \frac{2 e n^{3/2} |h|}{r} < 1 . $$
$y = x_0$ ile bu, serinin mutlak yakınsadığını gösterir. Taylor formülü (@thm:taylor-higher-order-rn teoreminin 1. maddesi) gereğince $u(x_0 + h)$ ile $|\alpha| < k$ olan terimler arasındaki fark, doğru parçası üzerindeki bir $y$ ile, aynı biçimde bir toplamdır. Bu en çok $M q^k$'dir ve $M q^k$, $0$'a yakınsar.
:::

Demek ki bağlantılı bir $U$ kümesi üzerinde harmonik olan ve küçük bir yuvar üzerinde $0$ olan bir fonksiyon, $U$'nun tamamında $0$'dır. Bunu görmek için $E$, $U$'nun, bütün $D^\alpha u$'ların $0$ olduğu noktalarının kümesi olsun. $E$, $U$ içinde kapalıdır. @eq:plp-taylor gereğince açıktır. Boş değildir, dolayısıyla $E = U$'dur.

## Liouville teoremi

::: corollary cor:plp-liouville (Liouville teoremi) {lean="none: this library has only the case of the plane, not that of `ℝⁿ`"}
$u$, $\mathbb{R}^n$'nin tamamında harmonik olsun.

1. $u$ sınırlıysa $u$ sabittir.
2. $|u(x)| \le C(1 + |x|)^k$ eşitsizliğini her $x$ için sağlayan bir $C$ ve bir $k \ge 0$ tam sayısı varsa $u$, derecesi en çok $k$ olan bir polinomdur.
:::

::: proof
$|u| \le M$ olsun. @prop:plp-gradient gereğince her $r > 0$ için $|\nabla u(x)| \le \frac{nM}{r}$'dir. $r \to \infty$ olsun. O zaman $\nabla u = 0$'dır ve @prop:zero-derivative-constant-rn gereğince $u$ sabittir. Madde 2, $k + 1$ mertebeli türevleri aynı yolla kullanır; onu @exr:plp-polynomial ister.
:::

$x_1^2 - x_2^2$ polinomu, madde 2'nin $k = 2$ için keskin olduğunu gösterir. Madde 1 için tek taraflı bir sınır yeterlidir (@exr:plp-positive).

## Limitler

::: proposition prop:plp-limits (Harmonik fonksiyonların limitleri) {lean="none: Mathlib has no theorem that a locally uniform limit of harmonic functions on R^n is harmonic"}
$u_1, u_2, \dots$, $U$ üzerinde harmonik olsun ve $U$'nun her kompakt alt kümesi üzerinde düzgün olarak $u_k \to u$ olsun. O zaman $u$, $U$ üzerinde harmoniktir ve her $\alpha$ için $U$'nun her kompakt alt kümesi üzerinde düzgün olarak $D^\alpha u_k \to D^\alpha u$ olur.
:::

::: proof
$u$ limiti süreklidir. $\bar B(x, r) \subseteq U$ için fonksiyonlar küre üzerinde düzgün yakınsar, dolayısıyla $M_{u_k}(x, r) \to M_u(x, r)$ olur. $M_{u_k}(x, r) = u_k(x) \to u(x)$ olduğundan $u(x) = M_u(x, r)$ elde ederiz. @thm:plp-converse gereğince $u$ harmoniktir.

$K \subset U$ kompakt olsun. $K$'ye uzaklığı en çok $r$ olan bütün noktaların $K_r$ kümesi $U$ içinde kalacak biçimde bir $r > 0$ seçin. Bu küme kompakttır. $x \in K$ ve $|\alpha| = m \ge 1$ için, $u_k - u$ harmonik fonksiyonuna uygulanan @eq:plp-derivative-bound sınırı şunu verir:
$$ |D^\alpha u_k(x) - D^\alpha u(x)| \le \Big( \frac{nm}{r} \Big)^m \max_{K_r} |u_k - u| \longrightarrow 0 . $$
:::

Genel fonksiyonlar için bu yanlıştır: $\mathbb{R}$ üzerinde düzgün olarak $\frac1k \sin(kx) \to 0$ olur, ama $\cos(kx)$ türevleri yakınsamaz.

::: check chk:plp-derivatives
1. $u$, $B(0, 1) \subset \mathbb{R}^2$ üzerinde $|u| \le 1$ ile harmonik olsun. $|\nabla u(0)|$ için bir sınır verin ve $u = x_1$ ile karşılaştırın.
2. $\mathbb{R}^n$ üzerinde $|u(x)| \le 5 + \sqrt{|x|}$ olan bir harmonik fonksiyon sabit midir?
3. $u$, $\mathbb{R}^2$ üzerinde harmonik ve $x_1^2 + x_2^2 < 1$ için $0$ olsun. $u(7, 7)$ kaçtır?
:::

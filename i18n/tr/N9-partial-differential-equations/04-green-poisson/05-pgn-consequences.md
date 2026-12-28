---
title: "Formülün verdikleri"
source: content/N9-partial-differential-equations/04-green-poisson/05-pgn-consequences.md
source_hash: "91ed9c32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En iyi sabitlerle Harnack eşitsizliği

@thm:plp-harnack, pozitif bir harmonik fonksiyonun değerlerini karşılaştırır. Poisson formülü bir yuvar için en iyi sabitleri verir.

::: proposition prop:pgn-harnack (Bir yuvarda Harnack eşitsizliği) {lean="none: needs the Poisson formula for a ball in R^n, which Mathlib does not have"}
$u \ge 0$, $\mathbb{R}^n$'deki $B(a, R)$ üzerinde harmonik ve $|x - a| = \rho < R$ olsun. O zaman şu geçerlidir:
$$ \frac{R^{n-2} (R - \rho)}{(R + \rho)^{n-1}} \, u(a) \le u(x) \le \frac{R^{n-2} (R + \rho)}{(R - \rho)^{n-1}} \, u(a) . $$ {#eq:pgn-harnack}
Her $\rho$ için, solda ve sağda eşitliği sağlayan pozitif harmonik fonksiyonlar vardır.
:::

::: proof
$a = 0$ ve $\rho < r < R$ olsun. $u$ fonksiyonu $\bar B(0, r)$ çevresindeki bir açık küme üzerinde harmoniktir, dolayısıyla $\partial B(0, r)$ üzerindeki değerlerinin Poisson integralidir. $|y| = r$ için $r - \rho \le |x - y| \le r + \rho$'dur, dolayısıyla şu geçerlidir:
$$ \frac{(r - \rho)(r + \rho)}{n\omega_n r (r + \rho)^n} \le K(x, y) \le \frac{(r - \rho)(r + \rho)}{n\omega_n r (r - \rho)^n} . $$
$u(y) \ge 0$ ile çarpın ve integral alın. Ortalama değer özelliği gereğince $u$'nun küre üzerindeki integrali $n\omega_n r^{n-1} u(0)$'dır. Bu, $R$ yerine $r$ ile @eq:pgn-harnack verir. $r \to R$ olsun.

Eşitlik için, $|y| = R$ olan ve sabit tutulan bir $y$ ile $u(x) = K(x, y)$ alın. @thm:pgn-poisson-ball teoreminin ispatının 1. adımı gereğince bu, $B(0, R)$ üzerinde harmonik ve pozitiftir. $x = \frac{\rho}{R} y$'de uzaklık $|x - y| = R - \rho$'dur ve sağ tarafa ulaşılır. $x = -\frac{\rho}{R} y$'de sol tarafa ulaşılır.
:::

$n = 2$ için sabitler, N5'teki gibi (@thm:harm-harnack), $\frac{R - \rho}{R + \rho}$ ve $\frac{R + \rho}{R - \rho}$'dur. $\mathbb{R}^3$'te sınıra giden yolun yarısında, yani $\rho = \frac{R}{2}$'de, $\frac29$ ve $6$'dır. Yüksek boyutlarda sınırlar daha zayıftır. $n = 10$ ve $\rho = \frac{R}{2}$ için üst sabit $\frac32 \cdot 2^9 = 768$'dir.

## Yansıma

::: proposition prop:pgn-reflection ($\mathbb{R}^n$'de yansıma ilkesi) {lean="none: needs the converse of the mean value property in R^n, which Mathlib does not have"}
$W$, $\mathbb{R}^n$'de, $x_n = 0$ düzlemine göre yansıma olan $x \mapsto x^*$ altında simetrik bir açık küme olsun. $W^+$, $W$'nin $x_n > 0$ olan parçası, $I$ da $x_n = 0$ olan parçası olsun. $v$, $W^+ \cup I$ üzerinde sürekli, $W^+$ üzerinde harmonik ve $I$ üzerinde $0$ olsun. O zaman
$$ V(x) = v(x) \ \text{ şurada: } W^+ \cup I , \qquad V(x) = -v(x^*) \ \text{ şu koşulla: } x \in W , \ x_n < 0 , $$ {#eq:pgn-reflection}
fonksiyonu $W$ üzerinde harmoniktir.
:::

::: proof
$V$ fonksiyonu süreklidir, çünkü $I$ üzerinde $v = 0$'dır. $x_n < 0$ için @prop:plp-rotation gereğince harmoniktir. $a \in I$ ve $\bar B(a, r) \subset W$ olsun. @thm:pgn-dirichlet-ball gereğince $\bar B(a, r)$ üzerinde sürekli, içeride harmonik ve küre üzerinde $h = V$ olan bir $h$ fonksiyonu vardır. $-h(x^*)$ fonksiyonu da harmoniktir ve küre üzerinde $-V(x^*) = V(x)$'e eşittir. Teklik gereğince $-h(x^*) = h(x)$'tir. Özel olarak $x_n = 0$ olan yerde $h = 0$'dır.

Demek ki yuvarın üst yarısının sınırı üzerinde $h$ ve $V$ uyuşur: yuvarlak kısımda $h$'nin seçimi gereğince, düz kısımda ise ikisi de $0$ olduğundan. İkisi de içeride harmoniktir ve yarım yuvar üzerindeki teklik orada $h = V$ verir. Alt yarı için de aynısı geçerlidir. Demek ki $V = h$, $a$'nın yakınında harmoniktir.
:::

Özel olarak $v$, sınırın düz kısmı olan $I$'ya kadar pürüzsüzdür.

## Kelvin dönüşümü

$x \mapsto \frac{x}{|x|^2}$ dönüşümü, birim küreye göre evirtimdir. Kürenin $0$'ı çıkarılmış içi ile dışının yerlerini değiştirir. Düzlemde bir yansıma farkıyla konformdur, dolayısıyla $u$ harmonikse $u\big( \frac{x}{|x|^2} \big)$ de harmoniktir. $n \ge 3$ için bir çarpan gerekir.

::: definition def:pgn-kelvin (Kelvin dönüşümü)
$u$, bir $U \subseteq \mathbb{R}^n \setminus \{0\}$ açık kümesi üzerinde bir fonksiyon olsun ve $U^\circ$, $\frac{x}{|x|^2} \in U$ olan $x \ne 0$'ların kümesi olsun. $u$'nun **Kelvin dönüşümü** (Kelvin transform) şu fonksiyondur:
$$ \mathcal{K}u(x) = |x|^{2 - n} \, u\Big( \frac{x}{|x|^2} \Big) , \qquad x \in U^\circ . $$ {#eq:pgn-kelvin}
:::

::: lean def:pgn-kelvin
:::

::: proposition prop:pgn-kelvin (Bir Kelvin dönüşümünün Laplasyeni) {lean="none: this library has only that the transform is its own inverse, not the formula for the Laplacian"}
$u$, $U$ üzerinde $C^2$ sınıfındansa $U^\circ$ üzerinde şu geçerlidir:
$$ \Delta(\mathcal{K}u)(x) = |x|^{-n-2} \, (\Delta u)\Big( \frac{x}{|x|^2} \Big) . $$ {#eq:pgn-kelvin-laplacian}
Demek ki $\mathcal{K}u$, ancak ve ancak $u$ harmonikse harmoniktir. Ayrıca $\mathcal{K}(\mathcal{K}u) = u$'dur.
:::

@exr:pgn-kelvin ispatı ister. Örneğin $1$ sabitinin Kelvin dönüşümü $|x|^{2-n}$'dir. $x_1$'in dönüşümü $\frac{x_1}{|x|^n}$'dir; bu, bir çarpan farkıyla $\Phi$'nin bir türevidir. $k$. dereceden her homojen harmonik polinom bu yolla, $|x|^{2-n-k}$ gibi azalan bir harmonik fonksiyon verir.

## Bir kürenin dışı

$n \ge 3$ olsun ve $g$, $|y| = r$ küresi üzerinde sürekli olsun. $|x| > r$ üzerinde, sınır değerleri $g$ olan bir harmonik fonksiyon arıyoruz. Sonsuzda bir koşul olmadan birden çok çözüm vardır, çünkü $1 - \big( \frac{r}{|x|} \big)^{n-2}$ harmoniktir ve küre üzerinde $0$'dır. Koşul şudur:
$$ u(x) \to 0 \qquad \text{şu limitte: } |x| \to \infty . $$ {#eq:pgn-decay}
Kelvin dönüşümü dış bölgeyi, $0$'ı çıkarılmış yuvara taşır ve bir hesap, çözümün şu olduğunu gösterir:
$$ u(x) = \frac{|x|^2 - r^2}{n\omega_n r} \int_{|y| = r} \frac{g(y)}{|x - y|^n} \, dS(y) , \qquad |x| > r . $$ {#eq:pgn-exterior}
Yalnızca $r^2 - |x|^2$'nin işareti değişmiştir. @exr:pgn-exterior-ball bunu $n = 3$ için ispatlar. Büyük $|x|$ için çözüm, $n = 3$ iken, yaklaşık olarak $g$'nin ortalamasının $\frac{r}{|x|}$ katıdır.

Düzlemde azalma koşulu yanlıştır. $g = 1$ için hiçbir çözüm $0$'a yakınsamaz: $|x| > r$ üzerinde sınırlı bir harmonik fonksiyonun sonsuzda bir limiti vardır ve her çember üzerindeki ortalama aynı kalır. $n = 2$ için $u$'nun sınırlı olması istenir. O zaman tek bir çözüm vardır (@exr:plp-exterior); onu aynı formül verir ve sonsuzdaki limiti $g$'nin ortalamasıdır. Fark $\Phi$'den gelir: $\Phi$, $n \ge 3$ için sonsuzun yakınında sınırlıdır, $n = 2$ için değildir.

::: example ex:pgn-conducting-sphere (Bir nokta yük ve iletken bir küre)
$\mathbb{R}^3$'te $r$ yarıçaplı iletken bir kürenin potansiyeli $0$'dır. Dışarıdaki, $|a| = d > r$ olan bir $a$ noktasında bir $q$ yükü durur. Yuvar için yapılanla aynı hesap görüntüyü verir: kürenin içindeki $\tilde a = \frac{r^2}{d^2} a$ noktasında $-\frac{qr}{d}$ yükü. Kürenin dışında potansiyel şudur:
$$ u(x) = \frac{q}{4\pi} \Big( \frac{1}{|x - a|} - \frac{r}{d} \, \frac{1}{|x - \tilde a|} \Big) . $$ {#eq:pgn-conducting-sphere}
@eq:pgn-ratio gereğince küre üzerinde $0$'dır ve sonsuzda $0$'a yakınsar. $-\nabla u$'nun küreden dışarıya akısı, kürenin toplam $-\frac{qr}{d}$ yükünü taşıdığını gösterir.

Şimdi küre yalıtılmış olsun ve toplam yükü verilen bir $Q$ olsun. O zaman potansiyeli bilinmeyen bir sabittir. Merkeze $Q + \frac{qr}{d}$ yükünü ekleriz; bu, küre üzerindeki potansiyeli sabit bırakır ve toplamı $Q$ yapar. $q$ üzerindeki kuvvet, $q$ çarpı küredeki iki yükün alanıdır. $r = 1$, $d = 2$ ve $q = 1$ için bunlar, $2$ uzaklığındaki $Q + \frac12$ ve $\frac32$ uzaklığındaki $-\frac12$'dir. Demek ki küreden uzağa doğru kuvvet şudur:
$$ \frac{1}{4\pi} \Big( \frac{Q + \frac12}{4} - \frac{\frac12}{(3/2)^2} \Big) = \frac{1}{4\pi} \Big( \frac{Q}{4} - \frac{7}{72} \Big) . $$
$Q < \frac{7}{18}$ için negatiftir. Demek ki pozitif yükü küçük olan bir küre, yeterince yakın olan pozitif bir nokta yükü çeker.
:::

::: check chk:pgn-consequences
1. $B(0, 2) \subset \mathbb{R}^3$ üzerinde pozitif bir harmonik fonksiyonun $0$'daki değeri $1$'dir. $|x| = 1$ küresi üzerinde hangi sayılar arasındadır?
2. $v$, $x_n > 0$ için harmonik ve $x_n \ge 0$ için sürekli olsun; düzlem üzerinde $v = 0$ ve $|v(x)| \le 1 + |x|$ olsun. $v$ nedir?
3. $\mathbb{R}^3$'te $|x| > 1$ üzerinde harmonik olan, birim küre üzerinde $y_3$ olan ve sonsuzda $0$'a yakınsayan fonksiyonu bulun.
:::

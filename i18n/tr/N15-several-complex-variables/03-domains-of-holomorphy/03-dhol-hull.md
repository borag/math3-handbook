---
title: "Kompakt bir kümenin örtüsü"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/03-dhol-hull.md
source_hash: "8e75a2e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Hartogs şeklinde bir çember üzerindeki değerler bütün bir disk üzerindeki değerleri denetler. Şimdi, verilen kompakt bir kümenin denetlediği bütün noktaları arıyoruz.

::: definition def:dhol-hull (Örtü ve holomorf dışbükeylik) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $K \subseteq \Omega$ kompakt olsun. $K$'nin $\Omega$ içindeki **holomorf dışbükey örtü**sü (holomorphically convex hull) şudur:
$$ \hat K_\Omega = \Bigl\{ z \in \Omega : \lvert f(z) \rvert \le \max_K \lvert f \rvert \text{ şunların hepsi için: } f \in \mathcal{O}(\Omega) \Bigr\} . $$ {#eq:dhol-hull}
$K = \emptyset$ için $\hat K_\Omega = \emptyset$ koyarız. Her $K \subseteq \Omega$ kompakt kümesi için $\hat K_\Omega$ kompaktsa $\Omega$ kümesine **holomorf dışbükey bölge** (holomorphically convex domain) denir. @def:dhol-domain tanımındaki gibi, $\Omega$'nın bağlantılı olması gerekmez.
:::

Adın bir nedeni vardır. $\lvert f \rvert$'nin yerine $\mathbb{R}^n$ üzerindeki gerçek afin fonksiyonları koyun. Bir kapalı yarı uzay böyle bir fonksiyonla verilir ve $K$'nin kapalı dışbükey örtüsü, $K$'yi içeren kapalı yarı uzayların kesişimidir. Demek ki dışbükey örtü, hiçbir afin fonksiyonun $K$ üzerindeki maksimumundan daha büyük olmadığı noktaların kümesidir. $\hat K_\Omega$ örtüsü aynı biçimdedir, ama daha çok fonksiyonla. Daha çok fonksiyon daha küçük bir örtü verir.

::: proposition prop:dhol-hull (Örtünün özellikleri) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $K \subseteq \Omega$ kompakt olsun.

1. $K \subseteq \hat K_\Omega$'dır ve, $K \ne \emptyset$ ise, her $f \in \mathcal{O}(\Omega)$ için $\sup_{\hat K_\Omega} \lvert f \rvert = \max_K \lvert f \rvert$'dir. Örtü $\Omega$ içinde kapalıdır. $L$ kompaktsa ve $K \subseteq L \subseteq \Omega$ ise $\hat K_\Omega \subseteq \hat L_\Omega$'dır. Ayrıca $L \subseteq \hat K_\Omega$ ise iki örtü eşittir. Özel olarak, kompakt bir örtü kendi örtüsüdür.
2. $\hat K_\Omega$ örtüsü $K$'nin kapalı dışbükey örtüsünün içindedir. Demek ki sınırlıdır.
3. $\hat K_\Omega$ örtüsü, ancak ve ancak $\Omega$'nın kompakt bir altkümesinin içindeyse kompakttır.
:::

::: proof
*Madde 1.* İlk iki iddia tanımdan çıkar. Örtü $\{ z \in \Omega : \lvert f(z) \rvert \le \max_K \lvert f \rvert \}$ kümelerinin kesişimidir ve bunların her biri $\Omega$ içinde kapalıdır. Daha büyük bir kompakt kümenin maksimumları daha büyüktür, dolayısıyla $K \subseteq L$ için $\hat K_\Omega \subseteq \hat L_\Omega$'dır. $K \subseteq L \subseteq \hat K_\Omega$ için $\max_K \lvert f \rvert \le \max_L \lvert f \rvert \le \sup_{\hat K_\Omega} \lvert f \rvert = \max_K \lvert f \rvert$'dir. Demek ki $K$ ve $L$, @eq:dhol-hull içinde aynı koşulları verir.

*Madde 2.* $K \ne \emptyset$ olsun, $A$, $K$'nin kapalı dışbükey örtüsü olsun (@def:wtop-closed-convex-hull) ve $a \in \Omega \setminus A$ olsun. @cor:hahn-closed-convex sonucunu $\mathbb{C}^n = \mathbb{R}^{2n}$ gerçek normlu uzayı için kullanın. Bu, $\sup_A u < u(a)$ olan gerçek doğrusal bir $u$ fonksiyonu verir. $\ell(z) = u(z) - i \, u(iz)$ fonksiyonu gerçek doğrusaldır ve $\ell(iz) = u(iz) + i \, u(z) = i \ell(z)$'dir. Demek ki karmaşık doğrusaldır ve gerçek kısmı $u$'dur. O zaman $f = e^\ell$ holomorftur ve $\lvert f \rvert = e^u$'dur. Buradan $\lvert f(a) \rvert > \max_K \lvert f \rvert$ çıkar, dolayısıyla $a \notin \hat K_\Omega$'dır. $K$ kümesi kapalı bir yuvarın içindedir. Kapalı bir yuvar dışbükey ve kapalıdır, dolayısıyla $A$'yı içerir ve $\hat K_\Omega$ sınırlıdır.

*Madde 3.* Örtü kompaktsa böyle bir altkümenin kendisidir. $L \subset \Omega$ kompakt olmak üzere $\hat K_\Omega \subseteq L$ olduğunu varsayın. Örtü $\Omega$ içinde kapalıdır, dolayısıyla $\hat K_\Omega = \hat K_\Omega \cap L$, $L$ içinde kapalıdır. Kompakt bir kümenin kapalı bir altkümesi kompakttır.
:::

2\. madde gereğince örtü hiçbir zaman sonsuza gitmez. Yalnızca $\Omega$'nın bir sınır noktasına yaklaşırsa kompakt olmaz. Dışbükey bir $\Omega$ için bu olamaz, çünkü $K$'nin kapalı dışbükey örtüsü $\Omega$'nın kompakt bir altkümesidir (ayrıntıları @prop:dhol-operations verir).

## Dört örtü

::: example ex:dhol-torus (İki bölgede bir simit)
$K = \{ (z, w) : \lvert z \rvert = 1, \lvert w \rvert = 2 \}$ olsun.

*$\mathbb{C}^2$'de* örtü $B = \{ \lvert z \rvert \le 1, \lvert w \rvert \le 2 \}$ kapalı bidiskidir. $z$ ve $w$ koordinat fonksiyonları örtünün $B$'nin içinde olduğunu gösterir. Tersine, $(z, w) \in B$ ve $f \in \mathcal{O}(\mathbb{C}^2)$ olsun. Tek değişkendeki maksimum ilkesi (@cor:cif-maximum-boundary), önce $z$ sonra $w$ için, şunu verir:
$$ \lvert f(z, w) \rvert \le \max_{\lvert \zeta \rvert = 1} \lvert f(\zeta, w) \rvert \le \max_{\lvert \zeta \rvert = 1, \lvert \omega \rvert = 2} \lvert f(\zeta, \omega) \rvert . $$

*$\Omega = \mathbb{C} \times (\mathbb{C} \setminus \{0\})$ içinde* bir fonksiyon daha vardır: $\frac1w$. Bu, örtü üzerinde $\lvert w \rvert \ge 2$ verir. Demek ki örtü $\{ \lvert z \rvert \le 1, \lvert w \rvert = 2 \}$'nin içindedir. $w$ sabitken $z$'ye göre maksimum ilkesi gereğince bu kümeye eşittir. @fig:dhol-hull içinde birinci örtü bir dikdörtgen, ikincisi bir doğru parçasıdır.
:::

::: figure fig:dhol-hull {fig=n15-dhol-hull width=0.95 panels=2}
$\lvert z \rvert = 1$, $\lvert w \rvert = 2$ simidi, $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde bir noktadır. Solda: $\mathbb{C}^2$'deki örtüsü kapalı bidisktir. Sağda: $\mathbb{C} \times (\mathbb{C} \setminus \{0\})$ içindeki örtüsü, kapalı disk ile $\lvert w \rvert = 2$ çemberinin çarpımıdır. $w = 0$ doğrusu bu bölgeye ait değildir.
:::

::: example ex:dhol-circle (Bir Hartogs şeklinde bir çember)
$H$, @eq:dhol-figure Hartogs şekli olsun. $a \le \lvert z_0 \rvert < 1$ olan $z_0$'ı ve $b < c < 1$ olan $c$'yi sabitleyin ve $K = \{ (z_0, w) : \lvert w \rvert = c \}$ olsun. $f \in \mathcal{O}(H)$ olsun ve $F \in \mathcal{O}(\Delta^2)$, onun @thm:hart-figure teoreminden gelen genişlemesi olsun. $F(z_0, \cdot)$ için maksimum ilkesi gereğince $b < \lvert w \rvert \le c$ olan her $w$ için $\lvert f(z_0, w) \rvert \le \max_K \lvert f \rvert$'dir. Demek ki bu noktalar $\hat K_H$'ye aittir. $z - z_0$ ve $w$ fonksiyonları başka nokta olmadığını gösterir:
$$ \hat K_H = \{ (z_0, w) : b < \lvert w \rvert \le c \} . $$
Bu küme kompakt değildir. $\lvert w \rvert = b$ olan ve $H$'de bulunmayan $(z_0, w)$ noktalarına keyfî kadar yaklaşır. Demek ki $H$ holomorf dışbükey değildir.
:::

::: example ex:dhol-center (Merkezi çıkarılmış bidisk)
$\Omega = \Delta^2 \setminus \{0\}$ olsun ve $K$, yarıçapı $\frac12$ olan küre olsun. Her $f \in \mathcal{O}(\Omega)$, @cor:hart-isolated sonucunun 2. maddesi gereğince bir $F \in \mathcal{O}(\Delta^2)$'ye genişler. @thm:hsev-maximum gereğince $\lvert F \rvert$, $\overline{B}(0, \frac12)$ kapalı yuvarı üzerindeki maksimumunu küre üzerinde alır. Demek ki örtü, 0'ı çıkarılmış kapalı yuvarı içerir. @prop:dhol-hull önermesinin 2. maddesi gereğince daha büyük değildir. Demek ki $\hat K_\Omega = \overline{B}(0, \frac12) \setminus \{0\}$'dır ve bu kompakt değildir. $\Omega$ kümesi holomorf dışbükey değildir.
:::

$n = 1$ için her açık küme holomorf dışbükeydir. $K \subset \Omega \subseteq \mathbb{C}$ ve $p \notin \Omega$ ise $\frac{1}{z - p}$, her $z \in \hat K_\Omega$ için $\lvert z - p \rvert \ge \operatorname{dist}(p, K)$ verir. Demek ki örtünün $\Omega$'nın tümleyenine uzaklığı $K$'ninkiyle aynıdır ve örtü, önermenin 2. ve 3. maddesi gereğince kompakttır. Bir sonraki kısım bu eşitliği $\mathbb{C}^n$'de her holomorfluk bölgesi için ispatlar. Orada yardım edecek $\frac{1}{z - p}$ gibi tek başına yeten bir fonksiyon yoktur ve ispat bütün fonksiyonları birlikte kullanır.

::: check chk:dhol-hull
1. Bir $\{a\}$ noktasının $\Omega$ içindeki örtüsü nedir?
2. $K = \{ (z, 0) : \lvert z \rvert = 1 \} \subset \mathbb{C}^2$ olsun. $\hat K_{\mathbb{C}^2}$'yi bulmak için $z$ ve $w$ fonksiyonlarını ve maksimum ilkesini kullanın.
3. @ex:dhol-circle içinde bunun yerine $\lvert z_0 \rvert < a$ seçin. Örtü şimdi nedir ve kompakt mıdır?
:::

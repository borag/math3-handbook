---
title: Doğal sınırlar
source: content/N5-complex-analysis/12-gamma-zeta/03-gz-natural-boundary.md
source_hash: "e26f7e67"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sum z^n$ serisi $|z| = 1$ üzerinde durur, çünkü toplamının $1$'de bir kutbu vardır ve devamı diğer bütün noktalara ulaşır. Bazı seriler çemberin her noktasında durur. Bu kısım böyle serileri verir ve bir sınırın ötesine devam etmenin mümkün olduğu bir durumu gösterir.

## Regüler ve tekil noktalar

$f(z) = \sum a_n (z - c)^n$ serisinin yakınsaklık yarıçapı $R$ olsun, $0 < R < \infty$ ve $D = D(c, R)$ olsun. $|\zeta - c| = R$ olan bir $\zeta$ noktası için, merkezi $\zeta$ olan bir $E$ diski ve $E$ üzerinde holomorf olup $E \cap D$ üzerinde $g = f$ olan bir $g$ fonksiyonu varsa, $\zeta$ noktasına $f$'nin *regüler noktası* denir. Aksi halde $\zeta$, $f$'nin *tekil noktası*dır. Regüler noktalar çemberin açık bir alt kümesini oluşturur, çünkü aynı $E$ diski çemberin yakındaki noktaları için de iş görür.

Çemberin en az bir noktası tekildir. Bütün noktalar regüler olsaydı, çember $g_k$ fonksiyonlarına sahip sonlu sayıda $E_k$ diskiyle örtülürdü. Bunlardan herhangi ikisi $E_k \cap E_l \cap D$ üzerinde uyuşur, dolayısıyla özdeşlik teoremi gereğince $E_k \cap E_l$ üzerinde de uyuşur. $f$ ile birlikte $D(c, R + \delta)$ diski üzerinde bir holomorf fonksiyon tanımlarlar. @thm:cif-analytic gereğince bu fonksiyonun $c$ noktasındaki serisi, yani $f$'nin serisi, bu daha büyük disk üzerinde yakınsardı. Bu ise @thm:cps-cauchy-hadamard ile çelişir.

::: definition def:gz-natural-boundary (Doğal sınır)
Çemberin her noktası $f$'nin tekil noktasıysa, $|z - c| = R$ çemberine $f$ serisinin **doğal sınır**ı (natural boundary) denir. Daha genel olarak, $f$ bir $U$ bölgesi üzerinde holomorf olsun. Hiçbir sınır noktası için, merkezi bu nokta olan bir $E$ diski ve $E$ üzerinde holomorf olup $E \cap U$ kümesinin bir bileşeninde $f$ ile uyuşan bir $g$ fonksiyonu yoksa, $U$'nun sınırı $f$'nin doğal sınırıdır.
:::

::: lean def:gz-natural-boundary
:::

Çember doğal sınırsa, $(f, D)$ elemanının bir yol boyunca hiçbir devamı kapalı diskin dışına çıkamaz. Yani seri fonksiyonun tamamını zaten verir.

## Boşluklu bir seri

::: proposition prop:gz-lacunary (Devam ettirilemeyen bir seri) {lean="none: needs the growth of the series on the radii to all roots of unity of order a power of 2; the proof is long"}
$f(z) = \sum_{n \ge 0} z^{2^n}$ serisinin yarıçapı $1$'dir ve birim çember onun doğal sınırıdır.
:::

::: proof
Katsayılar $0$ ve $1$'dir ve sonsuz sayıda katsayı $1$'dir, dolayısıyla yarıçap $1$'dir. $w$, mertebesi $2^m$ olan bir birim kök olsun. $n \ge m$ için $w^{2^n} = 1$ olur, dolayısıyla $0 < r < 1$ için şu eşitlik geçerlidir:
$$ f(rw) = \sum_{n < m} (rw)^{2^n} + \sum_{n \ge m} r^{2^n} . $$
Birinci toplamın modülü en çok $m$'dir. İkinci toplam her $N$ için en az $\sum_{n = m}^{N} r^{2^n}$ kadardır ve bu, $r \to 1$ iken $N - m + 1$'e yakınsar. Böylece $|f(rw)| \to \infty$ olur ve $w$ regüler nokta değildir: regüler bir noktanın $w$ yakınında $g$'nin sınırlı olduğu bir $E$ diski vardır. Bütün $m$ değerleri için mertebesi $2^m$ olan birim kökler çemberde yoğundur. Tekil noktalar kapalı bir küme oluşturur, dolayısıyla her nokta tekildir.
:::

@fig:gz-natural-boundary içindeki resim, $|f|$'nin üç yarıçap boyunca büyümesini gösteriyor. Büyüme yavaştır: $\frac{1}{1 - r}$ her iki katına çıktığında yaklaşık bir birim artar.

::: figure fig:gz-natural-boundary {fig=n5-gz-natural-boundary width=0.52}
$f(z) = \sum z^{2^n}$ fonksiyonunun, $w = 1$, $w = i$ (kesikli) ve $w = e^{i\pi/4}$ birim köklerine giden $rw$, $0 \le r < 1$, yarıçapları boyunca modülü; $\log_{10} \frac{1}{1 - r}$ değerine karşı çizilmiştir. $r = 1 - 10^{-6}$ iken $w = 1$ için modül $19.60$'tır ve $\log_2 10^6 = 19.93$ değerine yakındır. Her yarıçapta modül sınırsız büyür.
:::

İspat yalnızca üslerin arasındaki büyük boşlukları kullanır. Hadamard, büyük boşlukların her zaman yeterli olduğunu ispatlamıştır [@hadamard1892].

::: theorem thm:gz-gap (Hadamard boşluk teoremi) {lean="none: the gap theorem of Hadamard is not in Mathlib; the proof is long"}
$f(z) = \sum_{k \ge 0} a_k z^{n_k}$ serisinin yarıçapı $1$ olsun ve üsler, sabit bir $\lambda > 1$ ile her $k$ için $n_{k+1} \ge \lambda n_k$ koşulunu sağlasın. O zaman birim çember $f$'nin doğal sınırıdır.
:::

Teoremi ispatlamıyoruz. $\sum z^{n!}$ ve $\sum 2^{-k} z^{3^k}$ serileri teoremin koşulunu sağlar. İkincisi kapalı disk üzerinde düzgün yakınsar, dolayısıyla toplamı çembere kadar süreklidir ve yine de hiçbir noktada çemberin ötesine devam ettirilemez. Demek ki doğal sınır, $f$'nin çembere yakın büyümesinden kaynaklanmaz.

## Devam olarak yansıma

Schwarz yansıma ilkesi (@thm:harm-schwarz-reflection), bir sınırın ötesine devam etmek için bir araçtır. $U$, $\mathbb{R}$'ye göre simetrik bir bölge, $U^+$ onun üst yarı düzlemdeki parçası ve $I = U \cap \mathbb{R}$ olsun. $f$, $U^+$ üzerinde holomorf, $U^+ \cup I$ üzerinde sürekli ve $I$ üzerinde gerçek değerliyse, şu fonksiyon $U$ üzerinde holomorftur:
$$ F(z) = \begin{cases} f(z) , & z \in U^+ \cup I , \\ \overline{f(\bar z)} , & z \in U^- , \end{cases} $$
Böylece $I$'nın her noktası $f$'nin regüler noktasıdır ve $F$, $f$'nin $I$'nın ötesindeki devamıdır.

::: check chk:gz-natural-boundary
1. Seri kapalı disk üzerinde mutlak yakınsak olduğu halde $1$ noktasının $\sum \frac{z^n}{n^2}$ için bir tekil nokta olduğunu gösterin.
2. $\frac{1}{1 + z^2}$ için birim çemberin hangi noktaları tekildir?
3. $\sum z^{n^2}$ serisi @thm:gz-gap teoreminin koşulunu sağlar mı?
:::

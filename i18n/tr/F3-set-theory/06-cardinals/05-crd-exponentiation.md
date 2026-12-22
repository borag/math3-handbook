---
title: Üs alma
source: content/F3-set-theory/06-cardinals/05-crd-exponentiation.md
source_hash: "3f6910bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\lambda$ elemanlı bir kümeden $\kappa$ elemanlı bir kümeye giden bir fonksiyon, her biri $\kappa$ değer arasından olmak üzere $\lambda$ seçim yapar. Sonlu kümeler için bu tür $\kappa^\lambda$ fonksiyon vardır. Bu kısım, herhangi iki kardinalin kuvvetini bu biçimde tanımlar, yasalarını ispatlar ve $\mathbb{R}$'nin büyüklüğünü hesaplar.

## Tanım

$B$'den $A$'ya giden fonksiyonların kümesi, @prop:zrel-functions-set gereğince bir kümedir. Bölüm 2 bu kümeyi $A^B$ diye yazdı. Bu kısımda onu ${}^{B}A$ diye yazıyoruz, böylece $\kappa^\lambda$ kardinal için serbest kalır.

Bu kısımdan itibaren seçim aksiyomunu, Bölüm 7'nin ispatladığı biçimiyle kullanırız: her kümenin bir iyi sıralaması vardır. İkili dizilerin kümesi ${}^{\omega}2$, $\mathbb{R}$ ile eşgüçlüdür ve ZF onun bir iyi sıralaması olduğunu ispatlamaz. Bu yüzden kuvvet, $\kappa = 2$ ve $\lambda = \aleph_0$ için bile seçim ister.

::: definition def:crd-power (Kardinallerin kuvveti)
$\kappa$ ve $\lambda$ kardinalleri için kuvvet, $\kappa^\lambda = |{}^{\lambda}\kappa|$ ile tanımlanır. Bu, $\lambda$'dan $\kappa$'ya giden fonksiyonların kümesinin büyüklüğüdür. Bu işleme **kardinal üs alma** (cardinal exponentiation) denir.
:::

::: lean def:crd-power
:::

Toplamda olduğu gibi, kardinal kümelere bağlı değildir: $A \approx \kappa$ ve $B \approx \lambda$ ise $|{}^{B}A| = \kappa^\lambda$ olur. $g \colon A \to \kappa$ birebir örten fonksiyonu ve $h \colon \lambda \to B$ birebir örten fonksiyonu, $f \mapsto g \circ f \circ h$ birebir örten fonksiyonunu verir.

Sonlu $m$ ve $n$ için $n$'den $m$'ye giden bir fonksiyon, her biri $m$ değerden biri olan $n$ değerlik bir listedir. Bu yüzden F1'deki gibi $m^n$ tane fonksiyon vardır. @fig:crd-exponent-tree içindeki resim, $3$'ten $2$'ye giden $2^3 = 8$ fonksiyonu gösterir. $\lambda = 0$ durumu $\kappa^0 = 1$ verir, çünkü boş fonksiyon $\emptyset$'den çıkan tek fonksiyondur. $\lambda \ge 1$ ise $0^\lambda = 0$ olur.

::: figure fig:crd-exponent-tree {fig=f3-crd-exponent-tree width=0.7}
$3$'ten $2$'ye giden fonksiyonlar, bir ikili ağacın yaprakları olarak. Ağaç önce $f(0)$'ı, sonra $f(1)$'i, sonra $f(2)$'yi seçer. Her yaprak, değerlerinin dizisi olarak yazılan bir fonksiyondur. $2^3 = 8$ yaprak vardır.
:::

## Kuvvet kümeleri

$A$'nın bir $S$ alt kümesi, $S$ üzerinde $1$, dışında $0$ olan karakteristik fonksiyonuyla belirlenir. $S$'yi karakteristik fonksiyonuna götüren dönüşüm, $\mathcal{P}(A)$'dan ${}^{A}2$'ye birebir örten bir fonksiyondur. Böylece

$$
|\mathcal{P}(A)| = 2^{|A|}.
$$

Cantor teoremi, @thm:cantor-power-set, artık her $\kappa$ kardinali için $\kappa < 2^\kappa$ der. Yani en büyük kardinal yoktur ve kuvvet kümesi gitgide daha büyük kardinaller verir. Hartogs teoremi bir sonraki kardinal $\kappa^+$'yı verir ve $2^\kappa > \kappa$ olduğu için $\kappa^+ \le 2^\kappa$ olur.

::: pitfall
Ordinal olarak, Bölüm 5'e göre $2^\omega = \omega$ olur. Kardinal olarak, Cantor teoremine göre $2^{\aleph_0} > \aleph_0$ olur. Ordinal kuvvet $2^\omega$, $\omega$'dan $2$'ye giden fonksiyonlardan yalnızca sonlu sayıda yer dışında $0$ olanları sayar. Kardinal kuvvet bütün fonksiyonları sayar.
:::

## Yasalar

::: proposition prop:crd-power-laws (Kuvvetlerin yasaları)
Bütün $\kappa$, $\lambda$ ve $\mu$ kardinalleri için:

1. $\kappa^{\lambda + \mu} = \kappa^\lambda \cdot \kappa^\mu$;
2. $(\kappa^\lambda)^\mu = \kappa^{\lambda \cdot \mu}$;
3. $(\kappa \cdot \lambda)^\mu = \kappa^\mu \cdot \lambda^\mu$;
4. $\kappa \le \kappa'$ ve $\lambda \le \lambda'$ ise ve $\kappa = \lambda = 0$ değilse, $\kappa^\lambda \le \kappa'^{\lambda'}$.
:::

::: proof
1. $B$ ve $C$ ayrık olsun. $B \cup C$ üzerindeki bir fonksiyon, biri $B$ üzerinde, biri $C$ üzerinde olan bir fonksiyon ikilisidir. $f \mapsto (f \restriction B, f \restriction C)$ dönüşümü, ${}^{B \cup C}A$'dan ${}^{B}A \times {}^{C}A$'ya birebir örten bir fonksiyondur.
2. $C$'den ${}^{B}A$'ya giden bir $F$ fonksiyonu, $B \times C$ üzerinde $(b, c) \mapsto F(c)(b)$ fonksiyonunu verir. $B \times C$ üzerindeki her fonksiyon tek bir $F$'den gelir, bu yüzden bu dönüşüm ${}^{C}({}^{B}A)$'dan ${}^{B \times C}A$'ya birebir örten bir fonksiyondur.
3. $A \times A'$ içine giden bir fonksiyon, iki koordinatı yoluyla, biri $A$ içine, biri $A'$ içine giden bir fonksiyon ikilisidir.
4. $\kappa = 0$ ise $\lambda \ge 1$ olur ve $\kappa^\lambda = 0$ olur. Aksi hâlde $a_0 \in \kappa$ seçin. $f \in {}^{\lambda}\kappa$ fonksiyonunu, $\lambda$ üzerinde $f$, $\lambda$ dışında $a_0$ olan $\lambda'$ üzerindeki fonksiyona gönderin. Bu, ${}^{\lambda'}\kappa'$ içine birebir bir fonksiyondur.
:::

::: lean prop:crd-power-laws
:::

Madde 2, F1'deki şu kuraldır: iki değişkenli bir fonksiyon, değerleri fonksiyon olan tek değişkenli bir fonksiyondur. Programcılar buna currying der.

## Gerçek sayıların büyüklüğü

::: proposition prop:crd-continuum (Süreklilik kardinali)
$|\mathbb{R}| = 2^{\aleph_0} = \aleph_0^{\aleph_0}$. Bu kardinal $\mathfrak{c}$ diye yazılır ve süreklilik kardinalidir.
:::

::: proof
Her $x$ gerçek sayısı, $\{q \in \mathbb{Q} : q < x\}$ kümesiyle, yani $x$'in kesimiyle belirlenir. Böylece $\mathbb{R} \preceq \mathcal{P}(\mathbb{Q})$ olur ve $|\mathbb{Q}| = \aleph_0$ olduğu için $|\mathcal{P}(\mathbb{Q})| = 2^{\aleph_0}$ olur. Öbür yönde, $S \subseteq \omega$ kümesini şu gerçek sayıya gönderin:

$$
x_S = \sum_{n \in S} \frac{2}{3^{n + 1}}.
$$

İki farklı $S$ ve $T$ kümesi farklı gerçek sayılar verir. $n$, kümelerden birinde olup öbüründe olmayan en küçük eleman olsun ve diyelim ki $n \in S$. $n$'den önceki terimler aynıdır. $n$'nin terimi $x_S$'ye $2/3^{n + 1}$ ekler ve $x_T$'nin sonraki bütün terimleri en çok $1/3^{n + 1}$ ekler. Böylece $x_S > x_T$ olur ve $\mathcal{P}(\omega) \preceq \mathbb{R}$ elde edilir. @thm:schroeder-bernstein gereğince $|\mathbb{R}| = 2^{\aleph_0}$ olur.

İkinci eşitlik için $2 \le \aleph_0 \le 2^{\aleph_0}$ yazılır. @prop:crd-power-laws içindeki madde 4 ve madde 2 şunu verir:

$$
2^{\aleph_0} \le \aleph_0^{\aleph_0} \le (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0 \cdot \aleph_0} = 2^{\aleph_0},
$$

burada $\aleph_0 \cdot \aleph_0 = \aleph_0$ eşitliği @sec:crd-arithmetic kısmından gelir.
:::

::: lean prop:crd-continuum
:::

Aynı hesap, $n \ge 1$ için $|\mathbb{R}^n| = \mathfrak{c}^n = 2^{\aleph_0 \cdot n} = \mathfrak{c}$ ve $|\mathbb{R}^{\omega}| = \mathfrak{c}^{\aleph_0} = \mathfrak{c}$ sonuçlarını verir. Yani düzlemde ve bütün gerçek sayı dizilerinin uzayında, doğrudakiyle aynı sayıda nokta vardır. Cantor bu olgulardan ilkini 1878'de ispatladı.

Cantor teoremi gereğince $\aleph_0 < \mathfrak{c}$ olur, dolayısıyla $\aleph_1 \le \mathfrak{c}$ olur. Süreklilik hipotezi $\mathfrak{c} = \aleph_1$ der. Bölüm 8, $\mathfrak{c} \ne \aleph_\omega$ olduğunu gösterir. Bu, ZFC'nin $\mathfrak{c}$'nin değeri hakkında ispatladığı az sayıdaki şeyden biridir.

::: example ex:crd-finite-powers ($\aleph_0^n$ ve $n^{\aleph_0}$)
Her $n \ge 1$ doğal sayısı için @thm:crd-hessenberg gereğince $\aleph_0^n = \aleph_0$ olur. Her $n \ge 2$ doğal sayısı için $n^{\aleph_0} = 2^{\aleph_0}$ olur, çünkü $2^{\aleph_0} \le n^{\aleph_0} \le (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$. $0$'dan $9$'a kadar rakamlardan oluşan dizilerin sayısı, ikili dizilerin sayısı kadardır.
:::

::: check chk:crd-exponentiation
1. $3^2$, $2^3$, $1^{\aleph_0}$ ve $\aleph_0^2$ değerlerini kardinal olarak hesaplayın.
2. $(2^{\aleph_0})^{\aleph_1} = 2^{\aleph_1}$ olduğunu gösterin.
3. Hangisi daha büyüktür: Bölüm 5'teki ordinal $2^\omega$ mı, yoksa kardinal $2^{\aleph_0}$ mı?
:::

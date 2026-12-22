---
title: Maksimum modül ilkesi
source: content/N5-complex-analysis/04-integral-formula/06-cif-maximum.md
source_hash: "491a714f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ortalama değer özelliği @eq:cif-mean-value, $f(a)$ değerinin $f$ fonksiyonunun $a$ merkezli her küçük çember üzerindeki ortalaması olduğunu söyler. Karmaşık sayıların ortalamasının modülü, bu sayıların en büyüğünün modülünden büyük olmaz ve ancak hepsi birbirine eşitse en büyüğe eşit olur. Bu, karmaşık analizin en çok kullanılan eşitsizliğini verir.

## İlke

::: theorem thm:cif-maximum-modulus (Maksimum modül ilkesi)
$U$ bir bölge ve $f$, $U$ üzerinde holomorf olsun. $|f|$ fonksiyonunun $a \in U$ noktasında yerel bir maksimumu varsa $f$, $U$ üzerinde sabittir.
:::

::: proof
$D(a, R) \subseteq U$ içindeki her $z$ için $|f(z)| \le |f(a)|$ olsun. $0 < r < R$ için @eq:cif-mean-value şunu verir:
$$ |f(a)| \le \frac{1}{2\pi} \int_0^{2\pi} |f(a + re^{it})| \, dt \le |f(a)| . $$
Demek ki ortadaki integral $|f(a)|$ değerine eşittir. $|f(a)| - |f(a + re^{it})| \ge 0$ sürekli fonksiyonunun integrali $0$ olduğundan bu fonksiyon her $t$ için sıfırdır. Böylece her $C(a, r)$ çemberi üzerinde $|f| = |f(a)|$ olur. Yani $|f|$, $D(a, R)$ diski üzerinde sabittir ve @prop:hol-modulus-constant gereğince $f$ de bu disk üzerinde sabittir. @thm:cif-identity gereğince $f$, $U$ üzerinde sabittir.
:::

::: lean thm:cif-maximum-modulus
:::

Bu, **maksimum modül ilkesi**dir (maximum modulus principle). Sabit olmayan bir holomorf fonksiyonun bölgesinin içinde en büyük modülü yoktur. Sınırlı bir bölge için en büyük değerin nerede olduğunu söyler: sınırda.

::: corollary cor:cif-maximum-boundary (Maksimum sınırdadır)
$U$ sınırlı bir bölge olsun. $f$, $\bar U$ kapanışı üzerinde sürekli ve $U$ üzerinde holomorf olsun. O zaman $|f|$, $\bar U$ üzerindeki en büyük değerini $\partial U$ sınırının bir noktasında alır. Bu değeri $U$ içindeki bir noktada da alıyorsa $f$ sabittir.
:::

::: proof
$\bar U$ kapalı ve sınırlıdır, dolayısıyla kompakttır (@thm:cpt-heine-borel). $|f|$ en büyük değerini $\bar U$ içindeki bir $b$ noktasında alır (@thm:mcont-extreme-value). $b \in U$ ise $|f|$ fonksiyonunun $b$ noktasında yerel bir maksimumu vardır ve @thm:cif-maximum-modulus gereğince $f$, $U$ üzerinde sabittir. Süreklilikten dolayı $\bar U$ üzerinde de sabittir ve en büyük değer $\partial U$ üzerinde de alınır. $U$ sınırlı ve $\mathbb{C}$ bağlantılı olduğundan $\partial U$ boş değildir.
:::

::: lean cor:cif-maximum-boundary
:::

Demek ki sınırda geçerli olan bir üst sınır, içeride de geçerlidir: $\partial U$ üzerinde $|f| \le M$ ise $U$ üzerinde de $|f| \le M$ olur. Holomorf fonksiyonlar için eşitsizliklerin çoğu böyle ispatlanır. Bölüm 9'daki Schwarz lemmasından Bölüm 11'deki büyüme teoremlerine kadar bu yol izlenir.

::: example ex:cif-maximum-square (Bir karede maksimum)
$f(z) = z^2 - 1$ fonksiyonunu $Q = [-1.5, 1.5]^2$ kapalı karesinde alın. @fig:cif-maximum, $|f|$ fonksiyonunun seviye eğrilerini gösteriyor. Bunlar $|z - 1||z + 1| = c$ biçimindeki Cassini ovalleridir. $x = 1.5$ kenarında $|f|^2 = |2.25 - y^2 - 1 + 3yi|^2 = (1.25 - y^2)^2 + 9y^2$ olur ve bu değer $|y|$ ile artar. $y = 1.5$ kenarında $|f|^2 = (x^2 - 3.25)^2 + 9x^2$ değeri $|x|$ ile artar. Diğer iki kenar simetri nedeniyle aynıdır. Demek ki $|f|$ fonksiyonunun $Q$ üzerindeki en büyük değeri dört köşededir: $|(1.5 + 1.5i)^2 - 1| = |{-1} + 4.5i| = \sqrt{21.25} \approx 4.61$.
:::

::: figure fig:cif-maximum {fig=n5-cif-maximum width=0.45}
$[-1.5, 1.5]^2$ karesi üzerinde $|z^2 - 1| = c$ seviye eğrileri: $c = 0.5$ ($\pm 1$ noktalarının çevresinde iki küçük oval), $c = 1$ ($0$ noktasından geçen lemniskat) ve $c = 1.5$, $2$, $3$. $|z^2 - 1|$ fonksiyonunun kare üzerindeki en büyük değeri $4.61$, noktalarla işaretlenmiş dört köşededir. En küçük değeri $0$, içerideki $\pm 1$ sıfırlarındadır.
:::

## Minimum modül ilkesi

$|f|$ fonksiyonunun en küçük değeri, @fig:cif-maximum içindeki $\pm 1$ sıfırlarının gösterdiği gibi, bölgenin içinde olabilir. $f$ fonksiyonunun sıfırı yoksa $1/f$ fonksiyonuna uygulanan ilke bunu engeller.

::: corollary cor:cif-minimum-modulus (Minimum modül ilkesi)
$U$ bir bölge ve $f$, $U$ üzerinde holomorf olsun ve $U$ içinde sıfırı bulunmasın. $|f|$ fonksiyonunun $U$ içindeki bir noktada yerel bir minimumu varsa $f$ sabittir.
:::

::: proof
$1/f$ fonksiyonu $U$ üzerinde holomorftur. $|1/f|$ fonksiyonunun yerel maksimumu, $|f|$ fonksiyonunun yerel minimumunun olduğu yerdedir. @thm:cif-maximum-modulus teoremini uygulayın.
:::

::: lean cor:cif-minimum-modulus
:::

Minimum modül ilkesi, @thm:cif-fta için ikinci bir ispat verir. $p$ sabit olmayan bir polinom olsun. $|z| \to \infty$ iken $|p(z)| \to \infty$ olduğundan, $|p|$ fonksiyonunun büyük bir kapalı disk üzerindeki en küçük değeri diskin içinde alınır. @cor:cif-minimum-modulus gereğince $p$ polinomunun orada bir sıfırı olmalıdır.

$f$ fonksiyonunun gerçek kısmı da aynı ilkeye uyar. $u = \operatorname{Re} f$ fonksiyonunun $a$ noktasında yerel bir maksimumu olsaydı $|e^f| = e^u$ fonksiyonunun da olurdu. O zaman $e^f$ sabit olurdu ve $f$ bölge üzerinde sabit olurdu. Bölüm 8, maksimum ilkesini bütün harmonik fonksiyonlar için ispatlar.

::: check chk:cif-maximum
1. $|e^z|$ fonksiyonunun $[0, 1] \times [0, 1]$ kapalı karesi üzerindeki en büyük değerini ve bu değerin nerede alındığını bulun.
2. $f$, $\bar{\mathbb{D}}$ kümesini içeren bir komşulukta holomorf olsun. Çember üzerinde $|f| \le 1$ ve $f(0) = 1$ olsun. $f = 1$ olduğunu gösterin.
3. $\mathbb{D}$ üzerinde holomorf ve $\bar{\mathbb{D}}$ üzerinde sürekli olan, modülünün $0$ noktasında yerel bir minimumu bulunan bir fonksiyon verin ve bunun @cor:cif-minimum-modulus ile neden çelişmediğini açıklayın.
:::

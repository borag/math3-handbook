---
title: "Rezidüler"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/06-sdf-residues.md
source_hash: "0f5705eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir diferansiyelin Laurent serisinde $1/z$'nin katsayısı haritaya bağlı değildir. Bu, rezidüdür. Kompakt bir yüzey üzerinde meromorf bir diferansiyelin rezidülerinin toplamı $0$'dır. Bu, meromorf bir fonksiyonun nerelerde kutbu olabileceğini kısıtlar.

## Bir noktadaki rezidü

::: definition def:sdf-residue (Bir diferansiyelin rezidüsü)
$p \in X$ olsun ve $\omega$, $p$'nin bir $U$ komşuluğu için $U \setminus \{ p \}$ üzerinde holomorf bir diferansiyel olsun. $z$, $p$ merkezli bir harita olsun ve $0 < |z| < r$ üzerinde $f(z) = \sum_{n \in \mathbb{Z}} c_n z^n$ Laurent serisiyle $\omega = f(z) \, dz$ olsun. $\omega$'nın $p$'deki rezidüsü, yani **meromorf diferansiyelin rezidüsü** (residue of a meromorphic differential), şudur:
$$ \operatorname{Res}_p \omega = c_{-1} . $$ {#eq:sdf-residue}
$p$ bir esas tekillik olduğunda da aynı tanımı kullanırız.
:::

::: lean def:sdf-residue
:::

::: proposition prop:sdf-residue-chart (Rezidü haritaya bağlı değildir) {lean="none: Mathlib has no rule for the change of Laurent coefficients under a holomorphic change of coordinate"}
Her küçük $\rho > 0$ için $\operatorname{Res}_p \omega = \frac{1}{2 \pi i} \int_{|z| = \rho} \omega$'dır; burada çember saat yönünün tersine dolaşılır. $\operatorname{Res}_p \omega$ sayısı $p$ merkezli her harita için aynıdır.
:::

::: proof
Formül, $z$ haritasındaki @eq:res-residue-integral eşitliğidir. $w$, $p$ merkezli başka bir harita ve $c'_{-1}$, $\omega$'nın $w$'deki katsayısı olsun. Küçük $\rho$ için $|z| = \rho$ çemberi, delinmiş bir $0 < |w| < r'$ diskinde kapalı bir yoldur. Bunun $w$-düzleminde $0$ çevresindeki dolanım sayısı, $w(z)$'nin $|z| < \rho$'daki sıfırlarının sayısıdır (@thm:argp-argument-principle) ve bu sayı $1$'dir. Demek ki $w$ haritasında @thm:res-residue-theorem gereğince $\omega$'nın onun boyunca integrali $2 \pi i \, c'_{-1}$'dir. O hâlde $c'_{-1} = c_{-1}$'dir.
:::

Bir yüzey üzerinde bir fonksiyonun rezidüsü yoktur: $w = 2z$ haritasında $1/z$ fonksiyonu $2/w$'dir. Oysa $dz/z = dw/w$'dir.

@prop:sdf-residue-chart gereğince, $F$, $U \setminus \{ p \}$ üzerinde holomorf ise $dF$'nin rezidüsü $0$'dır, çünkü $dF$'nin bir ilmek boyunca integrali $0$'dır. Meromorf bir $f \neq 0$ fonksiyonu için @eq:sdf-order-df eşitliğinden sonraki formül şunu verir:
$$ \operatorname{Res}_p \frac{df}{f} = \operatorname{ord}_p f . $$ {#eq:sdf-residue-log}

## Rezidü teoremi

::: theorem thm:sdf-residue-theorem (Kompakt bir yüzey üzerinde rezidü teoremi) {lean="none: Mathlib has no integration of forms on a compact surface and no theorem of Stokes on a manifold"}
$X$ kompakt bir Riemann yüzeyi, $S \subset X$ sonlu bir küme ve $\omega$, $X \setminus S$ üzerinde holomorf bir diferansiyel olsun. O zaman
$$ \sum_{p \in S} \operatorname{Res}_p \omega = 0 . $$ {#eq:sdf-residue-theorem}
Özel olarak, $X$ üzerindeki meromorf bir diferansiyelin rezidülerinin toplamı $0$'dır.
:::

::: proof
Her $p \in S$ için $p$ merkezli bir $z_p$ haritası ve, diskler ikişer ikişer ayrık olacak kadar küçük, kapalı bir $D_p = \{ |z_p| \leq \rho \}$ diski alın. $M$, $X$'ten disklerin içleri çıkarılınca kalan küme olsun. $M$ kompakttır, sınırı pürüzsüzdür ve @thm:sdf-closed gereğince $\omega$ onun üzerinde kapalıdır. Sınır yönlendirmesinde $M$, $\partial M$'nin solunda kalır, dolayısıyla $\partial M$ her $|z_p| = \rho$ çemberi boyunca saat yönünde ilerler (@fig:sdf-residues). @eq:sdf-stokes ve @prop:sdf-residue-chart gereğince
$$ 0 = \int_M d\omega = \int_{\partial M} \omega = - \sum_{p \in S} \int_{|z_p| = \rho} \omega = - 2 \pi i \sum_{p \in S} \operatorname{Res}_p \omega . $$
Kompakt $X$ yüzeyi üzerindeki meromorf bir diferansiyelin sonlu sayıda kutbu vardır, dolayısıyla birinci iddia ona uygulanır.
:::

::: figure fig:sdf-residues {fig=g6-sdf-residues width=0.75}
Cinsi $2$ olan bir yüzey üzerinde rezidü teoreminin ispatı. $p_1, p_2, p_3$ kutuplarının çevresindeki diskler çıkarılır. Kalan $M$ boyalıdır.
:::

Bu, **kompakt yüzeylerde rezidü teoremi**dir (residue theorem on compact surfaces). $D \subseteq X$, sınırı pürüzsüz olan herhangi bir kompakt bölge ise ve $\omega$, $D$'nin sonlu sayıda iç noktası dışında $D$'nin bir komşuluğu üzerinde holomorf ise aynı ispat şunu verir:
$$ \int_{\partial D} \omega = 2 \pi i \sum_{p \in D} \operatorname{Res}_p \omega . $$ {#eq:sdf-residue-region}

## İki durum

*Küre.* $f$, sonlu sayıda nokta dışında $\mathbb{C}$ üzerinde holomorf olsun ve $\omega = f(z) \, dz$ olsun. $\infty$'da, $w = 1/z$ ile, $\omega = - f(1/w) \, dw/w^2$'dir. Büyük $|z|$ için $f(z) = \sum c_n z^n$ ise $\operatorname{Res}_\infty \omega = - c_{-1}$'dir; bu, N5'in $\operatorname{Res}(f, \infty)$ sayısıdır. Demek ki $\mathbb{P}^1$ üzerinde @eq:sdf-residue-theorem yine @thm:res-sphere-sum teoremidir.

*Simit.* $\mathbb{C}/\Lambda$ üzerindeki meromorf bir fonksiyon eliptik bir $f$ fonksiyonudur ve $\operatorname{Res}_{[a]} (f \, dz) = \operatorname{Res}(f, a)$'dır. Bu, @thm:ell-residue-sum teoremini verir.

::: proposition prop:sdf-elliptic-residue (Yalnız bir basit kutup olamaz) {lean="none: the proof needs the residue theorem on a parallelogram, which Mathlib does not have"}
$f$, $\mathbb{C}/\Lambda$ üzerinde meromorf bir fonksiyon olsun. $f \, dz$'nin rezidülerinin toplamı $0$'dır. Demek ki $f$'nin yalnız bir kutbu olup bu kutbun basit olması mümkün değildir.
:::

::: proof
Birinci iddia @thm:sdf-residue-theorem teoremidir. Basit bir kutupta $f \, dz$'nin rezidüsü $0$ değildir, çünkü $dz$'nin sıfırı yoktur. Demek ki tek bir basit kutup olup başka kutup olmasaydı toplam $0$ olmazdı.
:::

## Kutuplar üzerinde bir kısıt

$X$ kompakt, $f$, $X$ üzerinde meromorf bir fonksiyon ve $\omega$, $X$ üzerinde holomorf bir diferansiyel olsun. O zaman $f \omega$ meromorf bir diferansiyeldir ve
$$ \sum_{p \in X} \operatorname{Res}_p (f \omega) = 0 \quad \text{şu formların her biri için: } \omega \in \Omega(X) . $$ {#eq:sdf-pole-constraint}
Her $\omega$, $f$'nin kutuplarındaki esas kısımları üzerine tek bir doğrusal denklem verir. $\mathbb{P}^1$ üzerinde hiçbir denklem yoktur, çünkü $\Omega(\mathbb{P}^1) = 0$'dır ve basit kesirlere ayırma gereğince sonlu sayıda noktadaki esas kısımların her seçimi ortaya çıkar (@prop:rsurf-sphere-functions).

::: example ex:sdf-two-poles ($y^2 = x^5 - 1$ üzerinde iki basit kutup)
$f$, $y^2 = x^5 - 1$ yüzeyi olan $X$ üzerinde, ikisi de basit olan tam iki kutbu bulunan meromorf bir fonksiyon olsun; kutuplar $y_1, y_2 \neq 0$ olmak üzere $p_1 = (x_1, y_1)$ ve $p_2 = (x_2, y_2)$ olsun. $p_j$ yakınında $x - x_j$ fonksiyonu bir haritadır ve $a_j \neq 0$ olmak üzere $f = a_j/(x - x_j) + \cdots$'dır. $dx/y$ ve $x \, dx/y$ diferansiyelleri $a_1/y_1 + a_2/y_2 = 0$ ve $a_1 x_1/y_1 + a_2 x_2/y_2 = 0$ verir. Demek ki $(x_1 - x_2) \, a_1/y_1 = 0$ ve $x_1 = x_2$'dir. $p_1 \neq p_2$ olduğundan $y_2 = - y_1$ ve buradan $a_1 = a_2$ olur. Demek ki iki kutup $x$-düzleminin aynı noktasının üzerinde olmak zorundadır. $1/(x - x_1)$ fonksiyonunun böyle kutupları vardır.
:::

Bölüm 6, tek kısıtın bu olduğunu gösterir: kompakt bir yüzeyin sonlu sayıda noktasındaki esas kısımlar ancak ve ancak @eq:sdf-pole-constraint bütün $\omega \in \Omega(X)$ için sağlanıyorsa meromorf bir fonksiyondan gelir.

::: check chk:sdf-residues
1. $z^3 \, dz/(z^2 - 1)$'in $\mathbb{P}^1$'in bütün noktalarındaki rezidülerini bulun ve toplamlarını kontrol edin.
2. Kompakt bir yüzey üzerindeki meromorf bir diferansiyelin biricik kutbu basit bir kutup olabilir mi? Biricik kutbu çift katlı bir kutup olabilir mi?
3. $y^2 = x^5 - 1$ üzerinde $x^2 \, dx/y$'nin bütün rezidülerini bulun.
:::

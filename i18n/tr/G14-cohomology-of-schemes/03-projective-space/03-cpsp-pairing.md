---
title: "Eşleme ve iz"
source: content/G14-cohomology-of-schemes/03-projective-space/03-cpsp-pairing.md
source_hash: "ced8798b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Formlar kohomoloji üzerinde etki eder

$A$ bir halka, $n \geq 1$, $P = \mathbb{P}^n_A$ ve $S = A[x_0, \dots, x_n]$ olsun. Bir $F \in S_d$ formu $\mathcal{O}(m) \to \mathcal{O}(m + d)$, $s \mapsto Fs$ morfizmasını ve böylece şu dönüşümü verir:
$$ F : H^i(P, \mathcal{O}(m)) \to H^i(P, \mathcal{O}(m + d)) . $$ {#eq:cpsp-action}
Kozincirler üzerinde bu, her kesiti $F$ ile çarpar. Demek ki $F$'ye göre toplamsaldır ve $FG$ çarpımı, önce $G$, sonra $F$ olarak etki eder. $i = 0$ için formların çarpımıdır. $i = n$ için $F$'nin kesirlerle çarpımıdır ve çarpmadan sonra, üssü $\geq 0$ olan bir değişken içeren bütün tek terimlileri atarız.

::: example ex:cpsp-transpose (Bir çarpma ve devriği)
$n = 1$ ve $F = x_0^2 + x_1^2$ olsun. $F : S_1 \to S_3$ dönüşümü $x_0$'ı $x_0^3 + x_0x_1^2$'ye, $x_1$'i $x_0^2x_1 + x_1^3$'e gönderir. $F : H^1(\mathcal{O}(-5)) \to H^1(\mathcal{O}(-3))$ dönüşümü, rankı $4$ olan bir modülden rankı $2$ olan bir modüle gider:

| sınıf | $\frac{1}{x_0^4x_1}$ | $\frac{1}{x_0^3x_1^2}$ | $\frac{1}{x_0^2x_1^3}$ | $\frac{1}{x_0x_1^4}$ |
| --- | --- | --- | --- | --- |
| $F$ çarpı sınıf | $\frac{1}{x_0^2x_1}$ | $\frac{1}{x_0x_1^2}$ | $\frac{1}{x_0^2x_1}$ | $\frac{1}{x_0x_1^2}$ |

Birinci sınıf için öteki çarpım $\frac{x_1}{x_0^4}$'tür ve bu, $H^1$'de $0$'dır. $x^a \leftrightarrow x^{-1-a}$ altında birbirine ait olan tabanları kullanırsak, ikinci dönüşümün matrisi birinci dönüşümün matrisinin devriğidir.
:::

$\eta \in H^n(P, \mathcal{O}(-n - 1))$, $\frac{1}{x_0x_1 \cdots x_n}$'nin sınıfı olsun. @thm:cpsp-cohomology gereğince bu modül $\eta$ tabanıyla serbesttir. $A$-modüllerinin bir $V \times W \to L$ çift doğrusal dönüşümü, hem $V \to \operatorname{Hom}_A(W, L)$ hem de $W \to \operatorname{Hom}_A(V, L)$ dönüşümü bir izomorfizma ise *mükemmeldir*.

::: theorem thm:cpsp-pairing (Formlar ve en üst derecedeki sınıflar dualdir) {lean="none: the statement uses the cohomology of the twisting sheaves on projective space, which this library has not stated yet"}
$A$ bir halka, $n \geq 1$ ve $m \in \mathbb{Z}$ olsun. Şu çift doğrusal dönüşüm
$$ H^0(P, \mathcal{O}(m)) \times H^n(P, \mathcal{O}(-m - n - 1)) \to H^n(P, \mathcal{O}(-n - 1)) = A\eta , \qquad (F, \alpha) \mapsto F\alpha $$ {#eq:cpsp-pairing}
mükemmeldir. $|a| = |b| = m$ ve bütün $a_j, b_j \geq 0$ olan $a, b$ üsleri için, $x^a$ ile $x^{-1-b} = \prod_j x_j^{-1-b_j}$'nin sınıfının çarpımı $a = b$ için $\eta$, $a \neq b$ için $0$'dır. $F \in S_d$ ise $F : H^n(P, \mathcal{O}(-m - d - n - 1)) \to H^n(P, \mathcal{O}(-m - n - 1))$ dönüşümü, $F : S_m \to S_{m+d}$'nin devriğidir.
:::

::: proof
İki tek terimlinin çarpımı $\prod_j x_j^{a_j - b_j - 1}$'dir. $a = b$ için bu $\frac{1}{x_0 \cdots x_n}$'dir. $a \neq b$ için $|a| = |b|$ olduğundan, bir $j$ için $a_j > b_j$'dir. O zaman $x_j$'nin üssü en az $0$'dır ve sınıf $0$'dır. $x^a$ tek terimlileri $S_m$'nin sonlu bir tabanıdır. $x^{-1-b}$ sınıfları ikinci modülün bir tabanıdır, çünkü $c \mapsto -1 - c$, bütün $c_j \geq 0$ olan üsler ile bütün $c_j \leq -1$ olan üslerin yerini değiştirir ve derece $-m - n - 1$ olur. Demek ki iki taban birbirinin dualidir ve eşleme mükemmeldir. $m < 0$ için iki modül de $0$'dır. Son iddia, $G \in S_m$ için $(FG)\alpha = G(F\alpha)$ demektir.
:::

Bu eşleme, derecesi $0$ olan bir sınıf için, Kısım 2.8'in [[cup-product-sheaf|kup çarpımıdır]]. @eq:cech-cup gereğince bir $s$ kesiti ve bir $c$ kozinciri $s \cdot c_{0 \dots n}$'yi verir. $n = 1$ için teorem @ex:cech-pairing örneğidir.

$A = k$ bir cisim ve $F \neq 0$ ise $F : S_m \to S_{m+d}$ birebirdir. Demek ki devriği örtendir: *sıfırdan farklı bir form, en üst derecedeki gruplar üzerinde örten bir dönüşüm olarak etki eder*. Yukarıdaki örnekte rank $2$'dir.

## Her koordinat hiperdüzlemi boyunca kutbu olan bir form

$A\eta$ modülünün bir tabanı vardır, ama taban koordinatlara bağlıdır. Her $x_i$'nin yerine $2x_i$'yi koyarsak (ve $2$, $A$'da tersinir bir eleman ise), $\eta$'nın yerine $2^{-n-1}\eta$ gelir. Kanonik demet bunu onarır.

$\Omega^p = \Lambda^p\Omega_{P/A}$ ve kanonik demet için $\omega = \Omega^n$ yazarız (@def:smo-canonical). $V$, $S_1$ serbest modülü olsun; elemanlarını diferansiyeller olarak düşünürsek tabanı $dx_0, \dots, dx_n$'dir. [[euler-sequence|Euler dizisi]] (@thm:smo-euler) şu olur:
$$ 0 \to \Omega^1 \xrightarrow{\ \theta\ } V \otimes_A \mathcal{O}(-1) \xrightarrow{\ \delta\ } \mathcal{O} \to 0 , \qquad \theta(dg) = \sum_j \frac{\partial g}{\partial x_j}\,dx_j , \qquad \delta(dx_j) = x_j . $$ {#eq:cpsp-euler-sequence}
Her $U_i$ üzerinde dizi parçalanır, dolayısıyla $\Lambda^p\theta : \Omega^p \to \Lambda^pV \otimes \mathcal{O}(-p)$ birebirdir. $\Omega^p$'yi bir alt demet olarak görürüz. $\delta$ dönüşümü dış kuvvetlere şöyle genişler:
$$ \delta(v_1 \wedge \dots \wedge v_p) = \sum_{k=1}^{p} (-1)^{k-1}\delta(v_k)\,v_1 \wedge \dots \wedge \widehat{v_k} \wedge \dots \wedge v_p . $$ {#eq:cpsp-contraction}
$\sigma = \delta(dx_0 \wedge \dots \wedge dx_n) = \sum_{i=0}^{n} (-1)^ix_i\,dx_0 \wedge \dots \wedge \widehat{dx_i} \wedge \dots \wedge dx_n$ olsun. $n = 1$ için bu $x_0\,dx_1 - x_1\,dx_0$'dır.

::: lemma lem:cpsp-sigma (Bir formla kanonik demet) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}

1. $g \mapsto g\sigma$ dönüşümü bir $\mathcal{O}(-n - 1) \to \omega$ izomorfizmasıdır. $U_0$ üzerinde, $t_i = x_i/x_0$ ile, $dt_1 \wedge \dots \wedge dt_n = x_0^{-n-1}\sigma$'dır.
2. $(g_{ij}) \in \operatorname{GL}_{n+1}(A)$ olmak üzere $x_i' = \sum_j g_{ij}x_j$ olsun ve $\sigma'$, $x_i'$ koordinatları için $\sigma$ formu olsun. O zaman $\sigma' = \det(g)\,\sigma$'dır.
:::

::: proof
$\theta(dt_i) = x_0^{-1}dx_i - x_0^{-2}x_i\,dx_0$'dır. Bu $n$ elemanın çarpımında $dx_0$ en çok bir kez geçebilir. Demek ki
$$ dt_1 \wedge \dots \wedge dt_n = x_0^{-n}\,dx_1 \wedge \dots \wedge dx_n - \sum_{i=1}^{n} x_0^{-n-1}x_i\,dx_1 \wedge \dots \wedge dx_0 \wedge \dots \wedge dx_n , $$
burada $dx_0$, $dx_i$'nin yerinde durur. Onu öne taşırsak $(-1)^{i-1}$ çarpanını elde ederiz. Demek ki toplam $x_0^{-n-1}\sigma$'dır. Sol taraf, $U_0$ üzerinde $\omega$'nın bir tabanıdır ve $x_0^{-n-1}$ orada $\mathcal{O}(-n-1)$'in bir tabanıdır. Demek ki $g \mapsto g\sigma$, $U_0$ üzerinde bir izomorfizmadır.

2\. maddede, @eq:cpsp-contraction formülünde koordinatlar geçmez ve $\delta(dx_i') = \sum_j g_{ij}x_j = x_i'$'dür. Demek ki $\sigma' = \delta(dx_0' \wedge \dots \wedge dx_n')$'dür ve @prop:talg-det-top gereğince $dx_0' \wedge \dots \wedge dx_n' = \det(g)\,dx_0 \wedge \dots \wedge dx_n$'dir. 1\. maddede başka bir $U_i$ kümesi için $x_0$ ile $x_i$'nin yerini değiştirin. 2\. madde gereğince bu, $\sigma$'yı bir işaretle değiştirir ve $U_0$ üzerindeki hesap uygulanır.
:::

Demek ki $i \neq n$ için $H^i(P, \omega) = 0$'dır ve $H^n(P, \omega)$, rankı $1$ olan bir serbest modüldür. Tabanı şunun sınıfıdır:
$$ \tau = \frac{\sigma}{x_0x_1 \cdots x_n} = \frac{dt_1}{t_1} \wedge \dots \wedge \frac{dt_n}{t_n} \qquad \text{şu küme üzerinde: } U_0 \cap \dots \cap U_n . $$ {#eq:cpsp-tau}
Burada **iz dönüşümü** (trace map), $t([\tau]) = 1$ olan $t : H^n(P, \omega) \to A$ izomorfizmasıdır. $n = 1$ için $U_0 \cap U_1$ üzerindeki $f(t_1)\,dt_1$'in sınıfını $f$'deki $t_1^{-1}$'in katsayısına, yani formun $t_1 = 0$'daki rezidüsüne gönderir.

## İz koordinatlara bağlı değildir

$\mathbb{P}^1$ üzerinde $x_0$ ile $x_1$'in yerini değiştirin. O zaman $\sigma$'nın işareti değişir. Ama örtü artık $U_0' = U_1$, $U_1' = U_0$'dır. $U_0' \cap U_1'$ üzerindeki bir $s$ kesitinin Čech sınıfı $c_{0'1'} = s$ ile verilir; eski numaralarla bu $c_{10} = s$'dir, dolayısıyla $c_{01} = -s$'dir. Bu işaret de değişir ve $\tau$'nun sınıfı aynıdır. Sonraki önerme bunu bütün koordinat değişimleri için söyler.

::: proposition prop:cpsp-trace (İz kanoniktir) {lean="none: the statement uses the canonical sheaf of projective space, which this library has not stated yet"}
$x_0', \dots, x_n'$, $S_1$ $A$-modülünün başka bir tabanı olsun. $U_i' = D_+(x_i')$, $\sigma'$ bu koordinatlar için $\sigma$ formu ve $\tau' = \frac{\sigma'}{x_0' \cdots x_n'}$ olsun. O zaman $(U_i')$ örtüsü için $\tau'$'nün sınıfı ile $(U_i)$ örtüsü için $\tau$'nun sınıfı $H^n(P, \omega)$'da eşittir. Demek ki $t$ koordinatlara bağlı değildir.
:::

::: proof
$x_i' = \sum_j g_{ij}x_j$ olsun. $\eta' \in H^n(P, \mathcal{O}(-n - 1))$, $(U_i')$ örtüsü için $\frac{1}{x_0' \cdots x_n'}$'nün sınıfı olsun. $P$ şeması aynı zamanda $x_i'$ koordinatlarıyla projektif uzaydır. Demek ki @thm:cpsp-cohomology gereğince $\eta'$ bir tabandır ve bir $u \in A^\times$ tersinir elemanıyla $\eta' = u\eta$'dır. @lem:cpsp-sigma gereğince iddia $\det(g) \cdot \eta' = \eta$, yani $u = \det(g)^{-1}$ demektir.

*Evrensel bir durum.* $(n + 1)^2$ tane $a_{ij}$ değişkeniyle $R = \mathbb{Z}[a_{ij}][\det^{-1}]$ olsun ve $u_R$, $(a_{ij})$ matrisi için bu tersinir eleman olsun. $R \to A$, $a_{ij} \mapsto g_{ij}$ homomorfizması bir $\mathbb{P}^n_A \to \mathbb{P}^n_R$ morfizması verir. Bu morfizma $x$ ve $x'$ için olan örtüleri $x$ ve $x'$ için olan örtülere geri çeker. @thm:cpsp-cohomology teoreminin 5. maddesi gereğince, iki koordinat sistemi için de, $\eta$'yı $\eta$'ya ve $\eta'$'yü $\eta'$'ye gönderir. Demek ki $u$, $u_R$'nin görüntüsüdür. $u_R = \det^{-1}$ olduğunu göstermek yeter.

*$R$'nin tersinir elemanları.* $\det$ polinomu $\mathbb{Z}[a_{ij}]$'de indirgenemezdir. Bunu görmek için $\det = FG$ olsun. $\det$'in her tek terimlisinde her satırdan tam olarak bir değişken vardır, dolayısıyla $\det$, her satırın değişkenlerine göre, derecesi $1$ olan bir homojen polinomdur. O zaman $F$ ve $G$ de her satırın değişkenlerine göre homojendir ve bunların birinin derecesi $1$, ötekinin derecesi $0$'dır. Aynısı sütunlar için de geçerlidir. $I$, $F$'de geçen satırların, $J$ de geçen sütunların kümesi olsun. $i \in I$ ve $j \notin J$ ise $a_{ij}$ ne $F$'de ne $G$'de geçer. Ama $\det$'te geçer. Demek ki böyle bir çift yoktur ve aynı yolla $i \notin I$ ve $j \in J$ olan bir çift de yoktur. Bu yüzden $I$ ve $J$'nin ya ikisi de boştur ya da ikisi de kümenin tamamıdır ve bir çarpan sabittir. Bu sabit $\det$'in katsayılarını böler ve bu katsayılar $\pm 1$'dir. Demek ki $\pm 1$'dir.

$\mathbb{Z}[a_{ij}]$ halkasında çarpanlama tek türlüdür (@cor:pring-z-ufd). $R$'nin bir tersinir elemanı, $f$, $\det$'in bir kuvvetini bölecek biçimde $f/\det^r$'dir. Demek ki $f = \pm\det^{r'}$'dür ve $\varepsilon = \pm 1$ ve $s \in \mathbb{Z}$ ile $u_R = \varepsilon\det^s$'dir.

*İki özel matris.* $\mathbb{Z}$ üzerindeki birim matris için $\eta' = \eta$'dır. Demek ki $\varepsilon = 1$'dir. $\mathbb{Z}[\lambda, \lambda^{-1}]$ üzerindeki $\lambda \cdot 1$ matrisi için iki örtü eşittir ve $\eta' = \lambda^{-n-1}\eta$'dır. Burada $\det = \lambda^{n+1}$'dir, dolayısıyla $s = -1$'dir.
:::

İspat, $\frac{1}{x_0' \cdots x_n'}$'nün eski örtüdeki sınıfını hiç hesaplamaz.

::: corollary cor:cpsp-duality (Burgu demetleri için dualite) {lean="none: the statement uses the canonical sheaf of projective space, which this library has not stated yet"}
Bütün $m \in \mathbb{Z}$ için $H^0(P, \mathcal{O}(m)) \times H^n(P, \omega(-m)) \to A$, $(F, \alpha) \mapsto t(F\alpha)$ çift doğrusal dönüşümü mükemmeldir. Koordinatlara bağlı değildir.
:::

::: proof
@lem:cpsp-sigma gereğince $\omega(-m) \cong \mathcal{O}(-m - n - 1)$'dir. Eşleme, @eq:cpsp-pairing ile onun ardından gelen $\eta \mapsto 1$ izomorfizması olur. $F$'nin etkisi ve iz, koordinat kullanmaz.
:::

Bölüm 5 bu sonucu $\mathbb{P}^n_k$ üzerindeki bütün koherent demetlere, sonra da başka projektif şemalara genişletir.

::: check chk:cpsp-pairing

1. $\mathbb{P}^2$ üzerinde $F = x_0^2 - 3x_1x_2$ ve $\frac{1}{x_0^3x_1x_2} + \frac{1}{x_0x_1^2x_2^2}$'nin $\alpha$ sınıfı için $F\alpha$'yı hesaplayın.
2. $n = 2$ için $\sigma$'yı yazın ve $dt_1 \wedge dt_2 = x_0^{-3}\sigma$ eşitliğini kontrol edin.
3. $A = \mathbb{Z}[\frac{1}{5}]$, $n = 1$, $x_0' = 5x_0$ ve $x_1' = x_1$ olsun. $\eta'$, $\sigma'$ ve $\tau'$'yü $\eta$, $\sigma$ ve $\tau$ cinsinden yazın.
4. $\mathbb{P}^1$ üzerinde $\frac{(1 + t_1)^3}{t_1^2}\,dt_1$'in sınıfının $t$ altındaki değeri nedir?
:::

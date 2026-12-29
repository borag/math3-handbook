---
title: "Vahşi dallanmayla Hurwitz formülü"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/06-rrcv-hurwitz.md
source_hash: "f7a58160"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $k$ mükemmel bir cisimdir ve bütün eğriler $k$ üzerinde pürüzsüz ve geometrik olarak bağlantılıdır. $p$, $k$'nin karakteristiği olsun; $0$ olabilir.

## Formül

$f : C \to D$, derecesi $n$ olan sonlu bir morfizma olsun. $K(C)/K(D)$ genişlemesi ayrılabilir ise $f$'ye *ayrılabilir* denir. G7, $C$ ve $D$'nin cinslerini karakteristik $0$ iken karşılaştırır (@thm:cdiv-hurwitz).

::: theorem thm:rrcv-hurwitz (Hurwitz formülü) {lean="none: Mathlib has no genus of a curve"}
$k$ mükemmel bir cisim, $C$ ve $D$, $k$ üzerinde, cinsleri $g_C$ ve $g_D$ olan pürüzsüz ve geometrik olarak bağlantılı eğriler ve $f : C \to D$, derecesi $n$ olan sonlu ve ayrılabilir bir morfizma olsun.

1. Şu
$$ 0 \to f^\ast\Omega_D \to \Omega_C \to \Omega_{C/D} \to 0 $$ {#eq:rrcv-hurwitz-sequence}
   dizisi tamdır ve $\Omega_{C/D}$'nin desteği sonludur.
2. $d_P$, $(\Omega_{C/D})_P$'nin $\mathcal{O}_{C, P}$ üzerindeki uzunluğu ve $R = \sum_P d_PP$ olsun. O zaman $\Omega_C \cong f^\ast\Omega_D \otimes \mathcal{O}_C(R)$'dir ve
$$ 2g_C - 2 = n(2g_D - 2) + \sum_{P \in C} d_P\deg P . $$ {#eq:rrcv-hurwitz}
:::

::: proof

1. Dizi her morfizma için sağda tamdır (@thm:smo-sequences). $C$'nin jenerik noktasında birinci dönüşüm $K(C) \otimes_{K(D)} \Omega_{K(D)/k} \to \Omega_{K(C)/k}$'dir. $K(C)/K(D)$ sonlu ve ayrılabilir olduğundan bu bir izomorfizmadır (@prop:smo-fields). Demek ki çekirdek jenerik noktada $0$'dır. Bir tamlık şeması üzerindeki tersinir bir demetin alt demetidir, dolayısıyla $0$'dır. Koçekirdek jenerik noktada $0$'dır, dolayısıyla desteği sonludur.
2. Birinci dönüşüm, $\Omega_C \otimes (f^\ast\Omega_D)^\vee$ tersinir demetinin düzenli bir kesitidir. Sıfırlarının böleni $R$'dir. Şimdi @eq:rrcv-divisor-form, @thm:rrcv-degree ve @prop:rrcv-pullback ile dereceleri alın.
:::

$R$ böleni, **ayrılabilir dönüşümün dallanma böleni**dir (ramification divisor of a separable map). $d_P$ sayısı $P$'deki *diferentin üssüdür*. T2, noktaların yerini asalların aldığı sayı cisimlerindeki dallanmayı ele alır. @eq:rrcv-hurwitz formülünden $g_C \geq g_D$ çıkar.

*Ayrılabilirlik gereklidir.* $p > 0$ olsun. $t \mapsto t^p$ olan $\mathbb{P}^1 \to \mathbb{P}^1$ Frobenius dönüşümünün derecesi $p$'dir. Burada $d(t^p) = 0$'dır, dolayısıyla @eq:rrcv-hurwitz-sequence dizisindeki birinci dönüşüm $0$'dır ve $\Omega_{C/D} = \Omega_C$'nin uzunluğu sonlu değildir (@exr:rrcv-frobenius).

## Üs

::: proposition prop:rrcv-different (Diferentin üssü) {lean="none: left to a later pass"}
@thm:rrcv-hurwitz teoreminin durumunda $P$, $C$'nin, $Q = f(P)$ üstünde dallanma indeksi $e$ olan bir noktası olsun. $\pi$ ve $t$, $\mathcal{O}_{C, P}$ ve $\mathcal{O}_{D, Q}$'nun maksimal ideallerinin üreteçleri olsun. O zaman $\Omega_{C, P}$'de $dt = h\,d\pi$'dir ve $d_P$, $h$'nin $P$'deki mertebesidir. Üstelik

- $k$'de $e \neq 0$ ise $d_P = e - 1$'dir;
- $p$, $e$'yi bölüyorsa $d_P \geq e$'dir.

Demek ki $d_P = 0$ olması ancak ve ancak $e = 1$ ise geçerlidir.
:::

::: proof
$\kappa(P)$ kalan sınıfı cismi $k$ mükemmel cismi üzerinde ayrılabilirdir, dolayısıyla $\Omega_{\kappa(P)/k} = 0$'dır. @thm:smo-sequences teoremindeki ikinci dizi gereğince $d\pi$'nin sınıfı $\Omega_{C} \otimes \kappa(P)$'yi üretir. @thm:jrad-nakayama gereğince $d\pi$, $\Omega_{C, P}$'nin bir tabanıdır. Aynı biçimde $dt$, $\Omega_{D, Q}$'nun bir tabanıdır. Demek ki $(\Omega_{C/D})_P \cong \mathcal{O}_{C, P}/(h)$'dir. Bir $u$ tersinir elemanıyla $t = u\pi^e$ ve $du = u'd\pi$ yazın. O zaman
$$ dt = (eu\pi^{e-1} + u'\pi^e)\,d\pi . $$ {#eq:rrcv-dt}
$k$'de $e \neq 0$ ise birinci terimin mertebesi $e - 1$'dir ve ikincisininki daha büyüktür. $p$, $e$'yi bölüyorsa birinci terim $0$'dır.
:::

$p > 0$ ise ve $p$, $e_P$'yi bölüyorsa $f$'nin $P$'de **vahşi dallanma**sı (wild ramification) olduğunu söyleriz. $e_P > 1$ ve $p$ ile aralarında asal ise dallanma *uysaldır*. Vahşi durumda dallanma indeksi $d_P$'yi belirlemez (@fig:rrcv-wild).

::: figure fig:rrcv-wild {fig=g14-rrcv-wild width=0.95}
Derecesi $3$ olan iki dönüşüm, $e = 3$ olan bir noktanın yakınında. Solda $k$'de $3 \neq 0$'dır ve $\Omega_{C/D}$'nin uzunluğu $2$'dir. Sağda $p = 3$'tür ve uzunluk $2(m + 1)$'dir; burada $m$, $3$ ile aralarında asaldır. Resimde $m = 1$'dir.
:::

::: example ex:rrcv-artin-schreier (Artin-Schreier eğrileri)
$p > 0$ ve $m \geq 1$, $p$ ile aralarında asal olsun. $X$ şu afin eğri olsun:
$$ y^p - y = x^m . $$ {#eq:rrcv-artin-schreier}
$y^p - y - x^m$'nin $y$'ye göre türevi $-1$'dir. Demek ki $x : X \to \mathbb{A}^1$ sonlu bir étale morfizmadır, derecesi $p$'dir ve $X$ pürüzsüzdür.

*Sonsuzda bir nokta.* $X'$, $X$'in bir bileşeni ve $C$, $\mathbb{P}^1$'in $K(X')$'ndeki normalleştirmesi olsun. Bu, $X'$'nü içeren düzenli bir eğridir. $P$, $C$'nin $\infty$'un üstünde, dallanma indeksi $e$ olan bir noktası olsun. O zaman $\operatorname{ord}_P(x) = -e$'dir. Demek ki $y$'nin $P$'de bir kutbu vardır ve
$$ p\operatorname{ord}_P(y) = \operatorname{ord}_P(y^p - y) = m\operatorname{ord}_P(x) = -me . $$
$m$, $p$ ile aralarında asal olduğundan $p$ sayısı $e$'yi böler. Ama @eq:rrcv-fibre gereğince $e\deg P \leq [K(X') : k(x)] \leq p$'dir. Demek ki $e = p$ ve $\deg P = 1$'dir, $\infty$'un üstünde başka nokta yoktur ve $X' = X$'tir. Aynısı $k$'nin cebirsel kapanışı üzerinde de doğrudur. Demek ki $X$ geometrik olarak bağlantılıdır. $C = X \cup \{P\}$ eğrisi bir **Artin-Schreier eğrisi**dir (Artin-Schreier curve) ve
$$ \operatorname{ord}_P(x) = -p , \qquad \operatorname{ord}_P(y) = -m . $$ {#eq:rrcv-as-orders}

*Cins.* $x$, $X$ üzerinde étale olduğundan $dx$ formunun $X$ üzerinde sıfırı ve kutbu yoktur. Demek ki $\operatorname{ord}_P(dx) = 2g - 2$'dir. Denklem $-dy = mx^{m-1}dx$'i verir. $k$'de $m \neq 0$ olduğundan, @eq:rrcv-dt eşitliğindeki gibi, $dy$ formunun $P$'deki mertebesi $-m - 1$'dir. Dolayısıyla $-m - 1 = -p(m - 1) + 2g - 2$ ve
$$ g = \frac{(p - 1)(m - 1)}{2} . $$ {#eq:rrcv-as-genus}

*Diferent.* $\infty$'da $1/x$ fonksiyonu $\mathbb{P}^1$'in bir koordinatıdır ve $d(1/x) = -x^{-2}dx$'in $P$'deki mertebesi $2p + 2g - 2$'dir. Demek ki
$$ d_P = (p - 1)(m + 1) . $$ {#eq:rrcv-as-different}
Hurwitz formülü bununla uyuşur: $2g - 2 = -2p + (p - 1)(m + 1)$.

| $(p, m)$ | $(2, 3)$ | $(2, 5)$ | $(3, 2)$ | $(3, 4)$ | $(5, 2)$ |
| --- | --- | --- | --- | --- | --- |
| cins $g$ | 1 | 2 | 1 | 3 | 2 |
| $e_P - 1$ | 1 | 1 | 2 | 2 | 4 |
| $d_P = \deg R$ | 4 | 6 | 6 | 10 | 12 |
:::

*Noktaları saymak.* $\mathbb{F}_9$ üzerinde $y^3 + y = x^4$'ü ele alın. Daha büyük bir cisimde, $c^2 = -1$ ile $y = cz$ ve $b^4 = -c$ ile $x = bw$ koyun. Denklem $z^3 - z = w^4$ olur. Demek ki cebirsel kapanış üzerinde eğri, $(p, m) = (3, 4)$ olan eğridir ve cinsi $3$'tür. $x, y \in \mathbb{F}_9$ için $x^4$ değeri $x$'in $\mathbb{F}_3$'e normu, $y^3 + y$ ise $y$'nin her değeri $3$ kez alan izidir. Demek ki $9 \cdot 3$ nokta vardır ve $P$ ile birlikte bu $28$ eder. Projektif doğrunun $10$ noktası vardır. Program bunları sayar.

```go file=examples/G14/curves/curves.go region=artinschreier
// ArtinSchreier returns the genus of the curve y^p - y = x^m and the exponent d of the different of x at the point P
// over infinity. At P the functions x and y have poles of the orders p and m. The genus is the number of gaps, and d
// is the order of d(1/x) at P.
func ArtinSchreier(p, m int) (genus, d int) {
    genus = len(gaps(p, m, p*m))
    return genus, (2*genus - 2) + 2*p
}

// Points counts the points of the curve y^p + cy = x^m over the field f, with the one point at infinity.
func (f *Field) Points(c, m int) int {
    count := 1
    for x := range f.Order {
        for y := range f.Order {
            if f.Add(f.Power(y, f.P), f.Mul(c, y)) == f.Power(x, m) {
                count++
            }
        }
    }
    return count
}
```

## Doğru

::: corollary cor:rrcv-line (Doğrunun örtüsü yoktur) {lean="none: left to a later pass"}
$k$ cebirsel kapalı, $C$ bağlantılı bir şema ve $f : C \to \mathbb{P}^1_k$ sonlu ve étale olsun. O zaman $f$ bir izomorfizmadır.
:::

::: proof
$C$ şeması pürüzsüz ve bağlantılıdır, dolayısıyla tamlık şeması olan pürüzsüz bir eğridir. Bir étale dönüşüm ayrılabilirdir ve $\Omega_{C/\mathbb{P}^1} = 0$'dır. Demek ki $2g_C - 2 = -2n$'dir. $g_C \geq 0$ olduğundan bu, $n = 1$'i verir.
:::

Karakteristiği $0$ olan cebirsel kapalı bir cisim üzerinde, afin doğrunun da derecesi $n > 1$ olan bağlantılı sonlu étale örtüsü yoktur. Çünkü böyle bir örtü, $\mathbb{P}^1$ üzerinde bir $C$ eğrisine genişler ve $\infty$'un üstündeki bütün $d_P$'ler $e_P - 1$'dir. Toplamları en çok $n - 1$'dir ve $-2 \leq -2n + n - 1$, $n \leq 1$'i verir. Karakteristik $p$ iken bu geçerli değildir. @ex:rrcv-artin-schreier örneğindeki $X$ eğrileri, $\mathbb{A}^1$'in, derecesi $p$ olan bağlantılı étale örtüleridir ve cinsleri sınırsızdır.

::: corollary cor:rrcv-luroth (Doğrunun görüntüleri) {lean="none: left to a later pass"}
$k$ mükemmel bir cisim, $D$, $k$ üzerinde pürüzsüz ve geometrik olarak bağlantılı bir eğri ve $f : \mathbb{P}^1_k \to D$ sabit olmayan bir morfizma olsun. O zaman $D \cong \mathbb{P}^1_k$'dir.
:::

::: proof
@lem:rrcv-finite gereğince $f$ sonludur, dolayısıyla $K(D) \subseteq k(t)$ sonlu bir genişlemedir. $M$, $K(D)$ üzerinde ayrılabilir olan bütün elemanların alt cismi olsun. O zaman $k(t)/M$ saf ayrılamaz bir genişlemedir ve $q$ derecesi $p$'nin bir kuvvetidir (ya da $q = 1$'dir). $k(t)$'nin her elemanının $q$. kuvveti $M$'dedir. Demek ki $k(t^q) \subseteq M$'dir. Hem $M$'nin hem $k(t^q)$'nun $k(t)$'deki indeksi $q$'dur, dolayısıyla $M = k(t^q)$'dur.

Demek ki $f$, $t \mapsto t^q$ dönüşümü ile, derecesi bir $n$ olan sonlu ayrılabilir bir $\mathbb{P}^1_k \to D$ morfizmasının bileşkesidir. @eq:rrcv-hurwitz gereğince $-2 \geq n(2g_D - 2)$'dir, dolayısıyla $g_D = 0$'dır. Bir rasyonel noktanın görüntüsü $D$'nin bir rasyonel noktasıdır. Şimdi @prop:rrcv-genus-zero önermesini kullanın.
:::

::: check chk:rrcv-hurwitz

1. $k$'nin karakteristiği $2$'den farklı ve $k$ cebirsel kapalı olsun; $f : C \to \mathbb{P}^1$, derecesi $2$ olan ayrılabilir bir morfizma ve $C$'nin cinsi $g$ olsun. $f$'nin kaç dal noktası vardır?
2. Aynı soruyu karakteristik $2$ iken $y^2 - y = x^5$ eğrisi ve $x$ dönüşümü için cevaplayın.
3. $f : C \to D$, $g_C = g_D = 2$ olan ayrılabilir bir morfizma olsun. $\deg f$'yi bulun.
:::

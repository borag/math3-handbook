---
title: En iyi yaklaşımlar
source: content/T1-elementary-number-theory/07-continued-fractions/04-cfr-best.md
source_hash: "7ab740fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Paydası küçük kesirler bir $x$ irrasyonel sayısına ne kadar iyi yaklaşabilir? Her $q$ için, $x$'e uzaklığı en çok $1/(2q)$ olan bir $p/q$ kesri vardır. Yakınsayanlar çok daha iyisini yapar, çünkü $|x - p_n/q_n| < 1/q_n^2$ olur. Bu kısım, onların bütün kesirler arasında en iyiler olduğunu gösterir.

## Yakınsayanlar en iyidir

Kalitenin ölçüsü $|qx - p|$ sayısıdır, yani hata ile paydanın çarpımıdır.

::: definition def:cfr-best-approximation (En iyi yaklaşım)
$x$ bir gerçek sayı ve $p/q$, $q \geq 1$ olan bir kesir olsun. $p'/q' \neq p/q$ ve $1 \leq q' \leq q$ olan her $p'/q'$ kesri için $|q' x - p'| > |qx - p|$ ise $p/q$ kesrine $x$'in bir **en iyi yaklaşım**ı (best approximation) denir.
:::

::: lean def:cfr-best-approximation
:::

::: theorem thm:cfr-best-approximation (Yakınsayanlar en iyi yaklaşımlardır)
$x$ irrasyonel olsun, yakınsayanları $p_n/q_n$ ve $n \geq 0$ olsun. $1 \leq q < q_{n+1}$ ve $p/q \neq p_n/q_n$ ise $|qx - p| > |q_n x - p_n|$ olur. Böylece $n \geq 1$ için her $p_n/q_n$ yakınsayanı $x$'in bir en iyi yaklaşımıdır; ayrıca $q \leq q_n$ olan her başka $p/q$ kesri için $|x - p/q| > |x - p_n/q_n|$ olur.
:::

::: proof
Sütunları $(p_n, q_n)$ ve $(p_{n+1}, q_{n+1})$ olan matrisin determinantı $\pm 1$'dir. Bu yüzden $p = u p_n + v p_{n+1}$ ve $q = u q_n + v q_{n+1}$ olacak şekilde $u$ ve $v$ tam sayıları vardır. $v = 0$ ise $p/q = p_n/q_n$ olur ve bu dışarıda bırakılmıştır. $u = 0$ ise $q = v q_{n+1} \geq q_{n+1}$ olur ve bu da dışarıda bırakılmıştır. Aksi hâlde $0 < q < q_{n+1}$ olduğundan $u$ ve $v$ ters işaretlidir. @thm:cfr-error gereğince $q_n x - p_n$ ile $q_{n+1} x - p_{n+1}$ de ters işaretlidir. Bu yüzden
$$
qx - p = u (q_n x - p_n) + v (q_{n+1} x - p_{n+1})
$$
ifadesinin iki terimi aynı işaretlidir ve $|qx - p| \geq |q_n x - p_n| + |q_{n+1} x - p_{n+1}| > |q_n x - p_n|$ olur. Son iddialar için $n \geq 1$ olsun; o zaman $q_n < q_{n+1}$ olur. Eşitsizliği $q \leq q_n$ olan $q$ sayısına bölün.
:::

Karşıtı da doğrudur: $x$'in her en iyi yaklaşımı bir yakınsayandır (@exr:cfr-best-converse). @fig:cfr-lattice-sail geometrik anlamı verir. $|qx - p|/\sqrt{1 + x^2}$ sayısı, $(q, p)$ kafes noktasının $p = xq$ doğrusuna uzaklığıdır. Yani en iyi yaklaşımlar, doğruya kendilerinden önceki bütün noktalardan daha çok yaklaşan kafes noktalarıdır.

::: figure fig:cfr-lattice-sail {fig=t1-cfr-lattice-sail width=0.6}
$(q, p)$ kafes noktaları ve $p = \sqrt 2\, q$ doğrusu. Doğrunun altındaki noktaların dışbükey örtüsünün (mavi) köşeleri $(1, 1)$, $(5, 7)$, $(29, 41), \dots$ noktalarıdır, yani çift sıralı yakınsayanlardır. Üstteki noktaların örtüsünün (turkuaz) köşeleri $(2, 3)$, $(12, 17), \dots$ noktalarıdır, yani sıra numarası tek sayı olan yakınsayanlardır.
:::

## Dirichlet ve Legendre

Güvercin yuvası ilkesi, sürekli kesirler olmadan her irrasyonel sayı için iyi kesirler verir.

::: proposition prop:cfr-dirichlet (Dirichlet yaklaşım teoremi)
$x$ irrasyonel ve $N \geq 1$ olsun. $1 \leq q \leq N$ ve $|qx - p| < 1/N$ olacak şekilde $p$ ve $q$ tam sayıları vardır. Böylece $|x - p/q| < 1/q^2$ olan sonsuz çoklukta $p/q$ kesri vardır.
:::

::: proof
$k = 0, \dots, N$ için $kx - \lfloor kx \rfloor$ biçimindeki $N + 1$ sayı $[0, 1)$ aralığındadır. $[0, 1)$ aralığını $[j/N, (j + 1)/N)$ biçimindeki $N$ aralığa bölün. Güvercin yuvası ilkesi (@cor:card-pigeonhole) gereğince, $k < l$ olmak üzere $k$ ve $l$ indisli iki sayı aynı aralıktadır. O zaman $q = l - k$ ve $p = \lfloor lx \rfloor - \lfloor kx \rfloor$ için $|qx - p| < 1/N$ ve $|x - p/q| < 1/(qN) \leq 1/q^2$ olur. $x$ irrasyonel olduğundan $|qx - p| > 0$ olur. $N > 1/|qx - p|$ almak yeni bir kesir verir ve bu böyle sürer.
:::

::: lean prop:cfr-dirichlet
:::

Yakınsayanlar aynı sınırı @thm:cfr-error ile verir. Bunun kısmi bir karşıtı, verilen bir kesrin yakınsayan olup olmadığına karar verir.

::: theorem thm:cfr-legendre-criterion (Legendre ölçütü)
$x$ irrasyonel olsun. $q \geq 1$ ve $|x - p/q| < 1/(2q^2)$ ise $p/q$, $x$'in bir yakınsayanıdır.
:::

::: proof
$p/q$'yu en sade biçimde alabiliriz, çünkü daha küçük bir $q$ eşitsizliği korur. $p/q$'nun yakınsayan olmadığını varsayalım. $q_0 = 1 \leq q$ ve $q_n \to \infty$ olduğundan $q_n \leq q < q_{n+1}$ olacak şekilde bir $n \geq 0$ vardır. @thm:cfr-best-approximation gereğince $|q_n x - p_n| < |qx - p| < 1/(2q)$ olur, dolayısıyla $|x - p_n/q_n| < 1/(2 q q_n)$ olur. $p/q \neq p_n/q_n$ olduğundan $p q_n - p_n q$ tam sayısı 0 değildir, bu yüzden
$$
\frac{1}{q q_n} \leq \left| \frac{p}{q} - \frac{p_n}{q_n} \right| \leq \left| x - \frac{p}{q} \right| + \left| x - \frac{p_n}{q_n} \right| < \frac{1}{2q^2} + \frac{1}{2 q q_n} .
$$
Bu, $1/(2 q q_n) < 1/(2q^2)$ verir, yani $q < q_n$ olur. Bu bir çelişkidir.
:::

::: lean thm:cfr-legendre-criterion
:::

Ardışık iki yakınsayandan en az biri $|x - p/q| < 1/(2q^2)$ eşitsizliğini sağlar (@exr:cfr-two-consecutive). Yani ölçüt sonsuz çoklukta yakınsayanı yakalar. Hurwitz en iyi sabiti buldu.

::: proposition prop:cfr-hurwitz (Hurwitz teoremi)
Her irrasyonel $x$ için $|x - p/q| < 1/(\sqrt 5\, q^2)$ olan sonsuz çoklukta $p/q$ kesri vardır. $x = \varphi$ için $\sqrt 5$ sabiti daha büyük bir sabitle değiştirilemez.
:::

::: lean prop:cfr-hurwitz
:::

Bu, Hurwitz'in 1891'de Farey kesirleriyle ispatladığı **Hurwitz teoremi**dir (Hurwitz's theorem) [@hurwitz1891]. Bir ispat, ardışık her üç yakınsayandan en az birinin sınırı sağladığını gösterir (@exr:cfr-hurwitz-proof). $\varphi$ için yakınsayanlar $F_{n+2}/F_{n+1}$'dir ve $F_{n+1}^2 |\varphi - F_{n+2}/F_{n+1}| \to 1/\sqrt 5$ olur, bu yüzden daha büyük hiçbir sabit işe yaramaz.

## $\pi$ sayısı ve takvim

$\pi = [3; 7, 15, 1, 292, 1, 1, 1, 2, \dots]$ açılımının yakınsayanları $3$, $\frac{22}{7}$, $\frac{333}{106}$, $\frac{355}{113}$, $\frac{103\,993}{33\,102}$, $\dots$ değerleridir. Büyük kısmi bölüm 292, $355/113$ kesrini son derece iyi yapar: $|\pi - 355/113| < 2.7 \cdot 10^{-7}$ iken $1/113^2 \approx 7.8 \cdot 10^{-5}$'tir. Beşinci yüzyıl Çin'inde Zu Chongzhi, $\pi$ için yaklaşık değer olarak $22/7$ kesrini, hassas değer olarak $355/113$ kesrini verdi ve $3.1415926 < \pi < 3.1415927$ olduğunu gösterdi [@oconnor2003zc]. @fig:cfr-best-pi, $\pi$ yakınındaki kesirleri karşılaştırır.

::: figure fig:cfr-best-pi {fig=t1-cfr-best-pi width=0.95}
Her $q \leq 120$ için $\pi$'nin en yakın $p/q$ kesrine uzaklığı, logaritmik ölçekte. Turkuaz noktalar rekorlardır: paydası daha küçük bütün kesirlerden daha yakındırlar. Dört turuncu nokta, $3$, $\frac{22}{7}$, $\frac{333}{106}$ ve $\frac{355}{113}$ yakınsayanlarıdır.
:::

@fig:cfr-best-pi içindeki rekorlar $|qx - p|$ değerini değil $|x - p/q|$ değerini ölçer ve bazıları yakınsayan değildir. Bunlar, $1 \leq t < a_{n+1}$ için $(p_{n-1} + t p_n)/(q_{n-1} + t q_n)$ biçimindeki ara kesirlerdir, örneğin $311/99$. $q \leq N$ olan en yakın kesir her zaman $q_n \leq N$ olan son yakınsayandır ya da böyle bir ara kesirdir ve algoritma ikisini de dener.

::: algorithm alg:cfr-best (Paydası sınırlı en yakın kesir)
1. girdi: $x$ ve bir $N \geq 1$ sınırı
2. $q_{n+1} > N$ olana kadar $x$'in $p_n/q_n$ yakınsayanlarını hesaplayın
3. $t = \lfloor (N - q_{n-1})/q_n \rfloor$ olsun
4. $p_n/q_n$ ile $(p_{n-1} + t p_n)/(q_{n-1} + t q_n)$ kesirlerinden $x$'e daha yakın olanı döndürün
:::

```go file=examples/T1/contfrac/contfrac.go region=best
// Best returns the fraction p/q nearest to x among those with 1 <= q <= n.
// It walks the convergents until the next denominator exceeds n, then
// compares the last convergent with the best intermediate fraction
// (p_{k-1} + t p_k)/(q_{k-1} + t q_k).
func Best(x *big.Rat, n int64) *big.Rat {
    a := ExpandRat(x)
    N := big.NewInt(n)
    p0, q0 := big.NewInt(1), big.NewInt(0)
    p1, q1 := new(big.Int).Set(a[0]), big.NewInt(1)
    for _, an := range a[1:] {
        q2 := new(big.Int).Add(new(big.Int).Mul(an, q1), q0)
        if q2.Cmp(N) > 0 {
            break
        }
        p2 := new(big.Int).Add(new(big.Int).Mul(an, p1), p0)
        p0, q0, p1, q1 = p1, q1, p2, q2
    }
    best := new(big.Rat).SetFrac(p1, q1)
    t := new(big.Int).Quo(new(big.Int).Sub(N, q0), q1)
    if t.Sign() > 0 {
        pt := new(big.Int).Add(p0, new(big.Int).Mul(t, p1))
        qt := new(big.Int).Add(q0, new(big.Int).Mul(t, q1))
        cand := new(big.Rat).SetFrac(pt, qt)
        if dist(x, cand).Cmp(dist(x, best)) < 0 {
            best = cand
        }
    }
    return best
}
```

Testler `Best` fonksiyonunu, $\pi$, $\sqrt 2$, $e$ ve iki rasyonel sayı için 300'e kadar bütün paydalar üzerinde yapılan bir aramayla karşılaştırır. $\pi$ için cevap $N = 100$ iken $311/99$, $113 \leq N \leq 16\,603$ iken $355/113$ olur. Daha iyi olan ilk kesir $52\,163/16\,604$ kesridir.

Bir takvim de aynı problemle karşılaşır. Bir yıl yaklaşık $365.2422$ gündür, bu yüzden yılda yaklaşık $0.2422$ artık gün gerekir. $0.2422 = [0; 4, 7, 1, 3, 4, 1, 1, 1, 2]$ açılımının yakınsayanları $\frac14, \frac{7}{29}, \frac{8}{33}, \frac{31}{128}, \dots$ değerleridir. Jülyen takvimi her 4 yılda bir artık gün ekler. Gregoryen takvimi 400 yılda bunlardan 3'ünü atar ve $97/400$ oranını elde eder; bu bir yakınsayan değildir. @fig:cfr-calendar kuralları karşılaştırır.

::: figure fig:cfr-calendar {fig=t1-cfr-calendar width=0.95}
$q$ yılda $p$ artık yıl içeren beş artık yıl kuralı ve her birinin bir gün şaşması için geçen yıl sayısı $1/|p/q - 0.2422|$. $\frac14$, $\frac{7}{29}$, $\frac{8}{33}$ ve $\frac{31}{128}$ yakınsayanları mavidir; Gregoryen kuralı $\frac{97}{400}$ turuncudur.
:::

::: check chk:cfr-best
1. $\frac{7}{5}$, $\sqrt 2$'nin bir en iyi yaklaşımı mıdır? $\frac{4}{3}$ öyle midir?
2. $p/q = 22/7$ ve $x = \pi$ için Legendre ölçütünü kontrol edin.
3. @alg:cfr-best algoritmasını $x = \sqrt 2$ ve $N = 10$ için çalıştırın.
:::

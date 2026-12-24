---
title: "Burnside'ın sınıf lemması"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/04-bpq-class-lemma.md
source_hash: "89acba75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\chi(g)$ değeri $\chi(1)$ tane birim kökünün bir toplamıdır, dolayısıyla $|\chi(g)| \le \chi(1)$ olur. Bu kısım, sınıf büyüklüğü derece ile aralarında asal olduğunda değerin iki uçtan birine itildiğini gösterir: $\chi(g) = 0$ ya da $|\chi(g)| = \chi(1)$. İspat, birim köklerinin ortalamaları hakkında bir olgu kullanır. Bu olguyu ilkel kökler üzerinden toplamlarla ispatlayacağız, böylece Galois teorisine gerek kalmaz.

## İlkel kökler üzerinden toplamlar

$n \ge 1$'i sabitleyin ve $\zeta = e^{2\pi i/n}$ olsun. $n$. birim kökleri, $1 \le j \le n$ için $\zeta^j$'lerdir. $j$, $n$ ile aralarında asal olduğunda $\zeta^j$ kökü [[primitive-root-of-unity|ilkeldir]]. O zaman kuvvetleri bütün $n$. birim köklerini verir. $s$ bu $j$'lerin sayısı olsun; yani $s$, [[euler-phi|Euler fonksiyonunun]] $n$'deki değeridir.

::: proposition prop:bpq-primitive-sums (İlkel kökler üzerinden toplamlar) {lean="none: the proof needs that a sum of roots of unity fixed by the Galois group of Q(zeta) is rational, which is long and left to a later pass"}
Her $k$ tam sayısı için, $1 \le j \le n$ olan ve $n$ ile aralarında asal olan $j$'ler üzerinden alınan $r_n(k) = \sum_j \zeta^{jk}$ toplamı bir tam sayıdır.
:::

::: proof
$n$ üzerinde tümevarım kullanıyoruz. Her $k$ için, $1$'den $n$'ye kadar bütün $j$'ler üzerinden $\zeta^{jk}$'lerin toplamı $n \mid k$ ise $n$, değilse $0$'dır, çünkü bu, oranı $\zeta^k$ olan bir geometrik toplamdır. $e = \gcd(j, n)$ ve $d = n/e$ olsun. O zaman $j/e$, $d$ ile aralarında asal olmak üzere $\zeta^j = \exp(2\pi i(j/e)/d)$'dir, dolayısıyla $\zeta^j$ bir ilkel $d$. birim köküdür. Bu $d$, $\zeta^j$'nin mertebesidir, dolayısıyla tektir. Demek ki $n$. birim kökleri, $n$'nin $d$ bölenleri için ilkel $d$. birim köklerine ayrılır ve
$$ \sum_{d \mid n} r_d(k) = \sum_{j=1}^n \zeta^{jk} \in \{0, n\} . $$
$d < n$ olan her $r_d(k)$ tümevarımla bir tam sayıdır. Demek ki $r_n(k)$ bir tam sayıdır.
:::

$n = 4$ için ilkel kökler $\pm i$'dir ve $r_4(k) = i^k + (-i)^k$, $2, 0, -2, 0$ değerlerini alır. Bir $n = p$ asalı için toplam, $p \nmid k$ ise $r_p(k) = -1$, değilse $r_p(k) = p - 1$'dir.

::: lemma lem:bpq-galois-average (Değişmez değerler rasyoneldir) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
$c(x)$ rasyonel katsayılı bir polinom olsun. $n$ ile aralarında asal olan her $j$ için $c(\zeta^j) = c(\zeta)$ ise $c(\zeta)$ rasyoneldir.
:::

::: proof
$c(x) = \sum_k c_kx^k$ yazın. Birbirine eşit $s$ tane $c(\zeta^j)$ sayısını toplayın:
$$ s\,c(\zeta) = \sum_j \sum_k c_k\zeta^{jk} = \sum_k c_k\,r_n(k) . $$
@prop:bpq-primitive-sums gereğince sağ taraf rasyoneldir. $s$'ye bölün.
:::

## Birim köklerinin ortalamaları

$\varepsilon_1, \dots, \varepsilon_d$, $n$. birim kökleri olsun ve $\alpha = (\varepsilon_1 + \dots + \varepsilon_d)/d$ bunların ortalaması olsun. Üçgen eşitsizliği $|\alpha| \le 1$ verir. $n$ ile aralarında asal olan $j$ için
$$ \alpha_j = \frac{\varepsilon_1^j + \dots + \varepsilon_d^j}{d} $$
sayısına $\alpha$'nın bir yoldaşı diyeceğiz. Demek ki $\alpha_1 = \alpha$'dır ve her yoldaş yine $d$ birim kökünün bir ortalamasıdır.

::: lemma lem:bpq-average (Birim köklerinin ortalamaları) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
$\alpha$, $d$ tane $n$. birim kökünün ortalaması olsun. $\alpha$'nın bütün $\alpha_j$ yoldaşları cebirsel tam sayı ise $\alpha = 0$ ya da $|\alpha| = 1$ olur.
:::

::: proof
$\varepsilon_i = \zeta^{k_i}$ ve $a(x) = (x^{k_1} + \dots + x^{k_d})/d$ yazın; o zaman $\alpha_j = a(\zeta^j)$ olur. $j_1, \dots, j_s$, $1$'den $n$'ye kadar olan ve $n$ ile aralarında asal olan $j$'ler olsun ve şunu alın:
$$ P(x) = \prod_{t=1}^s (x - \alpha_{j_t}) . $$
$x^{s-m}$'nin katsayısı, işaret farkıyla, $e_m(\alpha_{j_1}, \dots, \alpha_{j_s}) = c_m(\zeta)$ temel simetrik fonksiyonudur; burada
$$ c_m(x) = e_m\bigl(a(x^{j_1}), \dots, a(x^{j_s})\bigr) . $$
Bu $c_m(x)$, rasyonel katsayılı bir polinomdur. $i$, $n$ ile aralarında asal olsun. O zaman $c_m(\zeta^i) = e_m(a(\zeta^{ij_1}), \dots, a(\zeta^{ij_s}))$ olur. $i$ ile çarpma, $n$ modülünde $n$ ile aralarında asal olan kalanları permüte eder ve $a(\zeta^{ij})$, $ij$'ye yalnızca $n$ modülünde bağlıdır. Demek ki $a(\zeta^{ij_t})$ sayıları, başka bir sırayla $\alpha_{j_t}$ sayılarıdır. $e_m$ simetrik olduğundan $c_m(\zeta^i) = c_m(\zeta)$ olur ve @lem:bpq-galois-average gereğince $c_m(\zeta)$ rasyoneldir.

Ayrıca $c_m(\zeta)$, $\alpha_j$ cebirsel tam sayılarının çarpımlarının bir toplamıdır, dolayısıyla @thm:bpq-ring gereğince bir cebirsel tam sayıdır. Demek ki @prop:bpq-rational gereğince bir tam sayıdır ve $P(x)$'in katsayıları tam sayıdır. $Q(0) \ne 0$ olmak üzere $P(x) = x^rQ(x)$ yazın. O zaman $Q(0)$ sıfırdan farklı bir tam sayıdır ve
$$ |Q(0)| = \prod_{\alpha_j \ne 0} |\alpha_j| \le 1 . $$
Demek ki $|Q(0)| = 1$'dir ve sıfırdan farklı her yoldaşın mutlak değeri $1$'dir. Bu, $\alpha = \alpha_1$ için de geçerlidir.
:::

$n = 5$ için $\alpha = (1 + \zeta)/2$ ortalamasında $|\alpha| \approx 0.809$'dur; bu ne $0$ ne de $1$'dir. Demek ki @lem:bpq-average gereğince en az bir yoldaş cebirsel tam sayı değildir. @fig:bpq-average dört yoldaşı gösterir. Bunların $1/16$ olan çarpımı $P$'nin sabit terimidir ve bir tam sayı değildir. Kısım 7.8, $\alpha$'nın kendisinin de cebirsel tam sayı olmadığını gösterir.

::: figure fig:bpq-average {fig=a8-bpq-average width=0.85}
Solda: birim çember üzerinde beşinci birim kökleri ve $\alpha = (1 + \zeta)/2$ ortalaması, dört $(1 + \zeta^j)/2$ yoldaşıyla birlikte. Mutlak değerleri $j = 1, 4$ için $0.809$, $j = 2, 3$ için $0.309$'dur. Sağda: bu değerler çubuklar olarak, $1/16$ çarpımıyla birlikte. $P(x) = x^4 - \frac{3}{2}x^3 + x^2 - \frac{1}{4}x + \frac{1}{16}$ polinomunun bazı katsayıları tam sayı değildir.
:::

## Sınıf lemması

::: theorem thm:bpq-class-lemma (Burnside'ın sınıf lemması) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
$\chi \in \operatorname{Irr}(G)$ ve $C$, $G$'nin $\gcd(|C|, \chi(1)) = 1$ olan bir sınıfı olsun. O zaman $g \in C$ için ya $\chi(g) = 0$ ya da $|\chi(g)| = \chi(1)$ olur.
:::

::: proof
$\rho$, karakteri $\chi$ olan bir temsil, $d = \chi(1)$ olsun ve $a|C| + bd = 1$ olan $a, b$ tam sayılarını seçin. $n$, $g$'nin mertebesi olsun. @prop:chor-basic önermesinin 2. maddesi gereğince $\rho(g)$'nin $\varepsilon_1, \dots, \varepsilon_d$ özdeğerleri $n$. birim kökleridir ve $\alpha = \chi(g)/d$ bunların ortalamasıdır. $n$ ile aralarında asal olan $j$ için $\rho(g^j)$ matrisinin özdeğerleri $\varepsilon_i^j$'lerdir, dolayısıyla $\alpha_j$ yoldaşı $\chi(g^j)/d$'dir.

$j$, $n$ ile aralarında asal olduğundan $g$, $g^j$'nin bir kuvvetidir ve $\langle g^j \rangle = \langle g \rangle$ olur. Demek ki $g$ ve $g^j$ aynı elemanlarla değişmelidir ve merkezleyenleri aynıdır. A3, @prop:act-class-size gereğince $g^j$'nin $C_j$ sınıfının büyüklüğü $|C|$'dir. Demek ki
$$ \alpha_j = \bigl(a|C| + bd\bigr)\frac{\chi(g^j)}{d} = a\,\omega_\chi(C_j) + b\,\chi(g^j) . $$
Bu, @prop:bpq-central-integral, @prop:bpq-character-values ve @thm:bpq-ring gereğince bir cebirsel tam sayıdır. @lem:bpq-average gereğince $\alpha = 0$ ya da $|\alpha| = 1$ olur.
:::

İkinci durum, @prop:chor-basic önermesinin 4. maddesi gereğince $\rho(g)$'nin bir skaler olduğu anlamına gelir. $A_5$'te, tablonun beş hücresinde derece de sınıf büyüklüğü de $1$'den büyüktür ve ikisi aralarında asaldır. @fig:bpq-a5-check bunları gösterir. Her birinde $0$ vardır. $S_4$'te $(1\ 2)(3\ 4)$'ün sınıfında $3$ eleman vardır ve derecesi $2$ olan $\chi_2$ orada $2$ değerini alır. Burada $\rho(g) = I$'dır, çünkü $(1\ 2)(3\ 4)$, $\chi_2$'nin $V_4$ çekirdeğindedir.

::: figure fig:bpq-a5-check {fig=a8-bpq-a5-check width=0.95}
$A_5$'in tablosu; sütunların üstünde $1, 15, 20, 12, 12$ sınıf büyüklükleri vardır. Derece ile sınıf büyüklüğü aralarında asal ve ikisi de $1$'den büyük olduğunda hücre işaretlenmiştir. İşaretli beş hücre şunlardır: büyüklüğü $20$ olan sınıfta $3$ derecesi, iki kez; büyüklüğü $15$ olan sınıfta $4$ derecesi; büyüklüğü $12$ olan iki sınıfta $5$ derecesi. İşaretli her hücrede $0$ vardır.
:::

## Makineyle kontrol

`examples/A8/algint` paketi iki sonucu da Bölüm 4'ün tabloları üzerinde test eder. Bir değeri, Bölüm 3'teki gibi, $\zeta_m$'nin bir polinomu olarak saklar. $m$ ile aralarında asal olan $j$'ler üzerinden alınan $\prod_j (x - c(\zeta_m^j))$ polinomunun katsayıları tam sayı olduğunda $c(\zeta_m)$ değeri bir cebirsel tam sayıdır, çünkü $c(\zeta_m)$ bu polinomun köklerinden biridir.

::: algorithm alg:bpq-central-character (Merkezî karakterler)
Girdi: $G$'nin sınıfları ve değerleri $\mathbb{Q}(\zeta_m)$'de olan bir $T$ tablosu. Çıktı: $\omega_\chi(C)$ değerlerinin tablosu ya da testi geçemeyen ilk değer.

1. Her $\chi$ satırı ve $g \in C$ olan her $C$ sınıfı için $w = |C|\chi(g)/\chi(1)$ sayısını oluşturun.
2. $w$ rasyonel ise bir tam sayı olduğunu test edin.
3. Değilse $w = c(\zeta_m)$ için $\prod_j (x - c(\zeta_m^j))$ polinomunu oluşturun ve katsayılarının tam sayı olduğunu test edin.
:::

```go file=examples/A8/algint/algint.go region=central
omega := make([][]characters.Cyc, len(T))
for n, chi := range T {
    d, _ := chi[0].Rational()
    for k, v := range chi {
        r := new(big.Rat).Quo(big.NewRat(int64(cl.Size[k]), 1), d)
        w := v.Scale(r)
        ok, err := Integral(w)
        if err != nil {
            return nil, err
        }
        if !ok {
            return nil, fmt.Errorf("the value of row %d at class %d is not an algebraic integer", n, k)
        }
        omega[n] = append(omega[n], w)
    }
}
return omega, nil
```

$S_4$, $A_5$, $S_5$ ve $\mathrm{GL}_2(\mathbb{F}_3)$ testi geçer. $S_5$ için her değer bir tam sayıdır. $\mathrm{GL}_2(\mathbb{F}_3)$ için, derecesi $2$ olan iki sadık karakterin merkezî karakterleri, mertebesi $8$ olan elemanların sınıflarında $\pm 3i\sqrt 2$ değerlerini alır ve bunlar $x^2 + 18$'in kökleridir.

::: algorithm alg:bpq-class-lemma (Aralarında asal hücreler)
Girdi: $G$'nin sınıfları ve bir $T$ tablosu. Çıktı: $\gcd(|C|, \chi(1)) = 1$ olan $(\chi, C)$ hücreleri, her biri $0$ olup olmadığı işaretlenmiş olarak, ya da @thm:bpq-class-lemma teoremine uymayan ilk hücre.

1. $\gcd(|C|, \chi(1)) = 1$ olan her $\chi$ satırı ve $C$ sınıfı için, $g \in C$ olmak üzere $v = \chi(g)$ alın.
2. $v = 0$ ise hücreyi $0$ olarak kaydedin. $v\bar v = \chi(1)^2$ ise dolu olarak kaydedin. Değilse başarısızlık bildirin.
:::

```go file=examples/A8/algint/algint.go region=class-lemma
var cells []Cell
for n, chi := range T {
    d, _ := chi[0].Rational()
    deg := d.Num().Int64()
    for k, v := range chi {
        if gcd(cl.Size[k], int(deg)) != 1 {
            continue
        }
        zero := characters.Equal(v, characters.Int(v.M, 0))
        full := characters.Equal(v.Mul(v.Conj()), characters.Int(v.M, deg*deg))
        if !zero && !full {
            return nil, fmt.Errorf("row %d, class %d: the value is not 0 and not of modulus %d", n, k, deg)
        }
        cells = append(cells, Cell{n, k, zero})
    }
}
return cells, nil
```

$1$'in sınıfı ve doğrusal karakterler her tabloda dolu hücreler verir. Bunlar dışında $S_5$'in dört hücresi vardır ve hepsi $0$'dır: $2^21$ tipindeki $15$ elemanda $4$ derecesi ve mertebesi $5$ olan $24$ elemanda $5$ derecesi. $\mathrm{GL}_2(\mathbb{F}_3)$'te derecesi $3$ olan iki karakter, büyüklüğü $8$ olan iki sınıfta, yani mertebesi $3$ ve $6$ olan elemanların sınıflarında sıfırdır.

::: check chk:bpq-class-lemma
1. $n = 4$ için $\alpha = (1 + i)/2$'nin yoldaşlarını hesaplayın ve $\alpha$'nın bir cebirsel tam sayı olup olmadığına karar verin.
2. $S_4$'te hangi hücrelerde derece de sınıf büyüklüğü de $1$'den büyüktür ve ikisi aralarında asaldır? Bu hücrelerde hangi değerler vardır?
3. $\chi(1) = 5$ ve $|C| = 12$ olsun. $g \in C$ için $\chi(g) = 1$ olabilir mi?
:::

---
title: "Kuadratik cisimlerin sınıf sayıları"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/07-dzet-quadratic.md
source_hash: "ac774d23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kuadratik cisim için formül, tam sayılarla bir hesaba dönüşür. Burada $K$, diskriminantı $d$ ve karakteri $\chi_d$ olan bir kuadratik cisimdir; $w$ ve $h$ ise sırasıyla $w_K$ ve $h_K$'dir. $d > 0$ için $\varepsilon > 1$ temel birim olsun.

::: proposition prop:dzet-quadratic-factorization (İki çarpan) {lean="none: the proof uses the Euler product of the Dedekind zeta function, which Mathlib does not have"}
$\operatorname{Re} s > 1$ için $\zeta_K(s) = \zeta(s)L(s, \chi_d)$ olur. Dolayısıyla şu geçerlidir:
$$ L(1, \chi_d) = \frac{2\pi h}{w\sqrt{\lvert d\rvert}} \quad (d < 0), \qquad L(1, \chi_d) = \frac{2h\log\varepsilon}{\sqrt d} \quad (d > 0) . $$ {#eq:dzet-l-one}
:::

@exr:dzet-quadratic birinci ifadenin ispatını ister. İkincisi ondan çıkar: $\zeta$'nın $1$'deki rezidüsü $1$'dir ve $\zeta_K$'nin rezidüsü @ex:dzet-residues içindedir. Demek ki @eq:dzet-imaginary her sanal kuadratik cisim için doğrudur. @fig:dzet-l-values bu serilerden üçünü gösterir. Yavaş yakınsarlar. Şimdi onların yerine sonlu toplamlar koyuyoruz.

::: figure fig:dzet-l-values {fig=t2-dzet-l-values width=0.9}
$d = -4$, $-23$ ve $5$ için $\sum\chi_d(m)/m$'nin kısmi toplamları ve $\pi/4$, $3\pi/\sqrt{23}$ ve $2\log\varepsilon/\sqrt5$ değerleri (kesikli).
:::

## İşaretiyle birlikte Gauss toplamı

$\chi_d$'yi, periyodu $\lvert d\rvert$ olacak biçimde bütün tam sayılara genişletiyoruz. @thm:qfld-character gereğince $d > 0$ için $\chi_d(-a) = \chi_d(a)$ ve $d < 0$ için $\chi_d(-a) = -\chi_d(a)$'dır. $e(x) = e^{2\pi ix}$ yazıyoruz. Bu kısımda $\sqrt d$, $d > 0$ için pozitif köktür, $d < 0$ için ise $\sqrt d = i\sqrt{\lvert d\rvert}$'dir.

::: theorem thm:dzet-gauss-sum (Bir kuadratik cismin Gauss toplamı) {lean="none: the value of the Gauss sum of a fundamental discriminant needs the sign of the quadratic Gauss sum, which Mathlib does not have"}
$d$ bir temel diskriminant olsun. Bütün $k$ tam sayıları için şu geçerlidir:
$$ G_d(k) = \sum_{a=1}^{\lvert d\rvert}\chi_d(a)\,e\!\left(\frac{ak}{\lvert d\rvert}\right) = \chi_d(k)\sqrt d . $$
:::

T1, $\lvert d\rvert$ tek sayı olan bir asal olduğunda bu toplamın karesini bulur (@thm:rcp-gauss-sum-square). Kare, işareti bilmez. Bizim için sınıf sayısının pozitif çıkıp çıkmadığını işaret belirler. İspatımız $\mathbb{Z}[\zeta_p]$'nin iki elemanını, $p$'nin üstündeki asalın yakınında karşılaştırır.

::: proof
*$k = 1$'den aralarında asal $k$'ye.* $\gcd(k, d) = 1$ ise $ak$, $a$ ile birlikte bütün sınıfları dolaşır. Demek ki $G_d(k) = \chi_d(k)G_d(1)$ olur.

*Çarpımlar.* Aralarında asal temel diskriminantlarla $d = d_1d_2$ olsun. $\lvert d\rvert$ modülündeki her sınıf, $\lvert d_1\rvert$ modülünde $a_1$ ve $\lvert d_2\rvert$ modülünde $a_2$ sınıflarının tek bir çifti için $a_1\lvert d_2\rvert + a_2\lvert d_1\rvert$'dir. $\chi_d = \chi_{d_1}\chi_{d_2}$ olduğundan şunu elde ederiz:
$$ G_d(k) = \eta\,G_{d_1}(k)G_{d_2}(k), \qquad \eta = \chi_{d_1}(\lvert d_2\rvert)\,\chi_{d_2}(\lvert d_1\rvert) . $$ {#eq:dzet-gauss-product}
İddiamız şudur: $d_1$ ve $d_2$'nin ikisi de negatifse $\eta = -1$, aksi hâlde $\eta = 1$'dir. İddianın iki tarafı da $d_1$'de ve $d_2$'de çarpımsaldır. Demek ki asal diskriminantları kontrol etmek yeterlidir (@lem:qfld-prime-discriminants). Tek sayı olan $p \neq q$ asalları için $\eta = \left(\frac qp\right)\left(\frac pq\right)$ sayısı, karesel karşılıklılık gereğince, ancak ve ancak $p \equiv q \equiv 3 \pmod 4$ ise $-1$'dir. $p^*$ ile $-4$, $8$, $-8$ için bu sayı $\left(\frac{-1}{p}\right)$, $\left(\frac2p\right)\left(\frac2p\right) = 1$ ve $\left(\frac2p\right)\left(\frac{-2}{p}\right) = \left(\frac{-1}{p}\right)$'dir. Her durumda iddia geçerlidir. $d_1$ ve $d_2$'nin ikisi de negatifse $\sqrt{d_1}\sqrt{d_2} = i^2\sqrt{d_1d_2} = -\sqrt d$ olur. Demek ki her zaman $\eta\sqrt{d_1}\sqrt{d_2} = \sqrt d$'dir ve $d_1$ ile $d_2$ için teorem, $d$ için teoremi verir. Geriye onu asal diskriminantlar için ispatlamak kalır.

*$2$ asalı.* $d = -4$ için $G_d(1) = i - (-i) = 2i$'dir. $d = 8$ için $\chi_d$'nin $1, 3, 5, 7$'deki değerleri $1, -1, -1, 1$'dir ve $G_d(1) = 4\cos\frac{\pi}{4} = 2\sqrt2$ olur. $d = -8$ için bunlar $1, 1, -1, -1$'dir ve $G_d(1) = 4i\sin\frac{\pi}{4} = 2\sqrt2\,i$ olur. $k$ çift olsun. $\lvert d\rvert/2$ sayısı $2$ ya da $4$'tür ve tek sayı olan $a$ için $\chi_d(a + \lvert d\rvert/2) = -\chi_d(a)$ olurken $e(ak/\lvert d\rvert)$ değişmez. Demek ki $G_d(k) = 0$'dır.

*Tek sayı olan bir $p$ asalı.* $d = p^*$, $\zeta = e(1/p)$, $q = (p-1)/2$ ve $g = G_d(1) = \sum_{a=1}^{p-1}\left(\frac ap\right)\zeta^a$ olsun. $p \mid k$ için $G_d(k)$ toplamı $\sum\left(\frac ap\right) = 0$'dır. $k = 1$ için $g$'yi şu çarpımla karşılaştırıyoruz:
$$ P = \prod_{j=1}^{q}(\zeta^{2j-1} - \zeta^{-(2j-1)}) . $$

*$P$'nin değeri.* Çarpanlar, $1$'den $p - 2$'ye kadar olan $c$ tek sayıları için $\zeta^c - \zeta^{-c} = 2i\sin(2\pi c/p)$'dir. Bir çarpanın mutlak değeri $\lvert 1 - \zeta^{2c}\rvert = \lvert 1 - \zeta^{-2c}\rvert$'dir ve $\pm2c$ sayıları $0$ dışındaki bütün sınıfları dolaşır. Demek ki $\lvert P\rvert^2 = \prod_{a=1}^{p-1}\lvert 1 - \zeta^a\rvert = p$ olur. Sinüs, $p/2$ ile $p$ arasındaki $c$ tek sayıları için negatiftir. $p = 4u + 1$ için ve $p = 4u + 3$ için böyle $c \leq p - 2$ sayılarından $u$ tane vardır. Demek ki $P/\lvert P\rvert$, birinci durumda $i^{2u}(-1)^u = 1$, ikincisinde $i^{2u+1}(-1)^u = i$'dir. Dolayısıyla $P = \sqrt{p^*}$ olur.

*İşaret.* @thm:rcp-gauss-sum-square gereğince $g^2 = p^* = P^2$'dir, dolayısıyla $g = P$ ya da $g = -P$ olur. $\lambda = 1 - \zeta$ olsun. $p \nmid a$ için $1 - \zeta^a$ ve $\lambda$'nın her biri $\mathbb{Z}[\zeta]$'da ötekini böler ve $\prod_{a=1}^{p-1}(1 - \zeta^a) = p$'dir. Demek ki $(p) = (\lambda)^{2q}$ olur (@lem:cyfd-lambda). $p$'yi bölen $\lambda^{q+1}$ modülünde hesap yapıyoruz. Euler ölçütü $\left(\frac ap\right) \equiv a^q \pmod p$ verir ve $\zeta^a = (1 - \lambda)^a = \sum_j\binom aj(-\lambda)^j$'dir. Demek ki şu geçerlidir:
$$ q!\,g \equiv \sum_{j=0}^{q}(-\lambda)^j\sum_{a=1}^{p-1}q!\binom aja^q \pmod{\lambda^{q+1}} . $$
Burada $q!\binom aj$, $a$'nın, katsayıları tam sayı ve derecesi $j$ olan bir polinomudur. $p$ modülünde $a^i$'nin $1 \leq a \leq p - 1$ üzerinden toplamı $0 < i < p - 1$ için $0$ ve $i = p - 1$ için $-1$'dir. Ortaya çıkan üsler en az $q$ ve en çok $q + j$'dir. Demek ki yalnızca $j = q$ bir şey verir, o da $a^{q}\cdot a^{q}$ terimidir ve $q!\,g \equiv -(-\lambda)^q$ olur.

$P$ için $\zeta^{c} - \zeta^{-c} = \zeta^{-c}((1 - \lambda)^{2c} - 1) \equiv -2c\lambda \pmod{\lambda^2}$'dir. Demek ki şu geçerlidir:
$$ P \equiv (-\lambda)^q\prod_{j=1}^{q}(4j - 2) = (-\lambda)^q\,\frac{(2q)!}{q!} \pmod{\lambda^{q+1}} . $$
Wilson teoremi gereğince $(2q)! = (p-1)! \equiv -1$'dir, dolayısıyla $q!\,P \equiv -(-\lambda)^q$ olur. Dolayısıyla $\lambda^{q+1}$, $q!(g - P)$'yi böler. $g = -P$ ise $2q!\,P$'yi böler ve $2q!$, $p$ ile aralarında asal olduğundan $P$'yi böler. O zaman $\lambda^{2q+2}$, $P^2 = p^*$'ı böler. Bu bir çelişkidir. Demek ki $g = P$'dir.
:::

## Sınıf sayısı için sonlu bir toplam

::: theorem thm:dzet-finite-formula (Dirichlet'nin sonlu formülleri) {lean="none: the proof uses the factorization of the zeta function of a quadratic field and the Gauss sum of its character, and Mathlib has neither"}
$d$ bir temel diskriminant olsun.

1. $d < 0$ ise $\displaystyle h = -\frac{w}{2\lvert d\rvert}\sum_{0 < a < \lvert d\rvert}a\,\chi_d(a)$ olur. Demek ki $d < -4$ için $\displaystyle h = -\frac{1}{\lvert d\rvert}\sum_{0 < a < \lvert d\rvert}a\,\chi_d(a)$'dır.
2. $d > 0$ ise $\displaystyle h\log\varepsilon = -\frac12\sum_{0 < a < d}\chi_d(a)\log\sin\frac{\pi a}{d}$ olur.
:::

::: proof
@thm:dzet-gauss-sum gereğince $\chi_d(m)\sqrt d = \sum_a\chi_d(a)e(am/\lvert d\rvert)$'dir. $m$'ye bölüyor ve bütün $m \geq 1$ üzerinden topluyoruz:
$$ \sqrt d\,L(1, \chi_d) = \sum_{0 < a < \lvert d\rvert}\chi_d(a)\sum_{m=1}^{\infty}\frac{e(am/\lvert d\rvert)}{m} = -\sum_{0 < a < \lvert d\rvert}\chi_d(a)\operatorname{Log}\bigl(1 - e(a/\lvert d\rvert)\bigr) . $$
İç seri yakınsar, çünkü $z = e(a/\lvert d\rvert) \neq 1$'dir (N5, @ex:cps-boundary). $0 < t < 1$ için $\sum z^mt^m/m = -\operatorname{Log}(1 - tz)$'dir. $\operatorname{Log}$, $1 - z$'de sürekli olduğundan, gerçek ve sanal kısım için Abel teoremi (N1, @thm:abel) $t = 1$'deki değeri verir. $x = a/\lvert d\rvert$ ile $1 - e(x) = -2i\sin(\pi x)\,e^{\pi ix} = 2\sin(\pi x)\,e^{i(\pi x - \pi/2)}$ olur ve $\pi x - \pi/2$, $-\pi/2$ ile $\pi/2$ arasındadır. Demek ki şu geçerlidir:
$$ \operatorname{Log}(1 - e(x)) = \log 2 + \log\sin(\pi x) + i\left(\pi x - \frac{\pi}{2}\right) . $$
Bütün $\chi_d(a)$'ların toplamı $G_d(0) = 0$'dır. Demek ki $\log 2$ ve $-i\pi/2$ sabitleri düşer ve şu kalır:
$$ \sqrt d\,L(1, \chi_d) = -\sum_{0 < a < \lvert d\rvert}\chi_d(a)\log\sin\frac{\pi a}{\lvert d\rvert} - \frac{\pi i}{\lvert d\rvert}\sum_{0 < a < \lvert d\rvert}a\,\chi_d(a) . $$ {#eq:dzet-two-sums}
Şimdi $a$ yerine $\lvert d\rvert - a$ koyuyoruz. Sinüs değişmez. $d < 0$ için karakter işaret değiştirir, dolayısıyla birinci toplam $0$'dır. $\sqrt d = i\sqrt{\lvert d\rvert}$ ve @eq:dzet-l-one ile 1. maddeyi elde ederiz. $d > 0$ için karakter değişmez, dolayısıyla $\sum a\chi_d(a) = \sum(d - a)\chi_d(a) = -\sum a\chi_d(a)$ olur ve ikinci toplam $0$'dır. @eq:dzet-l-one ile 2. maddeyi elde ederiz.
:::

::: example ex:dzet-minus-23 (Son bir kez $\mathbb{Q}(\sqrt{-23})$ cismi)
@ex:qfld-chi-23 gereğince $\chi_{-23}(a) = 1$ olan $a < 23$ sayıları $1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18$'dir, yani $23$ modülündeki karelerdir. Toplamları $92$'dir. $1$'den $22$'ye kadar bütün $a$'ların toplamı $253$'tür, dolayısıyla öteki on bir sayının toplamı $161$'dir. Dolayısıyla $h = -\frac{92 - 161}{23} = 3$ olur. Hiçbir ideal, hiçbir form ve hiçbir sınır kullanmadık (@fig:dzet-finite-sum).
:::

::: figure fig:dzet-finite-sum {fig=t2-dzet-finite-sum width=0.9}
$0 < a < 23$ için $a\chi_{-23}(a)$ terimleri. Eksenin üstündeki çubukların toplamı $92$, altındakilerin toplamı $161$'dir. Fark $3 \cdot 23$'tür.
:::

::: example ex:dzet-real (İki gerçek cisim)
1. $d = 5$ için $\chi_d$'nin $1, 2, 3, 4$'teki değerleri $1, -1, -1, 1$'dir. Formül şunu verir:
$$ h\log\varepsilon = \log\frac{\sin 72^\circ}{\sin 36^\circ} = \log(2\cos 36^\circ) = \log\frac{1 + \sqrt5}{2} . $$
$\varepsilon = (1 + \sqrt5)/2$ olduğundan $h = 1$ elde ederiz.
2. $d = 229$ için $228$ logaritmanın toplamı $h\log\varepsilon = 8.137\ldots$ verir. Temel birim $\varepsilon = (15 + \sqrt{229})/2$'dir ve $\log\varepsilon = 2.712\ldots$'dir. Demek ki $h = 3$'tür. Toplamda $1$'in altında bir hata bunu yine gösterirdi, çünkü $h$ bir tam sayıdır.
:::

::: algorithm alg:dzet-class-number (Sonlu formülden sınıf sayısı) {lean="none: the specification of the algorithm is the finite class number formula of Dirichlet, which Mathlib does not have"}
Girdi: bir $d < 0$ temel diskriminantı. Çıktı: $h(d)$ sınıf sayısı.

```go file=examples/T2/zeta/zeta.go region=classnumber
// ClassNumber returns the class number of the imaginary quadratic field of
// discriminant d, from the sum of a chi_d(a) for 0 < a < |d|.
func ClassNumber(d int64) int64 {
    w := int64(2)
    switch d {
    case -3:
        w = 6
    case -4:
        w = 4
    }
    sum := int64(0)
    for a := int64(1); a < -d; a++ {
        sum += a * int64(quadratic.Chi(d, a))
    }
    return -w * sum / (2 * -d) // the division is exact
}
```
:::

Algoritma yaklaşık $\lvert d\rvert$ adım gerektirir ve indirgenmiş formlarla çalışan @alg:qfld-class-number daha azını gerektirir. Demek ki hesaplamanın en iyi yolu değildir, ama bağımsız bir kontroldür: ikisi $-2000 < d < 0$ olan bütün $d$ temel diskriminantları için uyuşur. Formül teoremler de verir. $d < -4$ için şuna dönüştürülebilir:
$$ h = \frac{1}{2 - \chi_d(2)}\sum_{0 < a < \lvert d\rvert/2}\chi_d(a) $$ {#eq:dzet-half-sum}
(@exr:dzet-half-sum). $h > 0$ olduğundan, $p > 3$ olan bir $p \equiv 3 \pmod 4$ asalı modülündeki karelerin yarısından fazlası $p/2$'nin altındadır (@exr:dzet-residues). İfade elemanterdir, ama ispat $s = 1$'deki bir limitten geçer.

::: check chk:dzet-quadratic
1. $h(-15)$'i @thm:dzet-finite-formula ile hesaplayın.
2. @thm:dzet-gauss-sum teoremini $d = -3$ ve $k = 1, 2, 3$ için kontrol edin.
3. $L(1, \chi_8)$'in değeri nedir? Serinin $0$ olmayan ilk dört terimini verin.
:::

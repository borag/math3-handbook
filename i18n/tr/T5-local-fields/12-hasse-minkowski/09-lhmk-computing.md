---
title: "Hesaplama"
source: content/T5-local-fields/12-hasse-minkowski/09-lhmk-computing.md
source_hash: "be36574c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teorem, sonlu sayıda işaretin soruyu belirlediğini söyler. Bu kısımda bunu iki programa çeviriyoruz. Birincisi bir formun rasyonel bir sıfırı olup olmadığına karar verir. İkincisi bir koniğin bir sıfırını bulur.

## Karar

::: algorithm alg:lhmk-decide (Rasyonel bir sıfır var mıdır?)
Girdi: hiçbiri $0$ olmayan $a_1, \dots, a_n$ tam sayıları. Çıktı: $Q = \langle a_1, \dots, a_n \rangle$'nin $\mathbb{Q}$ üzerinde bir sıfırı varsa “evet”. Yoksa, $Q$'nun hiçbir sıfırının olmadığı bir $v$ yeri.

1. $n = 1$ ise herhangi bir yerle “hayır” cevabını verin.
2. Bütün $a_i$'lerin işareti aynıysa $\infty$ yeriyle “hayır” cevabını verin.
3. $n \geq 5$ ise “evet” cevabını verin.
4. $p = 2$ için ve bir $a_i$'yi bölen, tek sayı olan her $p$ asalı için: $\mathbb{Q}_p$ üzerinde $d(Q)$ ve $\varepsilon_p(Q)$'yu hesaplayın ve @thm:lqfm-isotropy kullanın. $Q$'nun $\mathbb{Q}_p$'de hiçbir sıfırı yoksa $p$ yeriyle “hayır” cevabını verin.
5. “Evet” cevabını verin.
:::

Köşegen olmayan bir form önce @thm:form-orthogonal-basis ile köşegen yapılır. Sonra tam sayılar elde etmek için karelerle çarpıyoruz.

Cevap neden doğrudur? Bir “hayır” her zaman doğrudur, çünkü rasyonel bir sıfır her yerde bir sıfırdır. Cevap “evet” olsun. $n \geq 5$ için bu, @cor:lhmk-meyer sonucudur. $n = 3$ ve $n = 4$ için form, adım 4'ün bakmadığı her asalda bir birim formdur, dolayısıyla @prop:lqfm-unimodular gereğince orada bir sıfırı vardır. O zaman @thm:lhmk-hasse-minkowski uygulanır. $n = 2$ için adım 4'ün dışındaki asallar kendiliğinden çözülmez. Ama $-a_1a_2$, adım 2 gereğince pozitiftir ve adım 4 gereğince her $p$ asalındaki değerlemesi çift sayıdır. Demek ki bir karedir.

@fig:lhmk-decision her rank için yapılan işi gösterir.

::: figure fig:lhmk-decision {fig=t5-lhmk-decision width=0.95}
$n$ rankına göre karar. Rank büyüdükçe koşulların sayısı azalır. Rank $5$'ten itibaren yalnızca gerçek yer kalır.
:::

$n = 3$ için, @cor:lhmk-one-place gereğince, bir yeri atlayabiliriz. En büyük asal iyi bir seçimdir. $n \geq 5$ için hiçbir sayıyı çarpanlarına ayırmamız gerekmez.

Program, Bölüm 11'in `hilbert` paketindeki `Isotropic` fonksiyonunu kullanır.

```go file=examples/T5/hasse/hasse.go region=decide
// Decide says if the form with the entries a has a zero over Q. If not, then
// it also returns a place where the form has no zero.
func Decide(a []int64) (ok bool, place int64) {
    n, positive := len(a), 0
    for _, c := range a {
        if c > 0 {
            positive++
        }
    }
    if positive == 0 || positive == n {
        return false, hilbert.Inf
    }
    if n >= 5 {
        return true, 0
    }
    for _, p := range badPrimes(a) {
        if !hilbert.Isotropic(a, p) {
            return false, p
        }
    }
    return true, 0
}
```

## Bir koniğin bir sıfırı

Şimdi $n = 3$ olsun. Denklemi şu biçime getiriyoruz:
$$ z^2 = ax^2 + by^2 $$ {#eq:lhmk-normal-form}
Burada $a$ ve $b$, @eq:lqfm-ternary içindeki gibi, karesiz tam sayılardır. $5x^2 + 7y^2 = 13z^2$ için $13$ ile çarpıyor ve $(13z)^2 = 65x^2 + 91y^2$ elde ediyoruz. Sonraki algoritmanın düşüncesi Legendre'a dayanır. $b$ küçük değilse onun yerine daha küçük bir $b_1$ sayısı koyuyoruz. $(a, b_1)$ için bir sıfır, $(a, b)$ için bir sıfır verir.

::: algorithm alg:lhmk-conic (Bir konik üzerinde iniş)
Girdi: $0$ olmayan karesiz $a$ ve $b$ tam sayıları. Çıktı: @eq:lhmk-normal-form denkleminin bir $(x, y, z)$ sıfırı ya da “yok”.

1. $\lvert a \rvert > \lvert b \rvert$ ise $a$ ile $b$'nin yerini, sonunda da $x$ ile $y$'nin yerini değiştirin.
2. $a = 1$ ise $(1, 0, 1)$ döndürün. $b = 1$ ise $(0, 1, 1)$ döndürün. $a = b = -1$ ise “yok” döndürün.
3. $t^2 \equiv a \pmod b$ ve $\lvert t \rvert \leq \frac{\lvert b \rvert}2$ olan bir $t$ tam sayısı arayın. Böyle bir $t$ yoksa “yok” döndürün.
4. Karesiz bir $b_1$ tam sayısı ve $m \geq 1$ ile $t^2 - a = b\,b_1m^2$ yazın.
5. Bu algoritmayla $z^2 = ax^2 + b_1y^2$'nin bir $(x_1, y_1, z_1)$ sıfırını bulun. Hiç yoksa “yok” döndürün.
6. $x = z_1 + tx_1$, $y = b_1my_1$, $z = tz_1 + ax_1$ döndürün.
:::

::: proposition prop:lhmk-conic (İniş doğrudur) {lean="none: this library has no descent on conics yet"}
@alg:lhmk-conic sonlu sayıda adımdan sonra durur. Bir üçlü döndürürse bu, $z^2 = ax^2 + by^2$'nin bir sıfırıdır. “Yok” döndürürse $(a, b)_v = -1$ olan bir $v$ yeri vardır.
:::

::: proof
*Durur.* Adım 2'den sonra $\lvert a \rvert \leq \lvert b \rvert$ ve $\lvert b \rvert \geq 2$'dir. Adım 4'te $t^2 - a$ sayısı $0$ değildir, çünkü $a$ karesizdir ve $1$ değildir. Demek ki
$$ 1 \leq \lvert b_1 \rvert \leq \frac{t^2 + \lvert a \rvert}{\lvert b \rvert} \leq \frac{\lvert b \rvert}4 + 1 < \lvert b \rvert . $$
$\lvert a \rvert + \lvert b \rvert$ toplamı her adımda küçülür.

*Bir üçlü bir sıfırdır.* Adım 2'de bu hemen görülür. Adım 6'da
$$ (tz_1 + ax_1)^2 - a(z_1 + tx_1)^2 = (t^2 - a)(z_1^2 - ax_1^2) $$ {#eq:lhmk-descent}
özdeşliği $z^2 - ax^2 = b\,b_1m^2 \cdot b_1y_1^2 = by^2$ verir. $x = y = z = 0$ ise $y_1 = 0$'dır. $(x_1, z_1)$'den $(x, z)$'ye giden doğrusal dönüşümün determinantı $\pm(t^2 - a) \neq 0$'dır, dolayısıyla $x_1 = z_1 = 0$ da olur. Bu bir çelişkidir.

*“Yok” cevabı doğrudur.* $\lvert a \rvert + \lvert b \rvert$ üzerinde tümevarım kullanıyoruz. $a = b = -1$ için $v = \infty$ alın. Adım 3'te hiçbir $t$ olmasın. Çin kalan teoremi gereğince $a$'nın $p$ modülünde bir kare olmadığı bir $p \mid b$ asalı vardır. O zaman $p$ tek sayıdır ve $a$'yı bölmez. Demek ki $v_p(b) = 1$ olduğundan $(a, b)_p = \left(\frac ap\right) = -1$'dir. “Yok” adım 5'ten gelirse $(a, b_1)_v = -1$ olan bir $v$ vardır. Şimdi $t^2 = a \cdot 1^2 + (b\,b_1)m^2$ eşitliği $(a, b\,b_1)_v = 1$ olduğunu gösterir. Demek ki $(a, b)_v = (a, b_1)_v = -1$'dir.
:::

Önerme, @thm:padl-ternary teoreminin ikinci bir ispatıdır. $\langle a, b, -1 \rangle$'in her yerde bir sıfırı varsa bütün $(a, b)_v$ işaretleri $1$'dir ve algoritma bir sıfır döndürür.

::: example ex:lhmk-descent (Birinci denkleme dönüş)
$a = 65 = 5 \cdot 13$ ve $b = 91 = 7 \cdot 13$ olsun. $t^2 \equiv 65 \pmod{91}$ gerekir. $13$ modülünde bu $t \equiv 0$ olduğunu, $7$ modülünde $t^2 \equiv 2$, dolayısıyla $t \equiv \pm 3$ olduğunu söyler. $t = 39$ alıyoruz. O zaman
$$ 39^2 - 65 = 1456 = 91 \cdot 1 \cdot 4^2 , $$
dolayısıyla $b_1 = 1$ ve $m = 4$'tür. $z^2 = 65x^2 + y^2$ denkleminin $(x_1, y_1, z_1) = (0, 1, 1)$ sıfırı vardır. Adım 6, $x = 1$, $y = 4$ ve $z = 39$ verir. Gerçekten $65 + 91 \cdot 16 = 1521 = 39^2$'dir. $z = 13 \cdot 3$ ile $5x^2 + 7y^2 = 13z^2$'nin $(1, 4, 3)$ çözümünü elde ederiz.
:::

Burada bir adım yetti. Genel olarak $b$'nin büyüklüğü neredeyse dörtte birine iner, dolayısıyla adımların sayısı en çok yaklaşık $\log_4 \lvert ab \rvert$'dir. Zor kısım $b$'yi çarpanlarına ayırmaktır. Bu, adım 3'teki karekök için gerekir. Program şudur. `sqrtMod` fonksiyonu bütün $t$'leri dener; bu, küçük sayılar için yeterlidir.

```go file=examples/T5/hasse/hasse.go region=conic
// Conic returns a zero of z^2 = a x^2 + b y^2 for squarefree a and b.
func Conic(a, b int64) (x, y, z int64, ok bool) {
    if abs(a) > abs(b) {
        y, x, z, ok = Conic(b, a)
        return x, y, z, ok
    }
    switch {
    case a == 1:
        return 1, 0, 1, true
    case b == 1:
        return 0, 1, 1, true
    case b == -1: // then a = -1 too
        return 0, 0, 0, false
    }
    t, ok := sqrtMod(a, abs(b))
    if !ok {
        return 0, 0, 0, false
    }
    b1, m := squarefree((t*t - a) / b)
    x1, y1, z1, ok := Conic(a, b1)
    if !ok {
        return 0, 0, 0, false
    }
    return reduce(z1+t*x1, b1*m*y1, t*z1+a*x1)
}
```

::: pitfall pit:lhmk-squarefree (Karesiz ya da değil)
Algoritma karesiz sayılar gerektirir. $a = 3$ ve $b = 9$ olsun. $z^2 = 3x^2 + 9y^2$ denkleminin $(0, 1, 3)$ sıfırı vardır. Adım 3'te $b = 9$ ile $t^2 \equiv 3 \pmod 9$ gerekirdi ve bunun hiçbir çözümü yoktur. Demek ki önce kareleri çıkarın: $b = 9$'dan $b = 1$'e geçiyoruz ve $b = 1$ için bir $(x, y, z)$ sıfırı, $b = 9$ için $(3x, y, 3z)$ olur.
:::

## Başka global cisimler

Hasse ve Minkowski'nin teoremi daha çok cisim için doğrudur. Bir *sayı cismi*, $\mathbb{Q}$'nun sonlu bir genişlemesidir. Yerleri, @def:labs-place tanımındaki gibi, mutlak değerlerinin sınıflarıdır ve her yerin bir tamlaması vardır.

::: theorem thm:lhmk-global-fields (Hasse) {lean="none: the book states this result without a proof"}
$K$, bir sayı cismi ya da, $q$ tek sayı olmak üzere, $\mathbb{F}_q(t)$'nin sonlu bir genişlemesi olsun. $K$ üzerindeki bir kuadratik formun, ancak ve ancak $K$'nin her $v$ yeri için $K_v$ tamlaması üzerinde bir sıfırı varsa $K$ üzerinde bir sıfırı vardır.
:::

Bunu ispatlamıyoruz. Hasse bunu sayı cisimleri için 1924'te yaptı [@hasse1924]. İspatın adımları aynıdır, bir yeni güçlük vardır. Rank $3$ için sayıların büyüklüğü üzerinde bir iniş yetmez. $K$'nin bir elemanının, her yerde bir norm ise $K$'nin bir kuadratik genişlemesinden bir norm olması gerekir. Çarpım formülü de yeni bir ispat gerektirir ve Dirichlet teoremi $K$ için bilinmelidir. T6'da bunların hepsi vardır.

$q$ tek sayı olmak üzere $\mathbb{F}_q(t)$ rasyonel fonksiyonlar cismi için bu bölümün ispatını izleyebilirsiniz. Karşılıklılık yasası @thm:lpos-reciprocity teoremidir. $\mathbb{F}_q[t]$'deki polinomlar için Dirichlet teoremi de gerekir; bu kitap onu ispatlamaz. Rankı $5$ olan formların her zaman bir sıfırı vardır, çünkü hiçbir yer gerçek değildir.

::: check chk:lhmk-computing
1. Algoritmayla $\langle 1, 1, -3, -3 \rangle$ ve $\langle 1, 1, 1, -28 \rangle$'in rasyonel bir sıfırı olup olmadığına karar verin.
2. $z^2 = 2x^2 + 7y^2$ için inişi kullanın.
3. $n \geq 5$ için @alg:lhmk-decide algoritmasının 4. adımı neden gerekmez?
:::

---
title: Toplam denetimi protokolü
source: content/D14-computational-complexity/10-interactive-proofs/06-ipsp-sum-check.md
source_hash: "f7c26bec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her seferinde bir yön

$p$ bir asal, $g$, $\mathbb{F}_p$ üzerinde $x_1, \dots, x_n$ değişkenli bir polinom olsun ve onun bir küpün köşelerindeki değerlerinin toplamını ele alın:
$$ \sum_{x_1 \in \{0,1\}} \sum_{x_2 \in \{0,1\}} \cdots \sum_{x_n \in \{0,1\}} g(x_1, \dots, x_n) . $$ {#eq:ipsp-sum}
Bir ispatlayıcı toplamın $c$ olduğunu iddia ediyor. Doğrulayıcının $g$'yi yalnızca birkaç noktada hesaplayacak zamanı vardır.

Birinci değişkeni tutun ve öbürleri üzerinden toplayın. Bu, bir değişkenli bir polinom verir:
$$ s_1(X) = \sum_{x_2, \dots, x_n \in \{0,1\}} g(X, x_2, \dots, x_n) . $$
@eq:ipsp-sum içindeki toplam $s_1(0) + s_1(1)$'dir. $g$'nin $x_1$'e göre derecesi küçükse $s_1$ az sayıda katsayıyla verilir ve ispatlayıcı bunları gönderebilir. Doğrulayıcı $s_1(0) + s_1(1) = c$ olduğunu denetler. Ama derecesi en çok $d$ olan iki farklı polinom en çok $d$ noktada aynı değeri alır. Bu yüzden bunun gerçek $s_1$ olup olmadığını görmek için doğrulayıcı rastgele bir $r_1$ noktası seçer ve $s_1(r_1)$'in doğru olduğunun bir ispatını ister. Bu yine @eq:ipsp-sum biçiminde, $g(r_1, x_2, \dots, x_n)$ için ve yarısı kadar terimli bir toplamdır. @fig:ipsp-sum-check ilk adımları gösterir.

::: figure fig:ipsp-sum-check {fig=d14-ipsp-sum-check width=1}
@ex:ipsp-sum için bir polinomun bir küpün köşelerindeki değerleri, art arda birer yönde toplanmış. Doğrulayıcı $x_1$ yönünün yerine rastgele bir $r_1$ noktası koyar.
:::

::: theorem thm:ipsp-sum-check (Toplam denetimi) {lean="none: Mathlib has the bound for the roots of a polynomial, but no protocols"}
$g$, $\mathbb{F}_p$ üzerinde, her birine göre derecesi en çok $d$ olan $n$ değişkenli bir polinom, $d \geq 1$ ve $c \in \mathbb{F}_p$ olsun. $n$ turlu ve açık paralı bir protokol vardır. Doğrulayıcı $\mathbb{F}_p$'nin $n$ rastgele elemanını seçer, $g$'yi bir noktada hesaplar ve bunun dışında yalnızca $n$, $d$ ve $\log p$'ye göre polinom sayıda adım atar.

1. @eq:ipsp-sum toplamı $c$ ise dürüst ispatlayıcı doğrulayıcının $1$ olasılıkla kabul etmesini sağlar.
2. Toplam $c$ değilse her ispatlayıcı için doğrulayıcı en çok $\frac{nd}{p}$ olasılıkla kabul eder.
:::

Buna C. Lund, L. Fortnow, H. Karloff ve N. Nisan'ın **toplam denetimi protokolü** (sum-check protocol) denir [@lund1992].

::: proof
*Protokol.* $c_0 = c$ koyun. $i$ numaralı turda $r_1, \dots, r_{i-1}$ noktaları bilinir ve o andaki iddia, şu polinomun
$$ s_i(X) = \sum_{x_{i+1}, \dots, x_n \in \{0,1\}} g(r_1, \dots, r_{i-1}, X, x_{i+1}, \dots, x_n) $$ {#eq:ipsp-partial}
$s_i(0) + s_i(1) = c_{i-1}$ koşulunu sağladığıdır. İspatlayıcı bir $\tilde{s}_i$ polinomunun $d + 1$ katsayısını gönderir. Bunlar $\mathbb{F}_p$'nin $d + 1$ elemanı değilse ya da $\tilde{s}_i(0) + \tilde{s}_i(1) \neq c_{i-1}$ ise doğrulayıcı reddeder. Aksi hâlde $r_i$'yi rastgele seçer, gönderir ve $c_i = \tilde{s}_i(r_i)$ koyar. $n$ numaralı turdan sonra $g(r_1, \dots, r_n) = c_n$ ise kabul eder.

*Tamlık.* İddia doğruysa dürüst ispatlayıcı $\tilde{s}_i = s_i$ gönderir. @eq:ipsp-partial gereğince $s_{i+1}(0) + s_{i+1}(1) = s_i(r_i) = c_i$ olur, dolayısıyla her denetleme geçilir ve $s_n(r_n) = g(r_1, \dots, r_n)$ olur.

*Sağlamlık.* $c_i$, $g(r_1, \dots, r_i, x_{i+1}, \dots, x_n)$'in bütün $x_{i+1}, \dots, x_n \in \{0, 1\}$ üzerinden toplamı ise $c_i$'ye *doğru* deyin. $c_0$ iddiası yanlıştır. Doğrulayıcı kabul ederse $c_n$ doğrudur. Demek ki bir $i$ turunda $c_{i-1}$ iddiası yanlış, $c_i$ doğrudur. O zaman
$$ \tilde{s}_i(0) + \tilde{s}_i(1) = c_{i-1} \neq s_i(0) + s_i(1) , \qquad \tilde{s}_i(r_i) = s_i(r_i) . $$
Birinci parça $\tilde{s}_i - s_i$'nin sıfır polinomu olmadığını gösterir. Derecesi en çok $d$'dir, dolayısıyla en çok $d$ sıfırı vardır. İspatlayıcı $\tilde{s}_i$'yi $r_i$'yi görmeden önce sabitler. Demek ki önceden ne olmuş olursa olsun, ikinci parçanın olasılığı en çok $\frac dp$'dir. $n$ tur üzerinden birleşim sınırı $\frac{nd}{p}$ verir.
:::

*Paralardan rastgele elemanlar.* $\ell \geq 2 \log p$ paralık bir bloğu bir sayı olarak alın ve onu $p$ modülüne göre indirgeyin. Bir kalan en çok $\frac{2^\ell}{p} + 1$ bloktan gelir, dolayısıyla olasılığı en çok $\frac1p + 2^{-\ell} \leq \frac2p$'dir. Böyle noktalarla bu kısmın ve sonraki kısmın bütün sınırları en çok $2$ katına çıkar. Aşağıdaki sabitler buna yer bırakır.

## Bir formül bir polinom olur

Bir formülün **aritmetikleştirme**si (arithmetization) doğruluk değerlerinin yerine sayılar koyar: doğru için $1$, yanlış için $0$. $x_i$ değişkeni $x_i$ olarak kalır ve
$$ \lnot a \mapsto 1 - a , \qquad a \land b \mapsto a b , \qquad a \lor b \mapsto a + b - ab = 1 - (1-a)(1-b) . $$ {#eq:ipsp-arithmetic}
Sonuç olan $\hat\varphi$, $\{0, 1\}^n$'nin her noktasında $\varphi$'nin değerini alan bir polinomdur. $\mathbb{F}_p^n$'nin bütün öbür noktalarında da değerleri vardır. Bir tümcede hiçbir değişken iki kez geçmiyorsa tümce, değişkenlerinin her birine $1$ derece katar. Demek ki $m$ tümceli bir CNF için $\hat\varphi$'nin her değişkene göre derecesi en çok $m$'dir. Doğrulayıcı sayıları yerine koyar ve hesaplar, polinomu açmaz.

$\varphi$'yi sağlayan atamaların sayısı, $p$ modülüne göre alınan, $g = \hat\varphi$ için @eq:ipsp-sum toplamıdır.

::: example ex:ipsp-sum (101 modülüne göre bir çalışma)
$\varphi = (x_1 \lor x_2) \land (\lnot x_1 \lor x_3)$ olsun. Polinomu şudur:
$$ \hat\varphi = (x_1 + x_2 - x_1 x_2)(1 - x_1 + x_1 x_3) . $$
$x_1 = 0$ için bu $x_2$'dir, $x_1 = 1$ için ise $x_3$'tür. Demek ki küp üzerinden toplam $2 + 2 = 4$'tür. $p = 101$ olsun. Dürüst ispatlayıcı $s_1 = 2 + x - x^2$ gönderir ve gerçekten $s_1(0) + s_1(1) = 4$'tür. $7$, $20$ ve $55$ noktalarıyla çalışma şöyledir:

| Tur | Mesaj | $0$ ve $1$'deki değerlerin toplamı | Nokta | Yeni iddia |
| --- | --- | --- | --- | --- |
| 1 | $2 + x - x^2$ | $4$ | $7$ | $-40 = 61$ |
| 2 | $-35 + 30x$ | $-40 = 61$ | $20$ | $565 = 60$ |
| 3 | $72 - 84x$ | $60$ | $55$ | $-4548 = 98$ |

Sonunda doğrulayıcı, $101$ modülüne göre
$$ \hat\varphi(7, 20, 55) = (7 + 20 - 140)(1 - 7 + 385) = (-113) \cdot 379 = 98 $$
değerini hesaplar ve kabul eder.

Şimdi bir yalancı toplamın $5$ olduğunu iddia etsin. $2 + x - x^2$ mesajı ilk denetlemeyi geçmezdi, bu yüzden yalancı örneğin, değerleri $2$ ve $3$ olan $2 + 3x - 2x^2$ mesajını gönderir (@fig:ipsp-cheat). Bu, gerçek polinomla yalnızca $x = 0$ ve $x = 2$'de aynı değeri alır. $7$ noktası, $61$ yerine yanlış $26$ iddiasını verir.
:::

::: figure fig:ipsp-cheat {fig=d14-ipsp-cheat width=0.9}
@ex:ipsp-sum içindeki gerçek birinci mesaj ve bir yalancının mesajı, gerçek sayılar üzerinde çizilmiş. İki noktada aynı değeri alırlar. $\mathbb{F}_{101}$'in rastgele bir noktası $\frac{2}{101}$ olasılıkla bunlardan biridir.
:::

## Program

Bir `Field`, $p$ modülüne göre işlemleriyle bir $p$ asalıdır: `Norm` kalanı verir, `At(s, x)` ise $0, 1, \dots$ noktalarındaki değerleri `s` içindeki sayılar olan polinomun `x`'teki değerini verir. Demek ki burada bir mesajın $d + 1$ katsayı yerine $d + 1$ değeri vardır ve bunlar $p > d$ için aynı bilgiyi taşır. Bir `Poly`'nin her değişkene göre derecesi için bir `Deg[i]` sınırı ve değerleri için `At` fonksiyonu vardır. Bir `Prover` önceki noktaları ve o andaki iddiayı alır.

```go file=examples/D14/interactive/interactive.go region=sumcheck
// Poly is a polynomial in len(Deg) variables over F_p. Deg[i] bounds its degree in the variable i.
type Poly struct {
    Deg []int
    At  func(point []int64) int64
}

// Prover returns the message of a round: the values at 0, 1, ..., Deg[i] of a polynomial. The number of
// the round is i = len(r), and r has the points of the rounds before. The present claim is c.
type Prover func(r []int64, c int64) []int64

// SumCheck checks the claim that the values of g at all points with coordinates 0 and 1 have the sum c.
// It returns the answer, the points and the claims, the first claim included.
func SumCheck(p Field, g Poly, c int64, prove Prover, rng *rand.Rand) (ok bool, r, claims []int64) {
    claims = []int64{c}
    for _, d := range g.Deg {
        s := prove(r, c)
        if len(s) != d+1 || p.Norm(s[0]+s[1]) != c {
            return false, r, claims
        }
        x := rng.Int64N(int64(p)) // the coins of this round
        c = p.At(s, x)
        r, claims = append(r, x), append(claims, c)
    }
    return g.At(r) == c, r, claims
}
```

Aynı paketteki `Honest` fonksiyonu, @eq:ipsp-partial içindeki $2^{n-i}$ terimi toplayan dürüst ispatlayıcıyı kurar. `Liar` fonksiyonu, mesajları her denetlemeyi geçen bir ispatlayıcı kurar. Bu ispatlayıcı uyuşma noktalarını, derecenin izin verdiği kadar çok sayıda, rastgele seçer ve bazen bunlardan ikisi eşittir. $5$ iddiasıyla ve sabit bir tohumla $100$ çalıştırmada yalancı $95$ kez yakalandı. Teorem ona en çok $\frac{3 \cdot 2}{101} < 0.06$ olasılıkla kazanma izni verir. @exr:ipsp-liar alıştırmasında bir yalancının en büyük şansını hesaplarsınız.

## Atamaları saymak

$p$ modülüne göre $0$ ve $p$ sayımları aynı görünür. Birkaç asal birlikte bir sayımı ispatlar.

::: theorem thm:ipsp-sharp-sat (Lund, Fortnow, Karloff, Nisan) {lean="none: a statement about formulas and protocols"}
Bir $\varphi$ 3-CNF'si ile onu sağlayan atamaların kesin $c$ sayısından oluşan bütün $\langle \varphi, c \rangle$ ikililerinin kümesi, açık paralarla ve $1$ tamlığıyla, $\mathrm{IP}$ içindedir.
:::

::: proof
$N$ girdinin uzunluğu olsun ve $\varphi$'nin $n \geq 1$ değişkeni ve $m$ tümcesi olsun. Bir tümcede tekrarlanan literalleri ve bir değişkeni ve onun değillemesini birlikte içeren her tümceyi çıkarın. Bu hiçbir değeri değiştirmez. Artık $n, m \leq N$ olur ve $\hat\varphi$'nin her değişkene göre derecesi en çok $N$'dir. $c > 2^n$ ise doğrulayıcı reddeder.

*Asallar.* Doğrulayıcı $6 N^2$'den büyük en küçük $n$ asalı deneme bölmesiyle bulur. $64 N^3$ ile @lem:spcx-primes gereğince $128 N^3$'e kadar en az
$$ \frac{64 N^3}{\log (128 N^3)} = \frac{64 N^3}{7 + 3 \log N} \geq 7 N^2 $$
asal vardır. Bunlardan en çok $6N^2$ tanesi $6N^2$'den büyük değildir ve $7N^2 - 6N^2 \geq n$ olur. Demek ki bütün bu asallar en çok $128 N^3$'tür ve deneme bölmesi polinom zaman alır.

*Protokol.* Oyuncular, asalların her biri için art arda, $\hat\varphi$ için $p$ modülüne göre ve $c \bmod p$ iddiasıyla toplam denetimi protokolünü çalıştırır. Her çalıştırmanın $n$ turu vardır, dolayısıyla ispatlayıcı bir çalıştırmanın nerede başladığını bilir. Bütün çalıştırmalar kabul ederse doğrulayıcı kabul eder.

*Tamlık.* $c$ doğruysa her asal modülüne göre de doğrudur.

*Sağlamlık.* $c$ yanlış olsun ve $c'$ doğru sayı olsun. O zaman $0 < |c - c'| \leq 2^n$ olur. $n$ asalın çarpımı $2^n$'den büyüktür, dolayısıyla $c - c'$'yü bölmez. Asallar farklıdır, dolayısıyla bunlardan en az biri $c - c'$'yü bölmez. Bu asal için iddia yanlıştır ve @thm:ipsp-sum-check gereğince onun çalıştırması en çok
$$ 2 \cdot \frac{n N}{p} \leq \frac{2 N^2}{6 N^2} = \frac13 , $$
olasılıkla kabul eder; buradaki $2$ çarpanı paralardan elde edilen rastgele noktalar içindir.
:::

::: pitfall pit:ipsp-small-prime (Fazla küçük bir cisim)
$p \leq nd$ ise $\frac{nd}{p}$ sınırının hiçbir değeri yoktur. Önce $nd$'yi hesaplayın, $p$'yi ondan sonra seçin.
:::

::: corollary cor:ipsp-ph (Hiyerarşinin etkileşimli ispatları vardır) {lean="none: Mathlib has no such classes"}
$\mathrm{P}^{\mathrm{\#P}} \subseteq \mathrm{IP}$ olur. Demek ki $\mathrm{PH} \subseteq \mathrm{IP}$ olur ve $\mathrm{coNP}$ içindeki her kümenin bir etkileşimli ispatı vardır.
:::

::: proof
Bir $M$ makinesi, bir $g \in \mathrm{\#P}$ fonksiyonuna sorularla polinom zamanda $A$'ya karar versin (@def:shrp-reductions). Uzunluğu $n$ olan girdilerde $t \geq 1$ olmak üzere en çok $t = t(n)$ soru sorar ve sonraki sorular önceki cevaplara bağlı olabilir. Doğrulayıcı $M$'yi kendisi çalıştırır. $M$, $g(w)$'yi sorduğunda doğrulayıcı, tam olarak $g(w)$ sağlayan ataması olan bir $\varphi_w$ 3-CNF'si hesaplar (@thm:shrp-sharp-sat). İspatlayıcı bir $c$ sayısı gönderir ve $\langle \varphi_w, c \rangle$'yi @thm:ipsp-sharp-sat protokolüyle ispatlar. Bu ispatı aynı $c$ için yeni paralarla $\lceil \log 3t \rceil$ kez tekrarlarlar. İspatlayıcı $M$'yi, $x$'i ve kendi önceki sayılarını bilir, dolayısıyla $w$'yi ve konuşmadaki yeri bilir. Bir çalıştırma başarısız olursa doğrulayıcı reddeder. Aksi hâlde $c$'yi cevap olarak $M$'ye verir ve devam eder. Sonunda $M$ kabul ederse kabul eder.

Dürüst ispatlayıcı $x \in A$ için doğrulayıcıyı her zaman ikna eder. $x \notin A$ olsun. Kabul edilen her $c$ sayısı doğruysa $M$ gerçek cevapları alır ve reddeder. Her soru için, önceden ne olmuş olursa olsun, yanlış bir $c$ en çok $3^{-\lceil \log 3t \rceil} \leq \frac{1}{3t}$ olasılıkla kabul edilir. Demek ki en az bir soruda yanlış bir sayının kabul edilmesinin olasılığı en çok $\frac13$'tür.

@thm:shrp-toda gereğince $\mathrm{PH} \subseteq \mathrm{P}^{\mathrm{\#P}}$ olur; ayrıca $\mathrm{coNP} \subseteq \mathrm{PH}$'dir.
:::

$\mathrm{coNP}$ için Toda teoremine ihtiyaç yoktur: bir formül, ancak ve ancak sayımı $0$ ise sağlanabilir değildir. Bu kısmın adımları bu hâlleriyle görelileşmez. Doğrulayıcının $\hat\varphi$'nin $\{0, 1\}^n$ dışındaki bir noktadaki değerine ihtiyacı vardır, oysa bir kâhin yalnızca kelimeler hakkındaki soruları cevaplar.

::: check chk:ipsp-sum-check
1. @ex:ipsp-sum içinde $5$ iddiasında bulunan yalancı, $101$ modülüne göre $\frac52 = 53$ sabit polinomunu gönderiyor. Bu, gerçek polinomla kaç noktada aynı değeri alır?
2. Doğrulayıcı neden her mesajdaki katsayıların sayısını denetlemek zorundadır?
3. Bir ispatlayıcı, üç değişkenli bir $\varphi$'yi sağlayan $4 + 101$ atama olduğunu iddia ediyor. @thm:ipsp-sharp-sat içindeki hangi adım bunu reddeder?
:::

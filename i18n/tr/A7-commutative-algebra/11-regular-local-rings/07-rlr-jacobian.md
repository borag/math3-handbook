---
title: "Jacobi ölçütü"
label: sec:rlr-jacobian
source: content/A7-commutative-algebra/11-regular-local-rings/07-rlr-jacobian.md
source_hash: "17d8a2e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Noktayı orijine taşımak

@lem:rlr-linear, orijindeki gömme boyutunu doğrusal kısımlardan okur. Başka bir noktada doğrusal kısım türevlerden gelir. $P = k[x_1, \dots, x_n]$ olsun. $\partial f/\partial x_j$ kısmi türevi, $f$'nin, öteki değişkenlere göre polinomların halkası üzerinde $x_j$'nin bir polinomu olarak [[formal-derivative|formal türevidir]]. A5, @prop:sepn-derivative-rules önermesindeki gibi, her karakteristikte toplam ve çarpım kurallarına uyar.

$f_1, \dots, f_m \in P$ ve $a \in k^n$ için $J(a)$, $i$ satırı ve $j$ sütunundaki elemanı $(\partial f_i/\partial x_j)(a)$ olan, $k$ üzerinde $m \times n$ matris olsun. Bu, $f_1, \dots, f_m$'nin $a$'daki Jacobi matrisidir.

::: lemma lem:rlr-rank (Türevlerden gömme boyutu)
$k$ herhangi bir cisim, $I = (f_1, \dots, f_m)$, $P$'nin bir ideali ve $a \in k^n$, $f_i$'lerin bir ortak sıfırı olsun. $\mathfrak{m}_a = (x_1 - a_1, \dots, x_n - a_n)$ ve $A = (P/I)_{\mathfrak{m}_a}$ olsun. O zaman şu geçerlidir:
$$ \operatorname{edim} A = n - \operatorname{rank} J(a) . $$ {#eq:rlr-rank}
:::

::: proof
$y_j = x_j - a_j$ koyun. Her $f \in P$ için şunu iddia ediyoruz:
$$ f = f(a) + \sum_{j=1}^n \frac{\partial f}{\partial x_j}(a)\, y_j + (\text{derecesi en az } 2 \text{ olan terimler, değişkenler: } y_j) . $$ {#eq:rlr-taylor}
Bu, sabitler ve $x_j$'ler için geçerlidir. $f$ ve $g$ için geçerliyse $f + g$ için ve çarpım kuralı gereğince $fg$ için de geçerlidir. Demek ki bütün polinomlar için geçerlidir. $x_j$'den $y_j$'ye değişken değiştirme $a$'yı orijine taşır ve $f_i$'nin doğrusal kısmı $J(a)$'nın $i$ satırıdır. Şimdi @lem:rlr-linear uygulayın.
:::

::: lean lem:rlr-rank
:::

Lemma her ideale izin verir, ama koordinatları $k$ içinde olan bir noktaya ihtiyaç duyar. Karşılaştırmanın bir tarafını betimler. Öbür taraf $A$'nın boyutudur.

## Ölçüt

$k$ cebirsel kapalı ve $X \subseteq k^n$, koordinat halkası $k[X] = P/I(X)$ olan indirgenemez bir afin varyete, $d = \dim k[X]$ olsun. $X$'in $a \in X$ noktasındaki yerel halkası, $k[X]$'in, $a$'da sıfır olan fonksiyonların $\mathfrak{m}_a$ maksimal idealindeki yerelleştirmesidir. Bu halka düzenli ise $X$, $a$'da düzenlidir, değilse $X$, $a$'da tekildir deriz.

::: theorem thm:rlr-jacobian (Jacobi ölçütü)
$k$ cebirsel kapalı bir cisim ve $X \subseteq k^n$, boyutu $d$ olan indirgenemez bir afin varyete olsun. $f_1, \dots, f_m$, $I(X)$ idealini üretsin. O zaman her $a \in X$ için
$$ \operatorname{rank} J(a) \le n - d , $$
olur ve $X$, $a$'da ancak ve ancak $\operatorname{rank} J(a) = n - d$ ise düzenlidir.
:::

::: proof
$A$, $X$'in $a$'daki yerel halkası olsun. $I(X)$ ideali asaldır (@prop:nlst-varieties), dolayısıyla $k[X]$ bir afin bölgedir. @thm:nlst-dimension gereğince $k[X]$ içindeki asalların her maksimal zincirinin uzunluğu $d$'dir. $\mathfrak{m}_a$'da biten ve inceltilemeyen bir zincir maksimaldir, çünkü $0$'da başlar ve $\mathfrak{m}_a$ bir maksimal idealdir. Demek ki $\dim A = d$ olur. @lem:rlr-rank gereğince $\operatorname{edim} A = n - \operatorname{rank} J(a)$'dır. Şimdi $d \le \operatorname{edim} A$ birinci iddiadır ve eşitlik düzenliliktir.
:::

::: lean thm:rlr-jacobian
:::

Buna **Jacobi ölçütü** (Jacobian criterion) denir. $f_i$'ler üzerindeki varsayım kaldırılamaz: $I(X)$ idealinin tamamını üretmeleri gerekir ve sıfır kümesi $X$ olan polinomlar yetmez. $k^1$ içinde $x^2 = 0$ denkleminin sıfır kümesi, boyutu $0$ olan $X = \{0\}$'dır. $2x$ türevi $0$'da sıfırdır, dolayısıyla rank $n - d = 1$ değil, $0$'dır. Ama $I(X) = (x)$'tir ve $x$'in türevi $1$'dir. $x^2$ denklemi, düzenli olmayan $k[x]/(x^2)$ halkasını betimler. Sıfır kümesi $X$ olan $f_i$ polinomlarının $a$'daki rankı $n - d$ ise $X$ yine de $a$'da düzenlidir. Onları $I(X)$'in üreteçlerine eklemek rankı düşürmez. Yalnızca karşıtı geçersizdir.

İndirgenebilir bir $X$ varyetesi için boyut noktaya bağlıdır. $f_1, \dots, f_m$, $I(X)$'i üretsin ve $A$, $X$'in $a$'daki yerel halkası olsun. $A$'nın minimal asalları $X$'in $a$'dan geçen bileşenlerine aittir, dolayısıyla $\dim A$, böyle bileşenlerin boyutlarının en büyüğüdür. @lem:rlr-rank gereğince $A$ ancak ve ancak $\operatorname{rank} J(a) = n - \dim A$ ise düzenlidir. Örneğin $X$, $z = 0$ düzlemi ile $z$-ekseninin birleşimi olsun; $I(X) = (z) \cap (x, y) = (xz, yz)$'dir. $J$'nin satırları $(z, 0, x)$ ve $(0, z, y)$'dir. Rank $(0, 0, 1)$'de $2 = 3 - 1$, $(1, 0, 0)$'da $1 = 3 - 2$'dir, dolayısıyla $X$ iki noktada da düzenlidir. Orijinde rank $0$'dır, $3 - 2$'den küçüktür ve $X$ orada tekildir.

::: example ex:rlr-cone (Koninin tepe noktası)
$xz - y^2$ polinomu indirgenemezdir: $x$'e göre derecesi $1$'dir ve $z$ ile $-y^2$ katsayılarının ortak çarpanı yoktur. Demek ki $X \subset k^3$ konisinin idealini üretir ve $n - d = 1$'dir. Matris şudur:
$$ J = \begin{pmatrix} z & -2y & x \end{pmatrix} . $$
Rankı ancak ve ancak $x = z = 0$ ve $2y = 0$ ise $0$'dır. Koni üzerinde $x = 0$, $y = 0$ olmasını zorunlu kılar. Demek ki her karakteristikte orijin biricik tekil noktadır. @fig:rlr-cone bunu gösterir.
:::

::: figure fig:rlr-cone {fig=a7-rlr-cone width=0.5}
$xz = y^2$ konisi ve üzerinde, tepe noktasından geçen, $(x, y, z)$ koordinatlarında yönleri $(1, 0, 0)$, $(0, 0, 1)$ ve $(1, 1, 1)$ olan üç doğru. Bu yönler doğrusal bağımsızdır, dolayısıyla hiçbir düzlem üçünü birden içermez. Bu, tepe noktasındaki $3$ gömme boyutuyla uyumludur.
:::

::: example ex:rlr-twisted-cubic (Burulmuş kübik)
$X = \{(t, t^2, t^3)\} \subset k^3$ olsun. $x \mapsto t$, $y \mapsto t^2$ ve $z \mapsto t^3$ olan $k[x, y, z] \to k[t]$ dönüşümünün çekirdeği $(y - x^2, z - x^3)$'tür. Demek ki bu, $I(X)$'tir ve $d = 1$'dir. Matris şudur:
$$ J(a) = \begin{pmatrix} -2t & 1 & 0 \\ -3t^2 & 0 & 1 \end{pmatrix} . $$
Son iki sütun her noktada $2 = n - d$ rankını verir, dolayısıyla $X$ her yerde düzenlidir (@fig:rlr-jacobian).
:::

::: figure fig:rlr-jacobian {fig=a7-rlr-jacobian width=0.62}
$t = -1$, $0$ ve $1$'de burulmuş kübik. Her noktadaki iki ok Jacobi matrisinin satırlarıdır, yani $y - x^2$'nin (koyu) ve $z - x^3$'ün (gri), uzayda aynı uzunluğa ölçeklenmiş gradyanlarıdır. Bunlar doğrusal bağımsızdır ve eğri, ikisine de dik olan biricik yönde ilerler.
:::

::: algorithm alg:rlr-jacobian (Jacobi matrisinin rankı)
Girdi: $\mathbb{Q}$ üzerinde $n$ değişkenli $f_1, \dots, f_m$ polinomları ve bir $a \in \mathbb{Q}^n$ ortak sıfırı. Çıktı: $\operatorname{rank} J(a)$. $a$'daki gömme boyutu, $n$ eksi bu ranktır. @alg:rlr-edim algoritmasındaki gibi, program tam sayı katsayılar alır.

```go file=examples/A7/regular/regular.go region=jacobian
m := make([][]*big.Rat, len(fs))
for i, f := range fs {
    m[i] = make([]*big.Rat, len(a))
    for j := range a {
        m[i][j] = Eval(Partial(f, j), a) // the entry df_i/dx_j at a
    }
}
return Rank(m) // by exact Gaussian elimination
```
:::

Testler burulmuş kübik üzerinde, denedikleri her $(t, t^2, t^3)$ noktasında $2$ rankını, koni üzerinde ise yalnızca tepe noktasında $0$ rankını bulur.

## Tekil noktalar kümesi

::: corollary cor:rlr-singular-locus (Tekil noktalar kapalı bir küme oluşturur)
$X \subseteq k^n$, @thm:rlr-jacobian teoremindeki gibi olsun. $X$'in tekil olduğu noktalar $X$'in kapalı bir alt kümesini oluşturur. Bu, $f_1, \dots, f_m$'nin ve $(\partial f_i/\partial x_j)$ matrisinin büyüklüğü $n - d$ olan bütün minörlerinin sıfır kümesidir. Bunlar, matrisin $n - d$ satırlı ve $n - d$ sütunlu alt matrislerinin determinantlarıdır.
:::

::: proof
@thm:rlr-jacobian gereğince $X$, $a$'da ancak ve ancak $\operatorname{rank} J(a) < n - d$ ise tekildir. Satır rankı ile sütun rankı çakıştığından (A1, @thm:row-rank-column-rank), bir cisim üzerindeki bir matrisin rankı ancak ve ancak uygun seçilen $r$ satırı ile $r$ sütunu tersinir bir matris oluşturuyorsa en az $r$'dir. Demek ki koşul, büyüklüğü $n - d$ olan bütün minörlerin $a$'da sıfır olduğunu söyler. $X = k^n$ için $n - d$ sayısı $0$'dır. Boş minör $1$'dir, dolayısıyla tekil nokta yoktur.
:::

::: lean cor:rlr-singular-locus
:::

::: example ex:rlr-umbrella (Tekil noktalardan oluşan bir doğru)
$x^2 - y^2z$ polinomu indirgenemezdir: $z$'ye göre derecesi $1$'dir ve $x^2$ ile $y^2$'nin ortak çarpanı yoktur. $x^2 = y^2z$ yüzeyi için $J = (2x, -2yz, -y^2)$ elde ederiz. Bu satır sıfırsa $y = 0$'dır ve denklem $x = 0$ verir. Tersine, satır her $(0, 0, z)$ noktasında sıfırdır. Demek ki tekil noktalar kümesi, her karakteristikte, $z$-eksenidir (@fig:rlr-singular-locus).
:::

::: figure fig:rlr-singular-locus {fig=a7-rlr-singular-locus width=0.55}
$x^2 = y^2z$ gerçek yüzeyi. $z > 0$ için $x = \pm y\sqrt z$ yaprakları $z$-ekseni boyunca kesişir, $z < 0$ için ise geriye yalnızca eksen kalır. Eksenin bütün noktaları tekildir. Eksenin noktalı çizilen kısmı bir yaprağın arkasındadır.
:::

Bir varyetenin bütün noktaları tekil olabilir mi? İndirgenemez bir hiperyüzeyin her zaman düzenli bir noktası vardır (@exr:rlr-hypersurface). G7, her indirgenemez varyetenin böyle bir noktası olduğunu ispatlar.

Cebirsel kapalı olmayan bir cisim üzerinde @lem:rlr-rank, koordinatları $k$ içinde olan noktalarda yine işler. Kalan sınıfı cismi $\kappa$ ve yerel halkası $A$ olan başka bir maksimal idealde, türevlerin $\kappa$ içindeki sınıflarını alın. $n - \dim A$ rankı hâlâ yeterlidir, ama $\kappa$, $k$ üzerinde ayrılamaz olduğunda gerekli olmayabilir. @exr:rlr-zariski birinci iddiayı ispatlar ve bütün türevlerin sıfır olduğu düzenli bir yerel halka verir.

::: check chk:rlr-jacobian
1. Karakteristiği $2$ olan cebirsel kapalı bir cisim üzerinde $xy = z^2$'nin tekil noktalarını bulun.
2. $x^2 + y^2 - 1$ için $J$'yi hesaplayın. Hangi karakteristikte rank, sıfır kümesinin her noktasında $0$'dır ve bu neden @thm:rlr-jacobian ile çelişmez?
3. $k^3$ içindeki $X$ eğrisinin boyutu $1$'dir ve $I(X)$ üç üretece ihtiyaç duyar. @thm:rlr-jacobian, $J(a)$ için hangi ranklara izin verir?
:::

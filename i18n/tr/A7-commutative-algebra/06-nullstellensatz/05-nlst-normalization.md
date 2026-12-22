---
title: "Noether normalleştirmesi"
source: content/A7-commutative-algebra/06-nullstellensatz/05-nlst-normalization.md
source_hash: "c2d7c70c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, sıfırdan farklı her afin cebirin bir polinom halkası üzerinde sonlu olduğunu gösterir.

## Bazı izdüşümler neden başarısız olur

$k$ cebirsel kapalı olsun ve $x$-ekseni üzerindeki iki eğriye bakın.

$y^2 = x^3$ sivri noktalı eğrisinin halkası $A = k[x, y]/(y^2 - x^3)$'tür. Denklem $y$'ye göre moniktir, dolayısıyla her polinom $p(x) + q(x)y$ biçimine indirgenebilir ve $A$, $1, y$ tabanıyla $k[x]$ üzerinde sonludur. $(x, y) \mapsto x$ izdüşümü eğriyi doğrunun üzerine gönderir. $x = 0$ üzerinde tek bir nokta, $k$'nin karakteristiği $2$ değilse her $x \neq 0$ üzerinde iki nokta vardır (@fig:nlst-normalization).

::: figure fig:nlst-normalization {fig=a7-nlst-normalization width=0.6}
$y^2 = x^3$ sivri noktalı eğrisinin, $x$-eksenine izdüşürülen gerçek noktaları. Her $x > 0$ üzerinde iki gerçek nokta, $x = 0$ üzerinde ise tek bir nokta vardır. $x < 0$ için $x$ üzerindeki iki nokta gerçek değildir, bu yüzden resimde yoktur.
:::

$xy = 1$ hiperbolü başka türlü davranır. Burada $A = k[x, 1/x]$'tir ve $1/x$, tam kapalı $k[x]$ halkası üzerinde tam değildir (@prop:intx-ufd-normal). Demek ki $A$, $k[x]$ üzerinde sonlu değildir ve $x = 0$ üzerinde nokta yoktur. Şimdi $u = x - y$ ile izdüşürün. $x = y + u$ ile denklem şu hâli alır:
$$ y^2 + uy - 1 = 0 , $$ {#eq:nlst-hyperbola}
bu ise $y$'ye göre moniktir. Demek ki $A = k[u, y]$, $1, y$ tabanıyla $k[u]$ üzerinde sonludur ve $u$'nun her değeri üzerinde bir nokta vardır (@fig:nlst-bad-projection).

::: figure fig:nlst-bad-projection {fig=a7-nlst-bad-projection width=0.95}
$xy = 1$ hiperbolünün, gerçek noktalarıyla çizilen iki izdüşümü. Solda hiperbol, düşey doğrular boyunca $x$-eksenine izdüşürülür ve $x = 0$ üzerinde hiçbir nokta bulunmaz. Sağda aynı eğri, denkleminin $y^2 + uy - 1 = 0$ olduğu $u = x - y$ ve $y$ koordinatlarında çizilir. Şimdi her gerçek $u$ üzerinde tam olarak iki gerçek nokta bulunur.
:::

Değişken değiştirme polinomu $y$'ye göre monik yaptı. Bu her zaman yapılabilir.

::: lemma lem:nlst-monic (Bir polinomu monik yapmak)
$f \in P = k[x_1, \dots, x_n]$, toplam derecesi $e$ olan sıfırdan farklı bir polinom olsun.

1. $k$ sonsuz ise öyle $c_1, \dots, c_{n-1} \in k$ vardır ki $i < n$ için $x_i \mapsto x_i + c_i x_n$ ve $x_n \mapsto x_n$ yerine koyması, $f$'yi, bir $c \in k$, $c \neq 0$ sabitiyle $c\,x_n^e + (\text{derecesi daha düşük terimler, değişken: } x_n)$ biçimine dönüştürür.
2. Herhangi bir $k$ cismi için $r$, $f$'deki her üsten büyük bir tam sayı olsun. $i < n$ için $x_i \mapsto x_i + x_n^{r^i}$ ve $x_n \mapsto x_n$ yerine koyması, $f$'yi, bir $s \geq 0$ ve bir $c \in k$, $c \neq 0$ sabiti için $c\,x_n^s + (\text{derecesi daha düşük terimler, değişken: } x_n)$ biçimine dönüştürür.
:::

::: proof
1. $f_e$, $f$'nin toplam derecesi $e$ olan terimlerinin toplamı olsun. Yerine koymadan sonra toplam derece hâlâ en çok $e$'dir. $x_n^e$'nin katsayısı yalnızca $f_e$'den gelir ve $f_e(c_1, \dots, c_{n-1}, 1)$'dir. $f_e(x_1, \dots, x_{n-1}, 1)$ polinomu sıfır değildir, çünkü derecesi $e$ olan farklı tek terimliler $x_n$ yerine $1$ konduğunda farklı kalır. Sonsuz bir cisim üzerinde sıfırdan farklı bir polinomun sıfırdan farklı bir değeri vardır. Bu, değişken sayısı üzerinden tümevarımla çıkar, çünkü bir tamlık bölgesi üzerinde sıfırdan farklı, tek değişkenli bir polinomun sonlu sayıda kökü vardır (A4, @thm:pring-roots). Demek ki $c_i$'leri $c = f_e(c_1, \dots, c_{n-1}, 1) \neq 0$ olacak biçimde seçebiliriz.
2. Bir $x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ tek terimlisi, $x_n$'ye göre monik olan bir polinoma dönüşür; bunun derecesi şudur:
$$ \alpha_n + \alpha_1 r + \alpha_2 r^2 + \dots + \alpha_{n-1} r^{n-1} . $$
$0 \leq \alpha_i < r$ olduğundan $\alpha_n, \alpha_1, \dots, \alpha_{n-1}$ üsleri bu sayının $r$ tabanındaki basamaklarıdır. Demek ki $f$'nin farklı tek terimlileri farklı dereceler verir. En büyük $s$ derecesi yalnızca bir tek terimli için ortaya çıkar ve bu tek terimlinin $f$'deki katsayısı $c$ sabitidir.
:::

::: lean lem:nlst-monic
:::

::: algorithm alg:nlst-normalize ($f$'yi $x_n$'ye göre monik yapan doğrusal bir değişken değiştirme)
Girdi: $n \leq 4$ olmak üzere, toplam derecesi $e$ olan sıfırdan farklı bir $f \in \mathbb{Q}[x_1, \dots, x_n]$. Çıktı: $c_1, \dots, c_{n-1}$ tam sayıları ve $x_i \mapsto x_i + c_i x_n$ yerine koymasının $f$'den oluşturduğu, $x_n^e$'nin katsayısı sabit olan $g$ polinomu.

```go file=examples/A7/nullstellensatz/nullstellensatz.go region=normalize
e := f.Degree()
c := make([]int64, n-1)
for {
    g := f.Substitute(c)          // x_i -> x_i + c_i x_n for i < n
    if g.Lead(n, e).Sign() != 0 { // the coefficient of x_n^e, equal to f_e(c, 1)
        return c, g
    }
    next(c, int64(e)) // the next vector with entries 0, 1, ..., e
}
```
:::

$0, 1, \dots, e$ değerleri yeterlidir, çünkü $f_e(x_1, \dots, x_{n-1}, 1)$'in her değişkene göre derecesi en çok $e$'dir. Lemmanın 1. maddesindeki gibi, bunların bir seçimi sıfırdan farklı bir değer verir. $xy - 1$ için `examples/A7/nullstellensatz` içindeki testler $c_1 = 1$'i bulur. $x \mapsto x + y$ yerine koyması $y^2 + xy - 1$'i verir; bu, $u$ yerine $x$ ile @eq:nlst-hyperbola denklemidir.

## Teorem

**Noether normalleştirmesi** (Noether normalization), geriye hiçbir bağıntı kalmayana kadar bu değişken değiştirmeyi yineler.

::: theorem thm:nlst-noether-normalization (Noether normalleştirmesi)
$k$ sonsuz bir cisim ve $A = k[a_1, \dots, a_n]$, $A \neq 0$ olan bir afin cebir olsun. $k$ üzerinde cebirsel bağımsız olan ve $A$'nın $k[y_1, \dots, y_d]$ polinom halkası üzerinde sonlu bir cebir olmasını sağlayan, $0 \leq d \leq n$ olmak üzere $y_1, \dots, y_d \in A$ elemanları vardır. $y_j$'ler, $a_1, \dots, a_n$'nin $k$ katsayılı doğrusal bileşimleri olarak seçilebilir.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 0$ için $A = k$ ve $d = 0$ olur. $n \geq 1$ olsun. $a_1, \dots, a_n$ cebirsel bağımsız ise $y_i = a_i$ ve $d = n$ alın. Aksi hâlde $f(a_1, \dots, a_n) = 0$ olan, sıfırdan farklı bir $f \in k[x_1, \dots, x_n]$ vardır. $A \neq 0$ olduğundan $f$ sabit değildir. $e \geq 1$ onun toplam derecesi olsun. $c_1, \dots, c_{n-1}$'i @lem:nlst-monic lemmasının 1. maddesiyle seçin ve şunları yazın:
$$ b_i = a_i - c_i a_n \quad (i < n) , \qquad A' = k[b_1, \dots, b_{n-1}] . $$
O zaman $a_i = b_i + c_i a_n$'dir, dolayısıyla
$$ 0 = f(b_1 + c_1 a_n, \dots, b_{n-1} + c_{n-1} a_n, a_n) = c\,a_n^e + (\text{derecesi daha düşük terimler, değişken: } a_n) , $$
olur; katsayılar $A'$ içindedir. $c$'ye bölmek, $a_n$'nin $A'$ üzerinde tam olduğunu gösterir. Demek ki $A = A'[a_n]$, $A'$ üzerinde sonlu bir cebirdir. Tümevarım gereğince $A'$, $d \leq n - 1$ olmak üzere bir $k[y_1, \dots, y_d]$ polinom halkası üzerinde sonludur; burada $y_j$'ler $b_i$'lerin, dolayısıyla $a_i$'lerin doğrusal bileşimleridir. Sonlu bir cebir üzerinde sonlu olan bir cebir sonludur, dolayısıyla $A$, $k[y_1, \dots, y_d]$ üzerinde sonludur.
:::

::: lean thm:nlst-noether-normalization
:::

::: proposition prop:nlst-finite-field-normalization (Herhangi bir cisim üzerinde normalleştirme)
$k$ herhangi bir cisim ve $A = k[a_1, \dots, a_n]$, $A \neq 0$ olan bir afin cebir olsun. $k$ üzerinde cebirsel bağımsız olan ve $A$'nın $k[y_1, \dots, y_d]$ üzerinde sonlu bir cebir olmasını sağlayan, $0 \leq d \leq n$ olmak üzere $y_1, \dots, y_d \in A$ vardır.
:::

::: proof
Teoremin ispatını @lem:nlst-monic lemmasının 2. maddesiyle yineleyin. Tümevarım adımında $i < n$ için $b_i = a_i - a_n^{r^i}$ koyun. $f(a_1, \dots, a_n) = 0$ bağıntısı, $a_n$ için, katsayıları $A' = k[b_1, \dots, b_{n-1}]$ içinde ve baş katsayısı sıfırdan farklı bir $c$ sabiti olan bir denkleme dönüşür. $A$ içinde $c \neq 0$ olduğundan bu denklemin $a_n$'e göre $s$ derecesi pozitiftir. Gerisi değişmez; yalnızca $y_j$'ler $a_i$'lerin polinomlarıdır ve doğrusal olmayabilir.
:::

::: lean prop:nlst-finite-field-normalization
:::

::: example ex:nlst-f2 ($\mathbb{F}_2$ üzerinde doğrusal normalleştirme yok)
$A = \mathbb{F}_2[x, y]/(xy(x + y))$, orijinden geçen üç doğrunun halkası olsun. $A$'nın, $y_j$'ler $x$ ile $y$'nin cebirsel bağımsız doğrusal bileşimleri olmak üzere $\mathbb{F}_2[y_1, \dots, y_d]$ üzerinde sonlu olduğunu varsayalım. O zaman $d \neq 0$'dır, çünkü $A$ sonlu bir küme değildir. $d \neq 2$'dir, çünkü öyle olsaydı $x$ ve $y$, $A$ içinde cebirsel bağımsız olurdu. Demek ki $d = 1$'dir ve $y_1$; $x$, $y$, $x + y$'den biridir. Bu üçü, $\mathbb{F}_2$ üzerindeki sıfırdan farklı doğrusal bileşimlerin tümüdür. $y_1$, $xy(x + y)$'yi böldüğünden $A/(y_1)$ halkası $\mathbb{F}_2[x, y]/(y_1)$'dir, yani tek değişkenli bir polinom halkasıdır. Ama $A/(y_1)$, $\mathbb{F}_2[y_1]/(y_1) = \mathbb{F}_2$ üzerinde sonlu bir cebirdir; bu bir çelişkidir. Önerme, örneğin $y_1 = x + y^3$ ile bir normalleştirme bulur. Burada $r = 3$, $x^2 y + x y^2$'nin her üssünden büyüktür ve $\mathbb{F}_2[x, y] = \mathbb{F}_2[y_1, y]$'dir.
:::

## Geometrik anlamı

::: proposition prop:nlst-projection (Sonlu izdüşümler)
$k$ cebirsel kapalı bir cisim ve $X \subseteq k^n$ boş olmayan bir afin varyete olsun. $x_1, \dots, x_n$'nin öyle $\ell_1, \dots, \ell_d$ doğrusal formları vardır ki
$$ \pi : X \to k^d , \qquad \pi(a) = (\ell_1(a), \dots, \ell_d(a)) $$
dönüşümü örtendir ve $k^d$'nin her noktasının ters görüntüsünde yalnızca sonlu sayıda nokta vardır.
:::

::: proof
$k$ cismi sonsuzdur (sonlu olsaydı $1 + \prod_{c \in k}(x - c)$'nin $k$ içinde kökü olmazdı; bu, A5, @def:aclo-closed ile çelişir). @thm:nlst-noether-normalization gereğince $A = k[X]$, $y_j$ bir $\ell_j$ doğrusal formunun sınıfı olmak üzere bir $P' = k[y_1, \dots, y_d]$ polinom halkası üzerinde sonludur. $b \in k^d$ olsun ve $\mathfrak{n}_b \subseteq P'$ onun maksimal ideali olsun. $a \in X$ noktaları $A$'nın maksimal idealleridir ve $a$'nın maksimal idealinin $P'$ ile kesişimi, $\pi(a)$'da sıfır olan polinomlardan oluşur. Demek ki $b$ üzerindeki noktalar, $A$'nın $\mathfrak{n}_b$'nin üstünde bulunan maksimal idealleridir. @thm:intx-lying-over gereğince $A$'nın $\mathfrak{n}_b$'nin üstünde bir asalı vardır ve bu asal @prop:intx-field gereğince maksimaldir. Demek ki $\pi$ örtendir. $\mathfrak{n}_b$'nin üstündeki maksimal idealler, $A/\mathfrak{n}_b A$'nın maksimal idealleridir. Bu, $P'/\mathfrak{n}_b = k$ üzerinde sonlu bir cebirdir, dolayısıyla @prop:nart-finite-algebra gereğince sonlu sayıda maksimal ideali vardır.
:::

::: lean prop:nlst-projection
:::

::: check chk:nlst-normalization
1. $k[x, y]/(y^2 - x^3)$, $k[y]$ üzerinde sonlu mudur? Sonluysa bir taban verin.
2. $x^2 y + x y^2 + 1$'i $\mathbb{Q}$ üzerinde $y$'ye göre monik yapan doğrusal bir değişken değiştirme bulun.
3. $k[x, y]/(x^2 - x)$'in bir Noether normalleştirmesini bulun. $k^d$'nin her noktasının üzerinde kaç nokta bulunur?
:::

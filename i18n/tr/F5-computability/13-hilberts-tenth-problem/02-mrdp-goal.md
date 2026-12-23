---
title: Hedef
source: content/F5-computability/13-hilberts-tenth-problem/02-mrdp-goal.md
source_hash: "863d8b17"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ana teoremin bir yönü kolaydır: bir polinom denklemi taranabilir. Bu kısım bunu ispatlar, karşıt yönü ifade eder ve karşıt yönün ispatını değerli kılan sonuçları çıkarır.

## Diofant kümeleri h.s. kümelerdir

::: theorem thm:mrdp-ce (Diofant kümeleri h.s. kümelerdir) {lean="none: Mathlib has no proof that Diophantine sets are computably enumerable"}
Her Diofant kümesi $S \subseteq \mathbb{N}^n$ h.s. kümedir.
:::

::: proof
$p(a, x) = 0$ denklemi $S$'yi tanımlasın. $p(a, x) = 0$ bağıntısı karar verilebilirdir: $p$'yi hesaplayın. Bu durumda $S$, karar verilebilir bir bağıntının izdüşümüdür ve @prop:cenum-projection gereğince h.s. kümedir. Bunun için eşleme fonksiyonu kullanılır (@alg:rgm-pair).
:::

Bir program $S$'yi doğrudan, büyüyen kutularda arama yaparak listeleyebilir.

::: algorithm alg:mrdp-search (Bir Diofant kümesini listelemek)
Girdi: bir $p(a, x_1, \dots, x_k)$ polinomu ve bir $H$ sınırı.

1. $h = 0, 1, \dots, H$ için: $\max(a, x_1, \dots, x_k) = h$ olan her $(a, x)$ demeti için, $p(a, x) = 0$ ise ve $a$ henüz listelenmemişse $a$'yı listeleyin.
:::

```go file=examples/F5/dioph/search.go region=search
for h := 0; h <= H; h++ {
    forTuples(v, h, 0, false, func() { // max(a, x) = h
        if !seen[v[0]] && e.Zero(v[0], v[1:]) {
            seen[v[0]] = true
            out = append(out, v[0])
        }
    })
}
```

$H$, $p(a, x) = 0$ denkleminin bir $x$ çözümü için $\max(a, x_1, \dots, x_k)$ değerine ulaştığında her $a \in S$ listelenir. Bu yüzden sınır konmazsa arama $S$'yi listeler. Test, `Search` fonksiyonunu $H = 30$ ile @sec:mrdp-problem kısmındaki bileşik sayıların ve tam kare olmayanların denklemleri üzerinde çalıştırır ve $30$'a kadar $19$ bileşik sayıyı ve $25$ tam kare olmayan sayıyı bulur.

## MRDP teoremi

::: theorem thm:mrdp-mrdp (Matiyasevich, Robinson, Davis, Putnam) {lean="none: the proof needs the arithmetization of runs and the bounded quantifier theorem, which this library has not stated yet"}
Bir $S \subseteq \mathbb{N}^n$ kümesi ancak ve ancak h.s. ise Diofant kümesidir.
:::

Buna **MRDP teoremi** (MRDP theorem) denir. Bir yönü @thm:mrdp-ce ile verilmiştir, diğer yönü @sec:mrdp-theorem kısmında ispatlanır. @thm:ginc-ce-sigma-one bununla güçlenir: bir h.s. küme, hiç sınırlı niceleyici içermeyen bir polinom denklemiyle tanımlanır. Şimdi dört sonuç çıkaracağız.

::: theorem thm:mrdp-tenth (Hilbert'in onuncu problemi çözülemezdir) {lean="none: the proof needs the theorem of Matiyasevich, Robinson, Davis and Putnam, which this library has not stated yet"}
Tam sayı katsayılı bir $p(x_1, \dots, x_k)$ polinomu için $p = 0$ denkleminin $\mathbb{N}^k$ içinde çözümü olup olmadığına karar veren hiçbir algoritma yoktur. Denklemin $\mathbb{Z}^k$ içinde çözümü olup olmadığına karar veren bir algoritma da yoktur.
:::

::: proof
$K$ h.s. kümedir (@prop:cenum-k-ce), dolayısıyla @thm:mrdp-mrdp gereğince şu koşulu sağlayan bir $p(a, x)$ vardır: ancak ve ancak $p(e, x) = 0$ denkleminin $\mathbb{N}$ içinde çözümü varsa $e \in K$ olur. Hilbert'in problemi için $\mathbb{N}$ üzerinde bir yöntem, $p(e, x)$ üzerine uygulandığında $K$'ya karar verirdi. Bu, @thm:halt-halting ile çelişir. @sec:mrdp-problem kısmındaki indirgemeler bu sonucu $\mathbb{Z}$'ye taşır.
:::

İspat daha fazlasını verir: $e$ verildiğinde $p(e, x) = 0$ denkleminin çözülebilir olup olmadığına hiçbir algoritmanın karar veremediği tek bir $p(e, x)$ polinomu vardır.

$\{ a : U(e, a, x) = 0 \text{ olacak biçimde bir } x \text{ var} \}$ kümeleri, $e = 0, 1, 2, \dots$ için, tam olarak $\mathbb{N}$'nin Diofant alt kümeleriyse, $U(e, a, x_1, \dots, x_\nu)$ polinomuna **evrensel Diofant denklemi** (universal Diophantine equation) denir. Böyle bir denklem vardır. $\{ (e, a) : P_e \text{ programı } a \text{ girdisinde durur} \}$ bağıntısı @thm:halt-universal gereğince h.s. kümedir. Bu yüzden @thm:mrdp-mrdp gereğince bir $U(e, a, x) = 0$ ile tanımlanır ve bu bağıntının $e$ noktasındaki kesiti $W_e$'dir. Yani her $W_e$ bir Diofant kümesidir. Her Diofant kümesi @thm:mrdp-ce gereğince h.s. kümedir, dolayısıyla bir $e$ için $W_e$'dir. Matiyasevich 1975'te, çok büyük bir derece pahasına, $\nu = 9$ bilinmeyenin yettiğini gösterdi [@matiyasevich1993]. Jones bu tür denklemleri yazdı. Bunlar arasında $9$ bilinmeyenli bir denklem ve $58$ bilinmeyenli dördüncü dereceden bir denklem vardır [@jones1982].

::: proposition prop:mrdp-primes (Asal sayılar için bir polinom) {lean="none: the proof needs the Diophantine form of factorials, which this library has not stated yet"}
Tam sayı katsayılı öyle bir $q(x_1, \dots, x_k)$ polinomu vardır ki bu polinomun $\mathbb{N}^k$ üzerindeki pozitif değerleri tam olarak asal sayılardır.
:::

::: proof
Asal sayılar karar verilebilir bir küme, dolayısıyla h.s. bir küme oluşturur ve @thm:mrdp-mrdp gereğince şu koşulu sağlayan bir $p$ vardır: $a$ ancak ve ancak bir $x$ için $p(a, x) = 0$ ise asaldır. $q(a, x) = a \, (1 - p(a, x)^2)$ olsun. $p(a, x) = 0$ olduğunda $q = a$ olur ve bu bir asal sayıdır. Diğer yerlerde $p^2 \ge 1$ ve $q \le 0$ olur.
:::

Bu fikir Putnam'a aittir [@putnam1960]. Jones, Sato, Wada ve Wiens böyle bir polinomu yazdılar [@jones1976]. Bu polinomun $a, \dots, z$ olmak üzere $26$ bilinmeyeni vardır, derecesi $25$'tir ve biçimi $(k + 2)(1 - \alpha_1^2 - \cdots - \alpha_{14}^2)$ olur. Burada $\alpha_1 = 0, \dots, \alpha_{14} = 0$, @fig:mrdp-primes içindeki $14$ denklemdir. Bu denklemler, ancak ve ancak $k + 2$ asal ise diğer $25$ bilinmeyenin bazı değerleri için sağlanır.

::: figure fig:mrdp-primes {fig=f5-mrdp-primes width=1.0}
Jones, Sato, Wada ve Wiens'in $14$ denklemi. $k$ bilinmeyeni sabittir ve $k + 2$ ancak ve ancak $14$ denklemin diğer bilinmeyenlerde ortak bir çözümü varsa asaldır. Renkli gösterilen denklemler, yani $4$'ten $8$'e kadar olanlar ve $10$ numaralı denklem, @sec:mrdp-pell kısmındaki $D y^2 + 1 - x^2 = 0$ Pell biçimindedir. $12$, $13$ ve $14$ numaralı denklemler ise @prop:mrdp-congruences önermesinin 3. maddesindeki biçimde olan denkliklerdir.
:::

Son sonuç ispatlarla ilgilidir. Öyle bir $p(x_1, \dots, x_k)$ polinomu vardır ki $p = 0$ denkleminin $\mathbb{N}$ içinde çözümü yoktur, ama $\mathsf{PA}$ bunu söyleyen $\forall x \, \neg (p^+(x) = p^-(x))$ cümlesini ispatlamaz. Burada $p = p^+ - p^-$ olup katsayılar doğal sayıdır. $K$ için @thm:mrdp-tenth ispatındaki $p(e, x)$ polinomunu alın. $\mathsf{PA}$'nın $\forall x \, \neg (p^+(\bar{e}, x) = p^-(\bar{e}, x))$ cümlesini ispatladığı $e$ değerlerinin $T$ kümesi, @thm:cenum-theories gereğince h.s. kümedir. $\mathsf{PA}$, $\mathfrak{N}$ içinde doğrudur, dolayısıyla $T \subseteq \overline{K}$ olur. $\overline{K}$ h.s. olmadığı için (@prop:cenum-k-ce), $\overline{K}$ içinde olup $T$ içinde olmayan bir $e$ vardır.

Zor yönün ispatı dört adımdan oluşur (@fig:mrdp-opening). @sec:mrdp-pell kısmı $x^2 - (a^2 - 1) y^2 = 1$ denkleminin çözümlerini inceler. @sec:mrdp-exponential kısmı bu çözümleri kullanarak $m = n^k$ bağıntısının Diofant olduğunu gösterir. @sec:mrdp-bounded kısmı sınırlı evrensel niceleyicileri kaldırır, @sec:mrdp-theorem kısmı ise adımları bir araya getirir.

::: check chk:mrdp-goal
1. Bir Diofant kümesinin tümleyeni her zaman Diofant midir?
2. Putnam'ın fikrinde $q$ neden $a$ çarpanını içeriyor?
3. @thm:mrdp-tenth ispatında yalnızca $\mathbb{N}$ içindeki çözümleri ele almak neden yeterlidir?
:::

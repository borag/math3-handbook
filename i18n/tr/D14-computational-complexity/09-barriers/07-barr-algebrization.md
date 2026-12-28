---
title: Cebirselleştirme
source: content/D14-computational-complexity/09-barriers/07-barr-algebrization.md
source_hash: "dbac425a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 10'daki Shamir teoremi, $\mathrm{PSPACE}$'in etkileşimli ispatları olduğunu söyler. İspatı görelileşmez. Bir formülün yerine bir polinom koyar ve $0$ ile $1$'lerden oluşan kelimeler olmayan noktalardaki değerleri sorar. S. Aaronson ve A. Wigderson 2009'da bu yeni aracın $\mathrm{P} \neq \mathrm{NP}$ için yeterli olup olmadığını sordu [@aaronsonwigderson2009]. Test için bir makineye bir kâhinden fazlasını veririz: makine, kâhini genişleten bir polinoma da sorabilir.

## Bir kâhini genişleten polinomlar

Bütün sonlu cisimlere ihtiyacımız var. $p$ bir asal ve $\mu$, $\mathbb{F}_p$ üzerinde monik indirgenemez bir polinom olsun. $(p, \mu)$ ikilisi $K = \mathbb{F}_p[t]/(\mu)$ cisminin yerini tutar. Elemanları, $p$ modülüne göre $\deg \mu$ tane kalanın listeleridir. $\mu = t$ için bu $\mathbb{F}_p$'nin kendisidir. Her sonlu cisim böyle bir $K$'ye izomorftur. Bir kelimenin $0$ ve $1$ harfleri, $K$'nin $0$ ve $1$ elemanlarıdır.

::: definition def:barr-extension (Düşük dereceli genişletme) {lean="none: Mathlib has no oracle machines; polynomials are MvPolynomial"}
$A \subseteq \{0, 1\}^*$ olsun. $A$'nın bir $\tilde A$ [[low-degree-extension|**düşük dereceli genişletme**]]si (low-degree extension), her $n \geq 0$ ve yukarıdaki gibi her $K$ cismi için, $K$ üzerinde $n$ değişkenli ve şu koşulları sağlayan bir $\tilde A_{n, K}$ polinomu verir:

1. her değişkene göre derece en çok $2$'dir;
2. her $w \in \{0, 1\}^n$ kelimesi için $\tilde A_{n,K}(w)$ değeri, $w \in A$ ise $1$, $w \notin A$ ise $0$'dır.

$\tilde A$'ya bir *soru*, $x_i \in K$ olmak üzere, bütün kalanların ikili yazıldığı bir $\langle p, \mu, x_1, \dots, x_n \rangle$ kelimesidir. Bir makine sorarsa $\tilde A_{n,K}(x_1, \dots, x_n)$ cevabı bir adımda soru şeridindeki sorunun yerini alır. Soru olmayan bir kelime, cevap olarak boş kelimeyi alır.
:::

Aaronson ve Wigderson $2$ yerine herhangi bir sabite izin verir.

Böyle birçok genişletme vardır. Farklı $n$ ve $K$ için polinomların, kelimeler dışında birbirleriyle hiçbir ilgisi yoktur. $\mathrm{P}^{\tilde A}$, $\mathrm{NP}^{\tilde A}$ ve benzeri sınıflar bir kâhin için olduğu gibi tanımlanır. Polinom zamanda bir makine, bir $q$ polinomu için, en çok $2^{q(n)}$ elemanlı cisimler kullanabilir. Bir kelimedeki bir soru $A$ kâhinini geri verir, dolayısıyla $\mathrm{P}^A \subseteq \mathrm{P}^{\tilde A}$ ve $\mathrm{NP}^A \subseteq \mathrm{NP}^{\tilde A}$ olur.

Genişletmelerden biri en basitidir. $w \in \{0, 1\}^n$ için şunları tanımlayın:
$$ \delta_w(x) = \prod_{w_i = 1} x_i \prod_{w_i = 0} (1 - x_i) , \qquad \tilde A_{n,K}(x) = \sum_{w \in A, \, |w| = n} \delta_w(x) . $$ {#eq:barr-multilinear}
$\delta_w$ polinomu $w$'de $1$, öbür bütün kelimelerde $0$'dır. Bu polinomların hepsi *çok doğrusaldır*: her değişkene göre derece en çok $1$'dir. Çok doğrusal bir polinom, $2^n$ kelimedeki değerleriyle belirlenir. Gerçekten, değerlerin her seçimi $\delta_w$'lerin bir toplamından gelir ve çok doğrusal polinomların uzayının boyutu, farklı değişkenlerin her çarpımı için bir tane olmak üzere $2^n$'dir. Demek ki değerlere giden dönüşüm örtendir ve boyutları eşit uzaylar arasındadır, dolayısıyla birebir örtendir.

::: example ex:barr-five (Beş elemanlı cisim üzerinde iki bit)
$f$'nin dört kelimedeki değerleri $f_{00}, f_{01}, f_{10}, f_{11} \in \mathbb{F}_5$ olsun. Çok doğrusal $q$ genişletmesi şudur:
$$ q(x) = (1 - x_1)(1 - x_2) f_{00} + (1 - x_1) x_2 f_{01} + x_1 (1 - x_2) f_{10} + x_1 x_2 f_{11} . $$
$(3, 3)$'te $1 - 3 = 3$'tür ve dört ağırlığın her biri $3 \cdot 3 = 4$'tür. Demek ki $q(3, 3) = 4 \, (f_{00} + f_{01} + f_{10} + f_{11})$ olur. Bir soru, dört değerin hepsinin $5$ modülüne göre toplamını verir.
:::

Program, bir `p` asalı için böyle bir değeri hesaplar. `f` diliminde, ikili sayıların sırasıyla $2^n$ değer vardır ve `x` noktadır. Her turda bir değişken değerini alır ve listenin uzunluğu yarıya iner.

```go file=examples/D14/barriers/extension.go region=extend
// Extend returns the value at x of the multilinear polynomial over F_p with the values f on the
// words. The entry f[i] belongs to the word that writes i in binary with len(x) letters.
func Extend(p int, f, x []int) int {
    v := slices.Clone(f)
    for _, a := range x {
        h := len(v) / 2
        for i := range h {
            v[i] = (v[i] + a*(v[h+i]-v[i]+p)) % p
        }
        v = v[:h]
    }
    return v[0]
}
```

## Cebirselleşen önermeler

::: definition def:barr-algebrize (Cebirselleştirme) {lean="none: Mathlib has no classes defined by time"}
$\mathcal{C}$ ve $\mathcal{D}$, makinelerle ya da devrelerle tanımlanan iki sınıf olsun.

1. Her $A$ kümesi ve $A$'nın her $\tilde A$ düşük dereceli genişletmesi için $\mathcal{C}^A \subseteq \mathcal{D}^{\tilde A}$ ise $\mathcal{C} \subseteq \mathcal{D}$ önermesi *cebirselleşir*.
2. Her $A$ kümesi ve $A$'nın her $\tilde A$ düşük dereceli genişletmesi için $\mathcal{C}^{\tilde A} \not\subseteq \mathcal{D}^A$ ise $\mathcal{C} \not\subseteq \mathcal{D}$ önermesi *cebirselleşir*.
:::

Yalnızca bir taraf polinoma sorabilir. Bu, önermenin sağlanmasını kolaylaştıran taraftır. Bu teste [[algebrization|**cebirselleştirme**]] (algebrization) denir. $\mathcal{C} \subseteq \mathcal{D}$'nin her kâhinle geçerli olduğunu ve $\mathcal{D}^A \subseteq \mathcal{D}^{\tilde A}$ olduğunu varsayalım. O zaman $\mathcal{C}^A \subseteq \mathcal{D}^A \subseteq \mathcal{D}^{\tilde A}$ olur, dolayısıyla önerme cebirselleşir. Aynı biçimde, her kâhinle geçerli olan bir $\mathcal{C} \not\subseteq \mathcal{D}$ ayrımı, $\mathcal{C}^A \subseteq \mathcal{C}^{\tilde A}$ ise cebirselleşir. Bu yüzden yeni test daha zayıftır ve onu daha çok ispat geçer.

## İki cevap da cebirselleşmez

Baker, Gill ve Solovay ispatı, makinenin sormadığı bir kelimeyi gizler. Şimdi makine $K^n$ içinde herhangi bir yerdeki noktaları sorar ve her değer polinomun tamamına bağlıdır. Sıradaki lemma yine de bir kelime gizler. Bu bir boyut sayımıdır.

::: lemma lem:barr-hide (Bütün cisimlerden gizlenmiş bir kelime) {lean="none: linear algebra over many fields at once; the parts are in Mathlib"}
$n \geq 1$ olsun. Her $K$ cismi için $Q_K \subseteq K^n$ sonlu bir küme olsun ve bütün bu kümelerin birlikte $2^n$'den az elemanı olsun. O zaman bütün $K$'ler için aynı anda şu özelliği taşıyan ortak bir $w \in \{0, 1\}^n$ kelimesi vardır. $K$ üzerinde, her değişkene göre derecesi en çok $2$ olan bir $r_K$ polinomu $w$'de $1$, öbür bütün kelimelerde $0$ ve $Q_K$ üzerinde $0$'dır.
:::

::: proof
$K$'yi sabitleyin. Çok doğrusal polinomlar boyutu $2^n$ olan bir uzay oluşturur ve yukarıda gördüğümüz gibi, kelimelerdeki değerlerine birebir karşılık gelir. $U_K$, bunlardan $Q_K$ üzerinde $0$ olanların alt uzayı olsun. Her nokta bir doğrusal denklem verir, dolayısıyla $\dim U_K \geq 2^n - |Q_K|$ olur.

$Z_K$, $U_K$'nin *bütün* polinomlarının $0$ olduğu kelimelerin kümesi olsun. $U_K$'nin bir elemanı öbür kelimelerdeki değerleriyle belirlenir, dolayısıyla $\dim U_K \leq 2^n - |Z_K|$ olur. İkisi birlikte $|Z_K| \leq |Q_K|$ verir.

Demek ki $Z_K$ kümelerinin birlikte $2^n$'den az kelimesi vardır. Hiçbir $Z_K$ içinde olmayan bir $w$ kelimesi alın. Her $K$ için $q(w) \neq 0$ olan bir $q \in U_K$ vardır. $r_K = q(w)^{-1} \, q \, \delta_w$ olsun. İki çok doğrusal polinomun bu çarpımının her değişkene göre derecesi en çok $2$'dir. $q$ nedeniyle $Q_K$ üzerinde $0$'dır. $q(w)^{-1}$ çarpanı nedeniyle kelimelerde $\delta_w$'nin değerlerini alır.
:::

::: example ex:barr-three (Beş elemanlı cisim üzerinde üç soru)
$n = 2$ olsun ve bir makine $\mathbb{F}_5$ üzerinde $(3, 3)$, $(2, 4)$ ve $(0, 3)$ noktalarını sorsun. Şu polinom
$$ q = 1 + 2 x_1 + 3 x_2 + x_1 x_2 $$
üç noktanın hepsinde sıfırdır, çünkü değerler $25$, $25$ ve $10$'dur. $00, 01, 10, 11$ kelimelerinde $1, 4, 3, 2$ değerlerini alır. Demek ki her kelime gizlenebilir. $w = 01$ için $q(w)^{-1} = 4$'tür ve
$$ r = 4 \, q \, (1 - x_1) \, x_2 $$
polinomu $01$'de $1$, öbür üç kelimede ve üç soruda $0$'dır (@fig:barr-extension). Makine için $\{01\}$ kümesi boş küme gibi görünür.
:::

::: figure fig:barr-extension {fig=d14-barr-extension width=0.95}
İki polinomun değerleriyle $\mathbb{F}_5^2$ düzlemi. İkisi de $01$'de $1$, öbür üç kelimede $0$'dır; bu kelimeler sol alttaki çerçeveli hücrelerdir. Solda çok doğrusal $\delta_{01}$ genişletmesi. Sağda @ex:barr-three içindeki, her değişkene göre derecesi $2$ olan $r$ polinomu. Daireler üç soruyu işaretler ve orada $r$, $0$'dır.
:::

::: theorem thm:barr-algebrization (Aaronson ve Wigderson) {lean="none: Mathlib has no classes defined by time"}
1. $\mathrm{NP}^A \not\subseteq \mathrm{P}^{\tilde A}$ olan bir $A$ kümesi ve $A$'nın bir $\tilde A$ düşük dereceli genişletmesi vardır.
2. $\mathrm{NP}^{\tilde A} \subseteq \mathrm{P}^A$ olan bir $A$ kümesi ve $A$'nın bir $\tilde A$ düşük dereceli genişletmesi vardır.

Demek ki ne $\mathrm{NP} \subseteq \mathrm{P}$ ne de $\mathrm{NP} \not\subseteq \mathrm{P}$ cebirselleşir.
:::

::: proof (Madde 1'in ispatı)
@sec:phie-two-oracles kısmındaki gibi $P_1, P_2, \dots$, düşük dereceli bir genişletmeye soran bütün deterministik makinelerin, $p_1, p_2, \dots$ saatleriyle bir listesi olsun. $A$'yı ve $\tilde A$'yı, hiçbir $P_i$ makinesi $L_A = \{ 1^n : A \text{ içinde bir kelime vardır, uzunluğu: } n \}$ kümesine karar vermeyecek şekilde aşamalarla kurarız. Bu küme $\mathrm{NP}^A$ içindedir.

Başlangıçta $A = \emptyset$'dir ve bütün polinomlar $0$'dır. $i$ aşamasında $n_i$'yi @eq:phie-stage koşullarıyla seçin: $n_{i-1}$'den ve $j < i$ olan bütün $p_j(n_j)$'lerden büyüktür ve $p_i(n_i) < 2^{n_i}$ olur. $P_i$'yi $1^{n_i}$ üzerinde o andaki polinomlarla çalıştırın.

- $P_i$ kabul ederse hiçbir şeyi değiştirmeyin.
- $P_i$ reddederse $Q_K$, makinenin $K$ cismi üzerinde sorduğu $K^{n_i}$ noktalarının kümesi olsun. Bütün bu kümelerin birlikte en çok $p_i(n_i) < 2^{n_i}$ elemanı vardır. @lem:barr-hide lemmasındaki $w$'yi ve $r_K$ polinomlarını alın. $w$'yi $A$'ya koyun ve bütün $K$'ler için $\tilde A_{n_i, K} = r_K$ olsun.

Değişiklikten sonra bütün polinomlar yine $A$'yı genişletir. $P_i$'nin $1^{n_i}$ üzerindeki çalışması aynı kalır. $n_i$ değişkenli sorularının cevabı $0$'dı ve hâlâ $0$'dır; adımlar üzerinde tümevarımla makine öncekiyle aynı soruları sorar. Sonraki aşamalar yalnızca $p_i(n_i)$'den çok değişkenli polinomları değiştirir. Onlar hakkındaki bir sorunun $p_i(n_i)$'den çok harfi vardır, dolayısıyla bu çalışma böyle bir soru sormaz.

Son $A$ ve $\tilde A$ ile $P_i$ makinesi $1^{n_i}$ üzerinde yanılır: $A$'nın $n_i$ uzunluğunda hiçbir kelimesi yoksa kabul eder, varsa reddeder. Demek ki $L_A \notin \mathrm{P}^{\tilde A}$ olur.
:::

::: proof (Madde 2'nin ispatı)
$A = \mathrm{TQBF}$ olsun ve $\tilde A$, her $K$ üzerinde @eq:barr-multilinear içindeki çok doğrusal genişletme olsun. $\tilde A$'nın polinom alanda hesaplanabileceğini gösteririz. Bir kelime verildiğinde önce onun bir soru olduğunu denetleyin. Bunun için $p$'nin ve $\mu$'nün olası bütün bölenlerini test edin. Sonra bütün $w \in \{0, 1\}^n$ kelimelerinden art arda geçin. Her $w$ için $w \in \mathrm{TQBF}$ olup olmadığına karar verin (@thm:spcx-tqbf). Evet ise $\delta_w(x)$'i $K$ içinde $n$ çarpmayla hesaplayın ve toplama ekleyin. Şeritte yalnızca toplam için bir eleman ve çarpım için bir eleman kalır ve bir elemanın uzunluğu sorunun uzunluğuna göre polinomdur.

$\mathrm{NP}^{\tilde A}$ içindeki bir küme için bir makine polinom zamanda çalışır, dolayısıyla sorularının uzunluğu polinomdur. Deterministik bir makine bütün yollardan geçer ve bütün cevapları polinom alanda kendisi hesaplar. Demek ki $\mathrm{NP}^{\tilde A} \subseteq \mathrm{PSPACE}$ olur. @thm:phie-baker-gill-solovay gereğince $\mathrm{PSPACE} = \mathrm{P}^{\mathrm{TQBF}} = \mathrm{P}^A$ olur.
:::

## İspat neden derece 2 kullanır

Yalnızca çok doğrusal polinomlarla birinci maddenin bu ispatı geçersiz kalır, çünkü $L_A$ kümesi kolaylaşır. Aaronson ve Wigderson birinci maddeyi çok doğrusal genişletmeler için de, başka bir kümeyle ve başka bir yöntemle ispatlar [@aaronsonwigderson2009]. @ex:barr-five içindeki $(3, 3)$ noktası $(\frac12, \frac12)$'dir, çünkü $\mathbb{F}_5$ içinde $2 \cdot 3 = 1$'dir.

::: proposition prop:barr-point (Bir nokta toplamı verir) {lean="none: a finite sum of products; Mathlib has no oracle machines"}
$p$ tek sayı olan bir asal olsun ve $q$, $\mathbb{F}_p$ üzerinde $n \geq 1$ değişkenli çok doğrusal bir polinom olsun. O zaman şu geçerlidir:
$$ q \big( \tfrac12, \dots, \tfrac12 \big) = 2^{-n} \sum_{w \in \{0, 1\}^n} q(w) . $$
Demek ki $\tilde A$, $A$'nın çok doğrusal genişletmesi ise her $A$ kümesi için $L_A = \{ 1^n : A \text{ içinde bir kelime vardır, uzunluğu: } n \}$ kümesi $\mathrm{P}^{\tilde A}$ içindedir.
:::

::: proof
$q = \sum_w q(w) \, \delta_w$ olur ve $1 - \frac12 = \frac12$ olduğundan her $\delta_w$'nin bu noktadaki değeri $2^{-n}$'dir.

$a \leq 2^n$, $A$ içindeki $n$ uzunluğundaki kelimelerin sayısı olsun. Tek sayı olan bir $p$ asalı için bir soru, $p$ modülüne göre $2^{-n} a$'yı verir, dolayısıyla $p$'nin $a$'yı bölüp bölmediğini söyler. Bunu tek sayı olan ilk $n$ asal için sorun. Çarpımları en az $3^n > 2^n$'dir. Demek ki hepsi $a$'yı ancak $a = 0$ ise böler. @lem:spcx-primes gereğince bu asallar $n$'nin bir polinomuyla sınırlıdır ve deneme bölmesi onları bulur. $n = 0$ için $\tilde A_{0,K}$'ye bir soru yeterlidir.
:::

Karakteristiği $2$ olan bir cisimde $\frac12$ noktası yoktur. Böyle bir cisim için önerme hiçbir şey söylemez. Lemmanın bu cisimler için bir istisnası yoktur, çünkü hiçbir zaman $2$'ye bölmez.

::: pitfall pit:barr-algebrize (Bir sınıfın polinomu yoktur)
$\mathrm{P}^{\tilde A}$ içinde polinom $A$ kâhinini genişletir. Makinenin karar verdiği kümeyi genişletmez. Dalga işareti $A$'ya aittir, başka hiçbir şeye değil.
:::

::: check chk:barr-algebrization
1. $f(x_1, x_2) = x_1 \vee x_2$ fonksiyonunun çok doğrusal genişletmesini $\mathbb{F}_5$ üzerinde $(3, 3)$ noktasında iki yolla hesaplayın.
2. @thm:barr-algebrization, Madde 1'in ispatında neden ortak bir $w$ kelimesi bütün cisimler için işe yaramalıdır?
3. Madde 1'in ispatı, $r_K$ yerine çok doğrusal $\delta_w$ polinomuyla neden işlemez?
:::

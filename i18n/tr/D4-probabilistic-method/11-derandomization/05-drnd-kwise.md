---
title: "Küçük örnek uzaylar"
source: content/D4-probabilistic-method/11-derandomization/05-drnd-kwise.md
source_hash: "0ab618e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgeleliği kaldırmanın ikinci bir yolu, bütün sonuçlarda arama yapmaktır. $n$ bitin düzgün dağılımlı bir seçiminin $2^n$ sonucu vardır; bu çok fazladır. Ama birçok ispat bağımsızlığın yalnızca bir kısmını kullanır ve bu kısmı koruyan bir örnek uzay çok daha küçük olabilir.

## Sınırlı bağımsızlık

::: definition def:drnd-k-wise (k'li bağımsızlık)
$k \ge 1$ bir tam sayı olsun. Bir olasılık uzayı üzerindeki $X_1, \dots, X_n$ rastgele değişkenleri, bunların en çok $k$ tanesinden oluşan her alt aile, @def:independent-random-variables içindeki gibi bağımsız rastgele değişkenlerden oluşan bir aileyse **k'li bağımsız**dır (k-wise independent).
:::

::: lean def:drnd-k-wise
:::

$k = 2$ için bu ikişerli bağımsızlıktır, $k \ge n$ için ise bütün ailenin bağımsızlığıdır. İkişerli bağımsızlık bağımsızlığı vermez (@prop:pairwise-not-mutual).

Bir ispatın kullandığı her beklenen değer değişkenlerin en çok $k$ tanesini içeriyorsa ispat yalnızca $k$'li bağımsızlık gerektirir. Örneğin, düzgün dağılımlı ve ikişerli bağımsız taraflarla her ayrıt yine $1/2$ olasılıkla kesilir ve @eq:drnd-cut-mean-zero geçerlidir.

Gereken bağımsızlığa sahip rastgele değişkenleri taşıyan ve az sayıda, çoğu zaman $n$'ye göre polinom sayıda noktası olan bir örnek uzaya **küçük örnek uzay** (small sample space) denir. Böyle bir uzay bir ispatı bir algoritmaya dönüştürür: bütün noktaları listeleyin ve en iyisini tutun. Paralel bir bilgisayar bütün noktaları aynı anda test edebilir. N. Alon, L. Babai ve A. Itai ile M. Luby, maksimal bir bağımsız küme bulan hızlı paralel algoritmalar için bunu kullandı [@alonbabaiitai1986; @luby1986].

## İkişerli bağımsız bitler

$B_1, \dots, B_b$ bağımsız, düzgün dağılımlı bitler olsun. Boş olmayan bir $S \subseteq [b]$ kümesi için
$$ Y_S = \sum_{i \in S} B_i \bmod 2 , $$ {#eq:drnd-parity}
yani $S$ içindeki bitlerin paritesi olsun. @fig:drnd-pairwise bu bitleri $b = 3$ için listeliyor.

::: proposition prop:drnd-pairwise-bits (İkişerli bağımsız bitler) {lean="none: a finite but long computation of the joint laws"}
$b \ge 1$ olsun. Boş olmayan $S \subseteq [b]$ kümeleri için $2^b - 1$ tane $Y_S$ biti ikişerli bağımsızdır ve her biri $\{0, 1\}$ üzerinde düzgün dağılımlıdır. Örnek uzaylarının $2^b$ noktası vardır. $b \ge 2$ için bu bitler 3'lü bağımsız değildir.
:::

::: proof
$S \ne \emptyset$ ve $i \in S$ olsun. $B_i$ dışındaki bitler verildiğinde $Y_S$, 2 modülünde $B_i$ ile sabit bir sayının toplamıdır, dolayısıyla $Y_S$ düzgün dağılımlıdır. $T \ne S$ boş olmasın; simetri gereğince $i \in S \setminus T$ alın. $B_i$ dışındaki bitler verildiğinde $Y_T$ sabit, $Y_S$ ise düzgün dağılımlıdır; dolayısıyla bütün $u, v \in \{0, 1\}$ için
$$ \mathbb{P}(Y_S = u, Y_T = v) = \frac12 \mathbb{P}(Y_T = v) = \frac14 = \mathbb{P}(Y_S = u) \, \mathbb{P}(Y_T = v) . $$
Uzay, $B_1, \dots, B_b$'nin $2^b$ noktalı uzayıdır. $b \ge 2$ için $Y_{\{1\}} = Y_{\{2\}} = 0$ olması $Y_{\{1, 2\}} = 0$ olmasını zorunlu kılar; dolayısıyla bu üç bitin hepsi $1/8$ değil, $1/4$ olasılıkla 0'dır.
:::

::: figure fig:drnd-pairwise {fig=d4-drnd-pairwise width=1}
@prop:drnd-pairwise-bits önermesinin $b = 3$ için örnek uzayı. 8 satır $(B_1, B_2, B_3)$'ün değerleri, 7 sütun da boş olmayan $S \subseteq \{1, 2, 3\}$ kümeleri için $Y_S$ bitleridir; koyu hücreler 1'dir. Her sütunda dört tane 1 vardır. Herhangi iki sütun, 00, 01, 10, 11 ikililerinin her birini tam olarak 2 satırda gösterir. $\{1, 2\}$'nin sütunu, $\{1\}$ ve $\{2\}$'nin sütunlarının 2 modülündeki toplamıdır.
:::

$S$, $v$'nin 2 tabanındaki yazılışında 1 olan bitlerin konumlarının kümesi olmak üzere, $v$ köşesine $Y_S$ tarafını verin. $b$, $2^b > n$ olan en küçük tam sayı olsun; o zaman $1, \dots, n$ köşeleri birbirinden farklı ve boş olmayan kümeler alır ve uzayın $2^b \le 2n$ noktası vardır. `EnumerationCut` fonksiyonu hepsini test eder ve en az $m/2$ ayrıtlı bir kesimi $O(n(n \log n + m))$ sürede bulur, çünkü bir $S$ kümesinin paritesi en çok $\log_2 n + 1$ adım alır. Bu, @alg:drnd-max-cut algoritmasından yavaştır, ama testler birbirinden bağımsızdır. @ex:indep-max-cut, Petersen çizgesi üzerinde böyle bir arama gösterir.

## Bir cisim üzerindeki polinomlar

Daha büyük $k$ için polinomlar bir örnek uzay verir. $p$ bir asal olsun. $p$ modülündeki kalanlar bir $\mathbb{F}_p$ cismi oluşturur (@def:field). $1 \le k \le p$ olan bir $k$ sabitleyin. $a_0, \dots, a_{k-1}$ katsayılarını $\mathbb{F}_p$'den bağımsız olarak ve düzgün dağılımla seçin ve şunları tanımlayın:
$$ f(x) = a_0 + a_1 x + \dots + a_{k-1} x^{k-1} , \qquad X_c = f(c) \quad \text{şu değerler için: } c \in \mathbb{F}_p . $$ {#eq:drnd-poly-space}
Örnek uzay, düzgün dağılımla birlikte $p^k$ katsayı vektörünün kümesidir.

::: theorem thm:drnd-polynomial-space (Polinom örnek uzayı) {lean="none: needs interpolation over `𝔽_p` turned into independence; the proof is long"}
$p$ bir asal ve $1 \le k \le p$ olsun. @eq:drnd-poly-space içindeki $p$ tane $X_0, \dots, X_{p-1}$ rastgele değişkeni $k$'li bağımsızdır ve her biri $\mathbb{F}_p$ üzerinde düzgün dağılımlıdır. Örnek uzaylarının $p^k$ noktası vardır.
:::

::: proof
Önce, $\mathbb{F}_p$ üzerinde sıfırdan farklı, derecesi $d$ olan bir $g$ polinomunun en çok $d$ kökü olduğunu $d$ üzerinde tümevarımla görelim. Bir $c$ kökü, bölmeyle, $h$'nin derecesi $d - 1$ olmak üzere $g(x) = (x - c) h(x)$ verir. Öteki her kök $h$'nin bir köküdür, çünkü bir cisimde sıfır bölen yoktur.

$c_1, \dots, c_k$, $\mathbb{F}_p$'nin birbirinden farklı elemanları olsun ve $(a_0, \dots, a_{k-1})$ katsayılarını $(f(c_1), \dots, f(c_k))$ değerlerine götüren dönüşümü ele alın. İki katsayı vektörü aynı değerleri veriyorsa farkları, derecesi $k$'den küçük ve $c_1, \dots, c_k$ gibi $k$ kökü olan bir polinomdur. Demek ki fark 0'dır ve dönüşüm birebirdir. $p^k$ elemanlı bir kümeyi $p^k$ elemanlı bir kümeye götürür, dolayısıyla birebir örtendir. Demek ki her $(v_1, \dots, v_k)$ değer vektörü tek bir katsayı vektöründen gelir ve
$$ \mathbb{P}(X_{c_1} = v_1, \dots, X_{c_k} = v_k) = p^{-k} . $$
Şimdi $I$, $\mathbb{F}_p$'nin $l \le k$ elemanından oluşan bir küme olsun. $k \le p$ olduğundan $I$'ya $k - l$ eleman ekleyebiliriz. Formülü, eklenen değişkenlerin değerleri üzerinden toplamak, $I$ içindeki değişkenlerin her değer vektörünü $p^{-l}$ olasılıkla aldığını gösterir. $l = 1$ için her $X_c$ düzgün dağılımlıdır; dolayısıyla ortak olasılık, $l$ tane $1/p$ olasılığının çarpımıdır.
:::

::: algorithm alg:drnd-kwise-space (Polinom örnek uzayı)
1. her $r = 0, \dots, p^k - 1$ satırı için, $r$'nin $p$ tabanındaki basamaklarını $a_0, \dots, a_{k-1}$ katsayıları olarak alın
2. $c = 0, \dots, p - 1$ için $f(c)$'yi Horner yöntemiyle, $p$ modülünde hesaplayın
3. $p$ değeri $r$ satırı olarak saklayın
:::

`PolySpace` fonksiyonu uzayı kurar; ana adımı şöyledir:

```go file=examples/D4/derandom/derandom.go region=kwise-space
space := make([][]int, rows)
for r := range space {
    coef := make([]int, k)
    for j, q := 0, r; j < k; j++ {
        coef[j] = q % p
        q /= p
    }
    space[r] = make([]int, p)
    for x := 0; x < p; x++ {
        value := 0
        for j := k - 1; j >= 0; j-- {
            value = (value*x + coef[j]) % p
        }
        space[r][x] = value
    }
}
```

Test, $p = 7$ ve $k = 3$ için değişkenlerin her üçlüsünün her değer üçlüsünü tam olarak bir satırda aldığını kontrol eder. $n$ değişken için bir $p \ge n$ asalı alın ve $X_0, \dots, X_{n-1}$'i kullanın. A. Joffe bu inşayı 1974'te verdi [@joffe1974]. @fig:drnd-polynomials, $p = 5$ ve $k = 2$ için uzayı gösteriyor.

::: figure fig:drnd-polynomials {fig=d4-drnd-polynomials width=1}
@thm:drnd-polynomial-space teoreminin $p = 5$ ve $k = 2$ için uzayı: $\mathbb{F}_5$ üzerindeki 25 tane $f(x) = a_0 + a_1 x$ doğrusu. (a) $f(1) = 2$ olan 5 doğru, $x = 0, \dots, 4$'teki değerleriyle çizilmiş olarak; öteki her noktada her değeri bir kez alırlar. (b) Her $u, v \in \mathbb{F}_5$ için $(f(1), f(3)) = (u, v)$ olan doğruların sayısı: 25 hücrenin her birinde 1 vardır.
:::

## İkişerli bağımsız bir arama

Bölüm 2, ortalama derecesi $d \ge 1$ olan bir çizgede en az $n/(2d)$ köşeli bir bağımsız küme bulur (@thm:altr-independent). İspatı rastgele bir köşe kümesi alır ve bu kümenin içindeki her ayrıtın bir ucunu siler. Yalnızca köşe ikilileri önemlidir, dolayısıyla ikişerli bağımsızlık yeterlidir.

::: proposition prop:drnd-independent-set (İkişerli bağımsızlıkla bağımsız kümeler) {lean="none: rests on thm:drnd-polynomial-space and a search algorithm"}
$G$, $n \ge 1$ köşesi, $m$ ayrıtı ve $d = 2m/n \ge 1$ ortalama derecesi olan bir çizge olsun. $p \ge n$ bir asal olsun. $p^2$ nokta üzerinde bir arama, $G$'nin $n/(2d) - 1/8$'den çok köşesi olan bir bağımsız kümesini $O(p^2 (n + m))$ sürede bulur.
:::

::: proof
Köşeleri $0, \dots, n-1$ diye adlandırın; bunlar $\mathbb{F}_p$'nin birbirinden farklı elemanlarıdır. $a, b$'yi $\mathbb{F}_p$'den düzgün dağılımla seçin ve $X_v = a + b v \bmod p$ olsun. $k = 2$ ile @thm:drnd-polynomial-space gereğince $X_v$'ler ikişerli bağımsız ve düzgün dağılımlıdır. $r$, $p/d$'ye en yakın bir tam sayı olsun, dolayısıyla $0 \le r \le p$'dir; $S = \{ v \colon X_v < r \}$ olsun. Her köşe $q = r/p$ olasılıkla $S$ içindedir ve herhangi iki köşenin ikisi birden $q^2$ olasılıkla $S$ içindedir. $e(S)$, iki ucu da $S$ içinde olan ayrıtların sayısı olsun. O zaman
$$ \mathbb{E}\big[ \lvert S \rvert - e(S) \big] = nq - mq^2 = \frac{n}{2d} - \frac{nd}{2} \left( q - \frac1d \right)^2 . $$
Burada $\lvert q - 1/d \rvert = \lvert r - p/d \rvert / p \le 1/(2p)$ ve $nd = 2m \le n(n-1) < p^2$'dir. Dolayısıyla beklenen değer $n/(2d) - 1/8$'den büyüktür ve bir $(a, b)$ noktası $\lvert S \rvert - e(S) > n/(2d) - 1/8$ verir. $S$ içindeki her ayrıtın bir ucunu silin. Geriye kalan, en az $\lvert S \rvert - e(S)$ köşeli bir bağımsız kümedir. Arama, $p^2$ noktayı, her birini $O(n + m)$ sürede test eder.
:::

Bertrand postulatı gereğince $n \le p \le 2n$ olan bir $p$ asalı vardır, dolayısıyla süre $O(n^2 (n + m))$'dir.

::: check chk:drnd-kwise
1. @prop:drnd-pairwise-bits önermesinin örnek uzayının $b = 2$ için 4 satırını yazın.
2. $p = 3$ ve $k = 2$ için @thm:drnd-polynomial-space teoreminin uzayının kaç noktası vardır ve bunların kaçında $X_0 = 1$ ve $X_2 = 0$'dır?
3. @thm:drnd-polynomial-space teoreminin ispatı neden $k \le p$ olmasını gerektirir?
:::

---
title: "Bağlantı: bağımsızlık ve sonsuz çarpımlar"
source: content/N6-measure/07-fubini-tonelli/07-fub-link-p1.md
source_hash: "50f89c60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, ikinci bölümünden itibaren bağımsız rastgele değişken dizileri kullandı ve bunların var olduğuna söz verdi. Bu kısım, bu dizileri Lebesgue ölçüsüyle $[0, 1)$ üzerinde, tek bir sayının ikili basamaklarından kurar. Sonraki bölümler buna bağlı değildir.

## Çarpım olarak bağımsızlık {#sec:fub-probability link=P1}

### Bağımsız değişkenlerin ortak dağılımı

$X_1, \dots, X_n$, dağılımları $\mu_1, \dots, \mu_n$ olan rastgele değişkenler olsun (@def:distribution). $(X_1, \dots, X_n)$ rastgele vektörünün (@def:random-vector) dağılımı, $\mathcal{B}(\mathbb{R}^n)$ üzerindeki $B \mapsto \mathbb{P}((X_1, \dots, X_n) \in B)$ ölçüsüdür. @def:independent-random-variables gereğince değişkenler, ancak ve ancak bu dağılım Borel kümelerinin her $B_1 \times \cdots \times B_n$ kutusuna $\mu_1(B_1) \cdots \mu_n(B_n)$ değerini veriyorsa bağımsızdır. Çarpanları birer birer eklenerek kurulan $\mu_1 \otimes \cdots \otimes \mu_n$ çarpım ölçüsü de aynısını yapar. Bu kutular, $\mathcal{B}(\mathbb{R}^n)$'yi üreten bir π-sistemi oluşturur (@prop:fub-borel-plane). Dolayısıyla @thm:salg-uniqueness gereğince $X_1, \dots, X_n$ değişkenleri ancak ve ancak ortak dağılımları $\mu_1 \otimes \cdots \otimes \mu_n$ ise bağımsızdır.

Bundan sonra beklenen değerler Tonelli ve Fubini teoremleriyle hesaplanır. Bağımsız $X$ ve $Y$ için ve $g, h \ge 0$ Borel fonksiyonları için, @prop:lint-translation içindeki değişken değiştirme ile Tonelli teoremi şunu verir:
$$ \mathbb{E}[g(X) h(Y)] = \int\!\!\int g(x) h(y) \, d\mu_X(x) \, d\mu_Y(y) = \mathbb{E}[g(X)] \, \mathbb{E}[h(Y)] . $$
Bu yine @thm:expectation-product-independent teoremidir, ama bu kez P1'deki gibi yuvarlama fonksiyonları gerektirmeyen bir ispatla.

### İkili basamaklar bağımsızdır

$x \in [0, 1)$ için $d_k(x) = \lfloor 2^k x \rfloor - 2 \lfloor 2^{k-1} x \rfloor$, $x$'in $k$'inci ikili basamağı olsun. Böylece $x = \sum_k d_k(x) 2^{-k}$ olur. Bu, $1, 1, 1, \dots$ ile bitmeyen açılımdır. @fig:fub-binary-digits ilk üç basamağı çiziyor.

::: figure fig:fub-binary-digits {fig=n6-fub-binary-digits width=0.95}
$[0, 1)$ üzerinde fonksiyonlar olarak $d_1$, $d_2$ ve $d_3$ basamakları. $d_k$ basamağı, uzunluğu $2^{-k}$ olan aralıklarda sırayla $0$ ve $1$ değerini alır. $d_1 = a_1$, $d_2 = a_2$ ve $d_3 = a_3$ olduğu küme, üç basamağın her seçimi için uzunluğu $\frac18$ olan tek bir aralıktır.
:::

::: theorem thm:fub-binary-digits (Basamaklar hilesiz para atışlarıdır)
$[0, 1)$ üzerinde Lebesgue ölçüsü $m$ altında $d_1, d_2, \dots$ basamakları bağımsız rastgele değişkenlerdir ve her $k$ için $m\{d_k = 1\} = \frac12$ olur.
:::

::: proof
$a_1, \dots, a_n \in \{0, 1\}$ basamakları için $\{d_1 = a_1, \dots, d_n = a_n\}$ kümesi, $s = \sum_{k \le n} a_k 2^{-k}$ olmak üzere $[s, s + 2^{-n})$ aralığıdır. Yani ölçüsü $2^{-n}$'dir. Sabitlemediğimiz $a_k$ basamakları üzerinden toplayınca $m\{d_k = a\} = \frac12$ buluruz ve her $k_1 < \dots < k_j \le n$ için
$$ m\{d_{k_1} = a_{k_1}, \dots, d_{k_j} = a_{k_j}\} = 2^{n - j} \cdot 2^{-n} = 2^{-j} = \prod_{i \le j} m\{d_{k_i} = a_{k_i}\} . $$
Değerleri $\{0, 1\}$ içinde olan değişkenler için bu, bağımsızlıktır.
:::

Demek ki $[0, 1)$ üzerindeki Lebesgue ölçüsü, hilesiz bir madenî paranın sonsuz kez atılmasının bir modelidir. $x \mapsto (d_1(x), d_2(x), \dots)$ dönüşümü $m$'yi, $p = \frac12$ için @thm:cp-coin-tossing içindeki olasılığa taşır.

### Sonsuz sayıda bağımsız değişken

Tek bir sayıdan çok sayıda düzgün sayı elde etmek için onun basamaklarını dağıtın. Her $r \ge 1$ sayısı, tek bir $i, j \ge 0$ ikilisi için $r = 2^i (2j + 1)$ biçimindedir. $d_r$ basamağını $U_i$ sayısına, onun $j + 1$ numaralı basamağı olarak verin:
$$ U_i = \sum_{j \ge 0} d_{2^i (2j + 1)} \, 2^{-(j + 1)}, \qquad i = 0, 1, 2, \dots $$
Böylece $U_0$, $d_1, d_3, d_5, \dots$ basamaklarını, $U_1$, $d_2, d_6, d_{10}, \dots$ basamaklarını, $U_2$ ise $d_4, d_{12}, d_{20}, \dots$ basamaklarını alır.

::: algorithm alg:fub-digits (Tek bir sayının basamaklarından bağımsız düzgün sayılar)
1. girdi: $d_1, d_2, \dots$ basamakları, çıktıların sayısı $k$ ve her çıktının basamak sayısı $b$
2. $i = 0, \dots, k - 1$ için
3. | $U_i = \sum_{j < b} d_{2^i (2j + 1)} 2^{-(j + 1)}$ olsun
4. $U_0, \dots, U_{k-1}$ sayılarını döndürün
:::

```go file=examples/N6/fubini/fubini.go region=digits
u := make([]float64, k)
for i := 0; i < k; i++ {
    w := 0.5
    for j := 0; j < b; j++ {
        r := (1 << i) * (2*j + 1) // the digit d_r goes to U_i
        u[i] += float64(d[r-1]) * w
        w /= 2
    }
}
return u
```

Paketin testleri, her basamağın en çok bir kez kullanıldığını kontrol eder. Testler ayrıca $20\,000$ rastgele basamak akışı üzerinde, $U_0, \dots, U_3$ için ortalamaların $\frac12$'den, ikinci momentlerin $\frac13$'ten en çok $0.01$ uzakta olduğunu ve korelasyonların $0.03$'ün altında kaldığını kontrol eder.

::: proposition prop:fub-independent-sequences
$F_1, F_2, \dots$ dağılım fonksiyonları olsun. $([0, 1), \mathcal{B}, m)$ üzerinde, $X_i$'nin dağılım fonksiyonu $F_i$ olacak biçimde bağımsız $X_1, X_2, \dots$ rastgele değişkenleri vardır.
:::

::: proof
Her $U_i$ basamak fonksiyonlarının limitidir, bu yüzden ölçülebilirdir. $n$'yi ve uzunluğu $2^{-b}$ olan $I_0, \dots, I_n$ dyadik aralıklarını sabitleyin. Sıfır ölçülü bir küme dışında, $U_i \in I_i$ koşulu $U_i$'nin ilk $b$ basamağının hangi değerleri aldığını tam olarak söyler. Bu sıfır ölçülü küme, basamakları $1, 1, 1, \dots$ ile biten bir $U_i$'nin bulunduğu yerdir. Bunlar, $(n + 1) b$ farklı basamak üzerinde $n + 1$ koşuldur. @thm:fub-binary-digits gereğince
$$ m\{U_0 \in I_0, \dots, U_n \in I_n\} = 2^{-(n + 1) b} = m(I_0) \cdots m(I_n) . $$
Dyadik aralıkların $I_0 \times \cdots \times I_n$ kutuları, boş kümeyle birlikte, $[0, 1)^{n+1}$'in Borel kümelerini üreten bir π-sistemi oluşturur. Dolayısıyla @thm:salg-uniqueness gereğince $U_0, \dots, U_n$ değişkenlerinin ortak dağılımı $m \otimes \cdots \otimes m$ olur. Her $U_i$ düzgündür ve $U_0, U_1, \dots$ bağımsızdır. Son olarak $G_i$, $F_i$'nin kantil fonksiyonu olsun ve $X_i = G_i(U_{i-1})$ alın. $U_{i-1} \notin (0, 1)$ olan sıfır ölçülü kümede $X_i = 0$ olsun. O zaman @prop:omeas-quantile gereğince $X_i$'nin dağılımı $F_i$'dir. $\{X_i \in B\} = \{U_{i-1} \in G_i^{-1}(B)\}$ olduğundan ve $G_i^{-1}(B)$ bir Borel kümesi olduğundan $X_i$'ler bağımsızdır.
:::

Her $F_i$, $\mathbb{P}(1) = p$ olan bir madenî paranın dağılım fonksiyonu olsun. $x \mapsto (X_1(x), X_2(x), \dots)$ dönüşümü $m$'yi, $\{0, 1\}^{\mathbb{N}_{\ge 1}}$ üzerinde değerleri @thm:cp-coin-tossing teoremindeki gibi olan bir olasılığa taşır. Demek ki sonsuz kez para atma modeli her $p$ için vardır. Tekliği @thm:salg-uniqueness teoreminden çıkar, çünkü $[a_1 \dots a_n]$ kümeleri boş kümeyle birlikte bir π-sistemi oluşturur.

### Kuyruk formülü

::: proposition prop:fub-tail-formula
$X \ge 0$ bir rastgele değişken olsun. O zaman $[0, \infty]$ içinde
$$ \mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt . $$
:::

::: proof
Bu, sonlu ölçü $\mathbb{P}$ için @eq:fub-layer-cake katmanlı pasta formülüdür.
:::

Bölüm 6, @prop:tail-formula önermesinin 1. maddesini ispatlamıştı. Şimdi 2. madde, yoğunluğu olsun ya da olmasın, her $X \ge 0$ için geçerlidir.

::: check chk:fub-link-p1
1. $x$'in hangi basamakları $U_3$'ü oluşturur? İlk üçünü bulun.
2. İkili tabanda $x = 0.1011\,0110\ldots$ olsun. $U_0$ ve $U_1$'in ilk iki basamağını bulun.
3. $X$, $\{1, 2, 3\}$ üzerinde düzgün olsun. @prop:fub-tail-formula önermesini kontrol edin.
:::

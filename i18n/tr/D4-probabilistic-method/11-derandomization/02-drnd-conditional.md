---
title: "Yöntem"
source: content/D4-probabilistic-method/11-derandomization/02-drnd-conditional.md
source_hash: "9a6a9a9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım yöntemi genel olarak ifade eder ve formüllere ve $K_n$'nin boyamalarına uygular.

## Genel adım

$\Omega = \Omega_1 \times \dots \times \Omega_n$, $n \ge 1$ olmak üzere, sonlu olasılık uzaylarının çarpım olasılığıyla birlikte bir çarpımı olsun; böylece $\omega_1, \dots, \omega_n$ koordinatları bağımsızdır. $a_1, \dots, a_j$ değerleri için $A(a_1, \dots, a_j)$, $\{\omega_1 = a_1, \dots, \omega_j = a_j\}$ olayı olsun; $A() = \Omega$'dır.

::: definition def:drnd-conditional-method (Koşullu beklenen değerler yöntemi) {lean="none: an algorithm on probability spaces; algorithms are not modeled"}
$X \colon \Omega \to \mathbb{R}$, sonlu olasılık uzaylarının bir $\Omega = \Omega_1 \times \dots \times \Omega_n$ çarpımı üzerinde bir rastgele değişken olsun. **Koşullu beklenen değerler yöntemi** (method of conditional expectations), $a_1 \in \Omega_1, \dots, a_n \in \Omega_n$ değerlerini sırayla seçer. $j$ numaralı adımda, $\mathbb{P}(\omega_j = a) > 0$ olan $a$ değerleri arasından
$$ \mathbb{E}[X \mid A(a_1, \dots, a_{j-1}, a)] , $$
değerini en büyük yapan birini alır ve $(a_1, \dots, a_n)$ noktasını döndürür. $X$'i küçük yapmak için, bu beklenen değeri en küçük yapan bir değer alır.
:::

Yöntemin her $A(a_1, \dots, a_j)$ olayının olasılığı pozitiftir, $\prod_{i \le j} \mathbb{P}(\omega_i = a_i)$'dir; bu yüzden koşullu beklenen değerler vardır (@def:conditional-expectation-value). $M_j = \mathbb{E}[X \mid A(a_1, \dots, a_j)]$ olsun; böylece $M_0 = \mathbb{E} X$'tir. $A = A(a_1, \dots, a_{j-1})$ yazın. Bağımsızlık gereğince $\mathbb{P}(A \cap \{\omega_j = a\}) = \mathbb{P}(A) \, \mathbb{P}(\omega_j = a)$'dır; dolayısıyla $\mathbb{E}[X \mid A]$'yı $\omega_j$'nin değerine göre ayırmak şunu verir:
$$ M_{j-1} = \sum_{a \colon \mathbb{P}(\omega_j = a) > 0} \mathbb{P}(\omega_j = a) \, \mathbb{E}[X \mid A \cap \{\omega_j = a\}] . $$ {#eq:drnd-average}
Ağırlıkların toplamı 1'dir, dolayısıyla koşullu beklenen değerlerin en büyüğü en az $M_{j-1}$'dir. Demek ki $M_0 \le M_1 \le \dots \le M_n$ olur. Son olay tek bir noktadan, $\omega^* = (a_1, \dots, a_n)$ noktasından oluşur; bu yüzden $M_n = X(\omega^*)$ ve
$$ X(\omega^*) \ge \mathbb{E} X . $$ {#eq:drnd-end}
Aynı biçimde, en küçük yapan biçim $X(\omega^*) \le \mathbb{E} X$ verir. $X$ kötü olayları sayıyorsa ve $\mathbb{E} X < 1$ ise yöntem, $X = 0$ olan bir noktada biter. @fig:drnd-tree yöntemi küçük bir formül üzerinde gösteriyor.

::: figure fig:drnd-tree {fig=d4-drnd-tree width=1}
Tümceleri $x_1 \lor x_2 \lor x_3$, $\neg x_1 \lor x_2$, $\neg x_2 \lor \neg x_3$ ve $\neg x_1 \lor x_3$ olan formülün kısmi atamalarının ağacı. Her düğüm, kökten gelen yol üzerindeki değerler verildiğinde, sağlanan tümcelerin $X$ sayısının koşullu beklenen değerini gösterir; sol çocuk bir sonraki değişkeni 1 yapar. Kökte $\mathbb{E} X = 25/8$'dir. Yöntem kalın $x_1 = 0$, $x_2 = 1$, $x_3 = 0$ yolunu izler, $7/2$, $7/2$ ve 4 beklenen değerlerinden geçer ve 4 tümcenin hepsini sağlar.
:::

Yöntem en çok $\sum_j \lvert \Omega_j \rvert$ koşullu beklenen değer hesaplar. Her biri polinom zamanda hesaplanıyorsa yöntem de polinom zamanda çalışır. @fig:drnd-tree bunu, kısmi atamaların ağacında aşağı doğru bir yürüyüş olarak gösteriyor.

## Büyük kesimler

::: theorem thm:drnd-max-cut (Doğrusal sürede büyük kesimler) {lean="none: the statement is about an algorithm and its running time, which are not modeled"}
$G$, $n$ köşeli ve $m$ ayrıtlı bir çizge olsun. @alg:drnd-max-cut, $G$'nin en az $m/2$ ayrıtlı bir kesimini $O(n + m)$ sürede bulur.
:::

::: algorithm alg:drnd-max-cut (Koşullu beklenen değerlerle büyük bir kesim)
1. $j = 1, \dots, n$ için: $a$ ve $b$, $v_j$'nin $i < j$ olan $v_i$ komşularından sırasıyla 0 tarafında ve 1 tarafında olanların sayıları olsun
2. $a > b$ ise $v_j$'yi 1 tarafına, değilse 0 tarafına koyun
3. tarafları döndürün
:::

::: proof
$X$, rastgele bir kesimin büyüklüğü olsun. @eq:drnd-cut-mean gereğince $v_j$ için 1 tarafının verdiği koşullu beklenen değer, 0 tarafının verdiğinden $a - b$ fazladır. Demek ki algoritma @def:drnd-conditional-method içindeki yöntemdir ve @eq:drnd-end gereğince en az $\mathbb{E} X = m/2$ ayrıtlı bir kesimle biter. 1. adım her komşu listesini bir kez okur, dolayısıyla süre $O(n + m)$'dir.
:::

`examples/D4/derandom` içindeki `MaxCut` fonksiyonu bu algoritmadır. Köşeleri $0, \dots, n - 1$'dir ve ana döngüsü şöyledir:

```go file=examples/D4/derandom/derandom.go region=max-cut
side := make([]int, n)
for v := 0; v < n; v++ {
    var count [2]int
    for _, u := range adj[v] {
        if u < v {
            count[side[u]]++
        }
    }
    if count[0] > count[1] {
        side[v] = 1
    }
}
```

Test bunu, 30'dan az köşesi olan 1000 rastgele çizge üzerinde çalıştırır ve kesimin en az $m/2$ ayrıtı olduğunu kontrol eder.

## Tümcelerin çoğunu sağlama

Bölüm 5'teki gibi, bir $k$-SAT formülünün $x_1, \dots, x_n$ Boole değişkenleri ve tümceleri vardır; her tümce, $k$ farklı değişken üzerindeki $k$ literalin bir “veya”sıdır; bir literal $x_i$ ya da $\neg x_i$'dir. Düzgün dağılımlı rastgele bir atama bir tümceyi $2^{-k}$ olasılıkla ihlal eder; dolayısıyla sağladığı tümcelerin beklenen sayısı $(1 - 2^{-k}) m$'dir.

::: theorem thm:drnd-max-sat (Bir formülün tümcelerinin çoğu) {lean="none: the statement is about an algorithm and its running time, which are not modeled"}
$k \ge 1$ olsun ve $\varphi$, $n$ değişkenli ve $m$ tümceli bir $k$-SAT formülü olsun. @alg:drnd-max-sat, $\varphi$'nin en az $(1 - 2^{-k}) m$ tümcesini sağlayan bir atamayı $O(k n m)$ sürede bulur.
:::

::: algorithm alg:drnd-max-sat (Koşullu beklenen değerlerle tümcelerin çoğu)
1. $j = 1, \dots, n$ için: $w_+ = w_- = 0$ olsun
2. $x_j$ üzerinde bir literali olan ve $x_1, \dots, x_{j-1}$ üzerinde doğru literali olmayan her $C$ tümcesini alın. $u$, $C$'nin $x_{j+1}, \dots, x_n$ üzerindeki literallerinin sayısı olsun. $C$, $x_j$'yi içeriyorsa $2^{-u}$'yu $w_+$'ya, $\neg x_j$'yi içeriyorsa $w_-$'ye ekleyin
3. $w_+ \ge w_-$ ise $x_j$'yi doğru, değilse yanlış yapın
4. atamayı döndürün
:::

::: proof
Değerler bağımsız hilesiz bitler ve $X$, sağlanan tümcelerin sayısı olsun. $x_1, \dots, x_j$'nin değerlerini sabitleyin. Sabitlenmiş hiçbir literali doğru olmayan ve serbest değişkenler üzerinde $u$ literali olan bir $C$ tümcesi, ancak ve ancak bu $u$ literal yanlışsa ihlal edilir. Dolayısıyla
$$ \mathbb{P}(C \text{ sağlanır} \mid x_1, \dots, x_j) = \begin{cases} 1 & \text{eğer } C \text{ tümcesinin sabitlenmiş bir literali doğruysa,} \\ 0 & \text{eğer } C \text{ tümcesinin bütün literalleri sabitlenmiş ve yanlışsa,} \\ 1 - 2^{-u} & \text{öteki durumlarda.} \end{cases} $$ {#eq:drnd-clause-mean}
$X$'in koşullu beklenen değeri bu sayıların toplamıdır. $x_j$'nin değeri yalnızca 2. adımdaki tümcelerin terimlerini değiştirir. Böyle bir $C$ tümcesini, onun $u$'suyla birlikte alın. $C$'deki $x_j$ literali doğru olduğunda @eq:drnd-clause-mean 1, yanlış olduğunda $1 - 2^{-u}$ verir. Demek ki doğru değerinin verdiği koşullu beklenen değer $w_+ - w_-$ fazladır ve 3. adım yöntemin kendisidir. @eq:drnd-end gereğince atama en az $(1 - 2^{-k}) m$ tümceyi sağlar. 2. adım her $j$ için $km$ literali bir kez okur, dolayısıyla süre $O(knm)$'dir.
:::

$m < 2^k$ ise $(1 - 2^{-k}) m > m - 1$'dir, dolayısıyla atama bütün tümceleri sağlar. Farklı uzunluktaki tümceler için ispat, en az $\sum_C (1 - 2^{-\lvert C \rvert})$ sağlanan tümce verir. `MaxSat` fonksiyonu ağırlıkları, en uzun tümcenin $L$ uzunluğu için $2^L$ ile çarpılmış tam sayılar olarak tutar. @fig:drnd-maxsat onu rastgele formüller üzerinde gösteriyor.

::: figure fig:drnd-maxsat {fig=d4-drnd-maxsat width=1}
$r = 1, \dots, 10$ için, $n = 50$ değişkenli ve $m = 50r$ tümceli rastgele 3-SAT formüllerinde @alg:drnd-max-sat algoritmasının sağladığı tümcelerin oranı. Her tümcede, her biri $1/2$ olasılıkla değillenen 3 farklı rastgele değişken vardır (tohum 2026). Noktalar 20 formülün ortalamasını, çubuklar değer aralığını verir. Kesikli doğru $7/8$'dir; bu, rastgele bir atama için beklenen değerdir. 200 oranın hepsi onun üstündedir; en düşüğü, $m = 500$'deki $0.924$'tür.
:::

@fig:drnd-maxsat içinde oran, $m/n$ büyüdükçe $7/8$'e doğru düşer, ama onun epeyce üstünde kalır.

## Az sayıda tek renkli klik içeren boyamalar

Bölüm 1, $K_n$'nin rastgele bir boyamasındaki tek renkli $K_k$'lerin beklenen sayısını hesapladı (@eq:fmm-ramsey-mean). Yöntem bu sayıya ulaşır.

::: proposition prop:drnd-ramsey-coloring (Koşullu beklenen değerlerle $K_n$'nin boyamaları) {lean="none: the statement is about an algorithm and its running time, which are not modeled"}
$2 \le k \le n$ olsun. Bir algoritma, $K_n$'nin ayrıtlarını, en çok $\binom{n}{k} 2^{1 - \binom{k}{2}}$ tek renkli $K_k$ kopyası olacak biçimde, $O\big( k^3 \binom{n}{k} \big)$ sürede kırmızıya ve maviye boyar. Sabit bir $k$ için bu süre $O(n^k)$'dir.
:::

::: proof
$N = \binom{n}{2}$ olmak üzere $e_1, \dots, e_N$ ayrıtlarını bağımsız hilesiz paralarla boyayın ve $X$, $\binom{k}{2}$ ayrıtının hepsi aynı renkte olan $k$ elemanlı köşe kümelerinin sayısı olsun. O zaman @eq:fmm-ramsey-mean gereğince $\mathbb{E} X = \binom{n}{k} 2^{1 - \binom{k}{2}}$ olur ve yöntemin en küçük yapan biçimini uygularız. $e_1, \dots, e_j$'nin renklerini sabitleyin. Bir $S$ $k$-kümesi için $r$ ve $b$, onun bunlar arasındaki kırmızı ve mavi ayrıtlarının sayıları olsun ve $f = \binom{k}{2} - r - b$ olsun. O zaman
$$ \mathbb{P}(S \text{ tek renkli} \mid e_1, \dots, e_j) = \begin{cases} 0 & \text{eğer } r > 0 \text{ ve } b > 0, \\ 2^{-f} & \text{eğer } r, b \text{ sayılarından tam olarak biri pozitifse,} \\ 2^{1-f} & \text{eğer } r = b = 0 . \end{cases} $$ {#eq:drnd-clique-mean}
$e_{j+1}$'in rengi bu sayıyı yalnızca bu ayrıtı içeren kümeler için değiştirir. Her $k$-kümesi için $r$ ve $b$'yi tutun. $e_{j+1}$'i içeren kümeler üzerinden @eq:drnd-clique-mean değerlerini, bir kırmızı $e_{j+1}$'den sonra ve bir mavi $e_{j+1}$'den sonra toplayın ve toplamı daha küçük olan rengi alın. Bu, yöntemin kendisidir; dolayısıyla @eq:drnd-end gereğince boyamada en çok $\mathbb{E} X$ tek renkli $K_k$ vardır. Kümelere toplam $N \binom{n-2}{k-2} = \binom{k}{2} \binom{n}{k}$ kez, her birinde $O(k)$ sürede uğranır; dolayısıyla süre $O(k^3 \binom{n}{k})$'dir.
:::

Sözle söylersek, kırmızı bir ayrıt, o ana kadar kırmızı olan kümelerin şansını artırır ve o ana kadar mavi olanları öldürür. Dolayısıyla $2^{-f}$ ile ağırlıklandırılmış kırmızı kümeler mavilerden ağır basmıyorsa ayrıt kırmızı olur.

$\binom{n}{k} 2^{1 - \binom{k}{2}} < 1$ ise boyamada tek renkli $K_k$ yoktur ve boyama $R(k, k) > n$ olduğunu gösterir. $2^{k/2}$ yakınındaki $n$ için süre yaklaşık $n^k = 2^{k^2/2}$'dir; böyle boyamaların $n$'ye göre polinom zamanda bir inşası bilinmemektedir. @fig:drnd-ramsey, $k = 4$ için sayımları gösteriyor.

::: figure fig:drnd-ramsey {fig=d4-drnd-ramsey width=1}
$n = 4, \dots, 24$ için, ayrıtlar sözlük sırasındayken ve eşitlikte kırmızı seçilirken, @prop:drnd-ramsey-coloring önermesindeki yöntemin bulduğu $K_n$ boyamasındaki tek renkli $K_4$'lerin sayısı. Eğri $\binom{n}{4}/32$ sınırıdır. Yöntemin boyamasında $n \le 10$ için tek renkli $K_4$ yoktur. $n = 17$'de 23 tane bulur, sınır ise $74.375$'tir; $n = 24$'te 180 tane bulur, sınır ise $332.0625$'tir.
:::

@fig:drnd-ramsey içinde boyama, sınırdan çok daha iyidir. Yine de $R(4, 4) = 18$ olduğundan, $n \le 17$ için tek renkli $K_4$ içermeyen bir boyama vardır ve yöntem onu $11 \le n \le 17$ için kaçırır.

::: check chk:drnd-conditional
1. @fig:drnd-tree içinde, kökteki $25/8$ beklenen değerinin, çocuklarının $11/4$ ve $7/2$ beklenen değerlerinin ortalaması olduğunu kontrol edin.
2. Bir 2-SAT formülünün 3 tümcesi vardır. @alg:drnd-max-sat en az kaçını sağlar?
3. $k = 3$ ve $n = 4$ ile @prop:drnd-ramsey-coloring önermesinde sınır nedir ve algoritma neyi güvence altına alır?
:::

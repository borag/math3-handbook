---
title: "Harris eşitsizliği"
source: content/D4-probabilistic-method/08-correlation-inequalities/02-corr-harris.md
source_hash: "373b7914"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çarpım ölçüsü altında $[n]$'nin her noktası bağımsız bir paradır. Bir para tura gösterdiğinde iki artan fonksiyon birlikte büyür ve ispat paraları birer birer ele alır.

## Eşitsizlik

Aşağıdaki teoreme **Harris eşitsizliği** (Harris's inequality) denir. Onun küme aileleri için olan biçimi, yani son ifade, Kleitman'a aittir ve teoremin tamamına Harris-Kleitman eşitsizliği de denir.

::: theorem thm:corr-harris (Harris eşitsizliği)
$n \ge 0$, her $p_i$, $[0, 1]$'de olmak üzere $p = (p_1, \dots, p_n)$ olsun ve $\mathbb{E}$, @eq:corr-product eşitliğindeki $\mu_p$ çarpım ölçüsü altındaki beklenen değer olsun. $f, g \colon \mathcal{P}([n]) \to \mathbb{R}$'nin ikisi de artan ya da ikisi de azalan olsun. O zaman
$$ \mathbb{E}[fg] \ge \mathbb{E}[f] \, \mathbb{E}[g] . $$ {#eq:corr-harris}
Özel olarak, $[n]$'nin alt kümelerinden oluşan iki yukarı küme ya da iki aşağı küme olan $\mathcal{A}, \mathcal{B}$ için $\mu_p(\mathcal{A} \cap \mathcal{B}) \ge \mu_p(\mathcal{A}) \, \mu_p(\mathcal{B})$ ve o zaman
$$ 2^n \, |\mathcal{A} \cap \mathcal{B}| \ge |\mathcal{A}| \, |\mathcal{B}| . $$ {#eq:corr-kleitman}
:::

::: proof
Önce $f$ ve $g$ artan olsun. $n$ üzerinde tümevarım kullanırız. $n = 0$ için $\emptyset$'den başka küme yoktur, fonksiyonlar sabittir ve @eq:corr-harris bir eşitliktir.

$n \ge 1$ olsun ve teoremin $n - 1$ için geçerli olduğunu varsayın. $q = p_n$ yazın ve $\mathbb{E}'$, $p' = (p_1, \dots, p_{n-1})$ ile $\mathcal{P}([n - 1])$ üzerindeki $\mu_{p'}$ altındaki beklenen değer olsun. $S \subseteq [n - 1]$ için şunları tanımlayın:
$$ f_0(S) = f(S) , \quad f_1(S) = f(S \cup \{n\}) , \quad g_0(S) = g(S) , \quad g_1(S) = g(S \cup \{n\}) . $$
Bu dört fonksiyon $\mathcal{P}([n - 1])$ üzerinde artandır ve $f$ ile $g$ artan olduğundan $f_0 \le f_1$ ve $g_0 \le g_1$'dir. @eq:corr-product gereğince $S \subseteq [n - 1]$ için $\mu_p(S) = (1 - q) \, \mu_{p'}(S)$ ve $\mu_p(S \cup \{n\}) = q \, \mu_{p'}(S)$'dir. Dolayısıyla tümevarım varsayımı gereğince
$$ \mathbb{E}[fg] = (1 - q) \, \mathbb{E}'[f_0 g_0] + q \, \mathbb{E}'[f_1 g_1] \ge (1 - q) \, a_0 b_0 + q \, a_1 b_1 , $$
olur; burada $a_j = \mathbb{E}'[f_j]$ ve $b_j = \mathbb{E}'[g_j]$'dir. Ayrıca $a_0 \le a_1$ ve $b_0 \le b_1$'dir; $\mathbb{E}[f] = (1 - q) a_0 + q a_1$ ve $\mathbb{E}[g] = (1 - q) b_0 + q b_1$'dir. Çarpımı açın:
$$ (1 - q) a_0 b_0 + q a_1 b_1 - \big( (1 - q) a_0 + q a_1 \big) \big( (1 - q) b_0 + q b_1 \big) = q (1 - q) (a_1 - a_0)(b_1 - b_0) \ge 0 . $$
Bu iki formül @eq:corr-harris eşitsizliğini verir.

$f$ ve $g$ azalansa $-f$ ve $-g$ artandır ve $\mathbb{E}[(-f)(-g)] \ge \mathbb{E}[-f] \, \mathbb{E}[-g]$, $f$ ve $g$ için @eq:corr-harris eşitsizliğidir. İki yukarı küme ya da iki aşağı küme için $f = \mathbf{1}_{\mathcal{A}}$ ve $g = \mathbf{1}_{\mathcal{B}}$ alın; o zaman $fg = \mathbf{1}_{\mathcal{A} \cap \mathcal{B}}$ olur. @eq:corr-kleitman için, $\mu_p(\mathcal{A}) = |\mathcal{A}|/2^n$ olacak biçimde her $p_i = 1/2$ alın ve $4^n$ ile çarpın.
:::

::: lean thm:corr-harris
:::

@fig:corr-harris iki adımı gösteriyor. Birincisi teoremi her yarıda kullanır. İkincisi, iki yarının $f$ ve $g$ için aynı sırada olan beklenen değerlerini karşılaştırır. $n = 1$ için birinci adım bir eşitliktir ve ikincisi ispatın tamamıdır: $\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g] = p_1 (1 - p_1) \big(f(\{1\}) - f(\emptyset)\big)\big(g(\{1\}) - g(\emptyset)\big)$.

::: figure fig:corr-harris {fig=d4-corr-harris width=1}
Düzgün ölçü altında $n = 3$ için tümevarım adımı. Soldaki eşkenar dörtgen $3$'ü içermeyen kümeleri, sağdaki aynı kümelerin $3$ eklenmiş hâlini içerir ve kesikli bir çizgi $S$'yi $S \cup \{3\}$'e bağlar. Her nokta $(f, g)$'yi gösterir; $f$, $\{1\}$ ile $\{2, 3\}$'ün ürettiği yukarı kümenin, $g$ ise en az iki elemanı olan kümelerin göstergesidir. Burada $\mathbb{E}'[f_0] = 1/2$, $\mathbb{E}'[g_0] = 1/4$ ve $\mathbb{E}'[f_1] = \mathbb{E}'[g_1] = 3/4$'tür ve iki adım $\mathbb{E}[fg] = 1/2 \ge 11/32 \ge 5/16 = \mathbb{E}[f] \, \mathbb{E}[g]$ biçimindedir.
:::

Artan bir fonksiyon ile azalan bir fonksiyon için eşitsizlik ters yöndedir.

::: proposition prop:corr-decreasing (Artan bir fonksiyon ile azalan bir fonksiyon)
$\mu_p$, @thm:corr-harris teoremindeki gibi, $f$ artan ve $g$ azalan olsun. O zaman $\mathbb{E}[fg] \le \mathbb{E}[f] \, \mathbb{E}[g]$. Özel olarak, bir $\mathcal{A}$ yukarı kümesi ve bir $\mathcal{D}$ aşağı kümesi için $\mu_p(\mathcal{A} \cap \mathcal{D}) \le \mu_p(\mathcal{A}) \, \mu_p(\mathcal{D})$ olur.
:::

::: proof
$-g$ fonksiyonu artandır, dolayısıyla @thm:corr-harris $\mathbb{E}[f \cdot (-g)] \ge \mathbb{E}[f] \, \mathbb{E}[-g]$ verir. $-1$ ile çarpın. Aileler için $f = \mathbf{1}_{\mathcal{A}}$ ve $g = \mathbf{1}_{\mathcal{D}}$ alın.
:::

::: lean prop:corr-decreasing
:::

Bu, @fig:corr-opening içindeki resmi açıklar.

::: pitfall pit:corr-not-increasing (Monoton olmayan bir aile)
Harris eşitsizliği, iki ailenin de aynı yönde monoton olmasını gerektirir. $\mathcal{P}([2])$ üzerindeki düzgün ölçü altında, $1, 2$ noktalarından tam olarak birini içeren kümelerin $\mathcal{A}$ ailesi için $\mu(\mathcal{A}) = 1/2$'dir. $\mathcal{B} = \{[2]\}$ yukarı kümesi için $\mu(\mathcal{B}) = 1/4$'tür, ama $\mathcal{A} \cap \mathcal{B} = \emptyset$'dir.
:::

## Çok sayıda artan olay

Yukarı kümelerin kesişimleri yukarı kümedir, dolayısıyla teorem çok sayıda olaya genişler.

::: corollary cor:corr-harris-product (Çok sayıda artan olay)
$\mu_p$, @thm:corr-harris teoremindeki gibi, $k \ge 1$ ve $\mathcal{A}_1, \dots, \mathcal{A}_k$, $[n]$'nin alt kümelerinden oluşan yukarı kümeler olsun. O zaman
$$ \mu_p\Big( \bigcap_{i=1}^{k} \mathcal{A}_i \Big) \ge \prod_{i=1}^{k} \mu_p(\mathcal{A}_i) \quad \text{ve} \quad \mu_p\Big( \bigcap_{i=1}^{k} \mathcal{A}_i^c \Big) \ge \prod_{i=1}^{k} \big( 1 - \mu_p(\mathcal{A}_i) \big) , $$ {#eq:corr-harris-product}
burada $\mathcal{A}_i^c = \mathcal{P}([n]) \setminus \mathcal{A}_i$'dir. Birinci eşitsizlik aşağı kümeler için de geçerlidir.
:::

::: proof
$k$ üzerinde tümevarım kullanırız; $k = 1$ için ikisi de eşitliktir. $k \ge 2$ olsun. $\mathcal{B} = \mathcal{A}_1 \cap \dots \cap \mathcal{A}_{k-1}$ ailesi bir yukarı kümedir, dolayısıyla @thm:corr-harris $\mu_p(\mathcal{B} \cap \mathcal{A}_k) \ge \mu_p(\mathcal{B}) \, \mu_p(\mathcal{A}_k)$ verir. Tümevarım varsayımı $\mu_p(\mathcal{B})$'yi alttan sınırlar. Aşağı kümelerin kesişimleri aşağı küme olduğundan aynı adımlar aşağı kümeler için de işler. $\mathcal{A}_i^c$ tümleyenleri, $\mu_p(\mathcal{A}_i^c) = 1 - \mu_p(\mathcal{A}_i)$ olan aşağı kümelerdir ve bu ikinci eşitsizliği verir.
:::

::: lean cor:corr-harris-product
:::

İkinci eşitsizlik, $\mathcal{A}_i$'lerden hiçbirinin gerçekleşmemesi olasılığını alttan sınırlar. Yerel lemmadan (@thm:lll-general) farklı olarak, bağımlılıklar üzerinde hiçbir koşul gerektirmez. Bölüm 9 onu Janson eşitsizliğiyle birlikte kullanır.

::: example ex:corr-no-triangle (G(6, 1/2)'de üçgen olmaması)
$\binom{6}{3} = 20$ köşe üçlüsünün her biri için $\mathcal{A}_i$, üçlünün $G(6, 1/2)$'nin bir üçgenini oluşturması olayı olsun. Her $\mathcal{A}_i$ artandır ve olasılığı $1/8$'dir. @cor:corr-harris-product gereğince çizgede en az $(7/8)^{20} \approx 0.069$ olasılıkla hiç üçgen yoktur. @ex:corr-g6 örneğinden gelen kesin değer $1 - 26\,979/32\,768 = 5789/32\,768 \approx 0.177$'dir. Olaylar bağımsız değildir: ortak bir ayrıtı olan iki üçgenin birlikte bulunması daha olasıdır.
:::

## Bir programla kesin beklenen değerler

Küçük $n$ için bir program @eq:corr-harris eşitsizliğini, $2^n$ kümenin hepsi üzerinden bir toplamla kesin olarak kontrol edebilir. Program bir kümeyi bir bit maskesi olarak saklar; $i$ biti $i + 1$ noktası içindir. Bir fonksiyon $2^n$ sayılık, bir aile ise $2^n$ doğruluk değerlik bir listedir.

::: algorithm alg:corr-exact-mean (Bütün alt kümeler üzerinden kesin beklenen değerler)
1. boş kümenin ağırlığını $1$ alarak başlayın
2. sırayla her $i$ noktası için, $i$'den önceki noktalardan oluşan her $S$ kümesinin yerine iki küme koyun: ağırlığı $1 - p_i$ ile çarpılmış $S$ ve ağırlığı $p_i$ ile çarpılmış $S \cup \{i\}$
3. ağırlıkların $f$ ile, $g$ ile ve $fg$ ile çarpımlarını $2^n$ kümenin hepsi üzerinden toplayın
4. $\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g]$'yi döndürün
:::

@eq:corr-product gereğince, $i$ noktasının adımından sonra ağırlıklar, ilk noktaların alt kümeleri üzerindeki çarpım ölçüsüdür. İş $2^n$ mertebesindedir.

```go file=examples/D4/correlation/correlation.go region=product-weights
w := make([]float64, 1<<len(p))
w[0] = 1
for i, q := range p {
    for s := 0; s < 1<<i; s++ { // the sets inside {0, ..., i-1}
        w[s|1<<i] = w[s] * q // the same set with i added
        w[s] *= 1 - q        // the same set without i
    }
}
```

Teoremi test etmek için rastgele yukarı kümelere gerek vardır. Basit bir yol, birkaç rastgele kümeyi ve onların üstündeki bütün kümeleri alır.

::: algorithm alg:corr-random-upset (Rastgele minimal elemanlardan rastgele bir yukarı küme)
1. her nokta her kümede, birbirinden bağımsız olarak $q$ olasılıkla bulunmak üzere $k$ rastgele küme çekin ve bunları işaretleyin
2. her $i$ noktası için ve $i$'yi içeren her $S$ kümesi için, bit maskesinin artan sırasında: $S \setminus \{i\}$ işaretliyse $S$'yi işaretleyin
3. işaretli kümelerin ailesini döndürün
:::

$|I|$ üzerinde tümevarımla, 2. adım $I$'nın noktalarını işledikten sonra bir küme ancak ve ancak çekilmiş bir kümeyi içeriyor ve ondan yalnızca $I$'nın noktalarında farklıysa işaretlidir. Demek ki sonuç, çekilen kümelerin ürettiği yukarı kümedir. $k \le 0$ için aile boştur.

```go file=examples/D4/correlation/correlation.go region=random-upset
up := make([]bool, 1<<n)
for j := 0; j < k; j++ {
    s := 0 // a random set, as a bitmask
    for i := 0; i < n; i++ {
        if rng.Float64() < q {
            s |= 1 << i
        }
    }
    up[s] = true
}
for i := 0; i < n; i++ {
    for s := range up {
        if s&(1<<i) != 0 && up[s&^(1<<i)] {
            up[s] = true // s holds a smaller set of the family
        }
    }
}
```

@fig:corr-exact içindeki resimde bir fark, örneğin çekilen bir küme boş olduğunda $0$'dır, çünkü o zaman bir yukarı küme $\mathcal{P}([10])$'un tamamıdır. Paketin testi, her biri rastgele bir çarpım ölçüsü altında $1000$ rastgele yukarı küme çifti çeker ve her farkın en az $-10^{-12}$ olduğunu kontrol eder; bu, yuvarlamaya yer bırakır.

::: figure fig:corr-exact {fig=d4-corr-exact width=1}
$k$, $\{1, \dots, 8\}$ üzerinde düzgün dağılımlı ve $q = 0.3$ olmak üzere, $[10]$'un alt kümelerinden oluşan ve @alg:corr-random-upset algoritmasıyla elde edilen iki yüz rastgele $\mathcal{A}, \mathcal{B}$ yukarı küme çifti (tohum 8). Bir noktanın apsisi $\mu(\mathcal{A}) \, \mu(\mathcal{B})$, ordinatı $\mu(\mathcal{A} \cap \mathcal{B})$'dir; ikisi de düzgün ölçü altında kesin olarak hesaplanmıştır. Hiçbir nokta köşegenin altında değildir; $49$ fark $0$'dır ve en büyüğü $3/16$'dır.
:::

::: check chk:corr-harris
1. @thm:corr-harris teoreminin ispatı, ölçünün bir çarpım olduğunu nerede kullanıyor?
2. $n = 2$, $\mathcal{A} = \{S : 1 \in S\}$ ve $\mathcal{B} = \{S : 2 \in S\}$ için @eq:corr-kleitman eşitsizliğini kontrol edin. Ne zaman bir eşitliktir?
3. $G(n, p)$'de “çizge bağlantılıdır” ve “çizgede üçgen yoktur” olayları pozitif mi, negatif mi korelasyonludur?
:::

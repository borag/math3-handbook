---
title: "Kaydırmalar"
source: content/N16-ergodic-theory/01-measure-preserving/04-mps-shifts.md
source_hash: "c71ca82f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir madenî parayı tekrar tekrar atın ve sonuçları yazın. Bir gün geçtiğinde liste bir yer sonra başlar ve dağılımı aynıdır. Bu, ölçü koruyan bir dönüşümdür.

$\Sigma_k$, sembolleri $\{0, \dots, k - 1\}$ içinde olan $x = (x_0, x_1, x_2, \dots)$ dizilerinin uzayı olsun. $\Sigma_k^{\pm}$, iki yönlü $(x_i)_{i \in \mathbb{Z}}$ dizilerinin uzayı olsun. [[shift-map|Kaydırma]] her ikisinde de $(\sigma x)_i = x_{i+1}$'dir. Bir $w = w_0 w_1 \dots w_{n-1}$ kelimesi için $[w]$ [[cylinder-set|silindiri]], $0 \le i < n$ için $x_i = w_i$ olan $x$'lerin kümesidir. Her iki uzay da kompakt ve metriktir. $\Sigma_k$'de iki silindir ya ayrıktır ya da biri ötekini içerir. Demek ki silindirler ve $\emptyset$ bir π-sistemi oluşturur ve Borel kümelerini üretirler.

::: lemma lem:mps-cylinders (Silindirlerin değerlerinden bir ölçü)
Uzunluğu en az $1$ olan her $w$ kelimesi için $c(w) \ge 0$ bir sayı olsun ve şunlar sağlansın:
$$ \sum_j c(j) = 1 \qquad \text{ve} \qquad \sum_j c(wj) = c(w) \text{, şu kelimelerin her biri için: } w . $$ {#eq:mps-right-sum}

1. $\Sigma_k$ üzerinde, her $w$ için $\mu[w] = c(w)$ olan tek bir $\mu$ olasılığı vardır.
2. Kaydırma, ancak ve ancak her $w$ için $\sum_j c(jw) = c(w)$ ise $\mu$'yü korur.
3. Bu durumda $\Sigma_k^{\pm}$ üzerinde, kaydırmanın koruduğu ve her $[w]$ üzerindeki değeri $c(w)$ olan tek bir olasılık vardır.
:::

::: proof
1. $n \ge 1$ için $\nu_n$, $\mathbb{R}^n$ üzerinde, uzunluğu $n$ olan her $w$ kelimesi için $w$ noktasına $c(w)$ kütlesini veren olasılık olsun. @eq:mps-right-sum gereğince bu olasılıklar tutarlıdır ve @thm:indep-kolmogorov-extension, gerçek sayı dizilerinin uzayı üzerinde bir olasılık verir. Hemen hemen kesin olarak her koordinat bir semboldür, dolayısıyla ölçü $\Sigma_k$ üzerinde yaşar. Teklik @thm:salg-uniqueness teoreminden çıkar.
2. $\sigma^{-1}[w]$ kümesi, $[jw]$ silindirlerinin ayrık birleşimidir. Demek ki $\sigma$, ancak ve ancak $\sum_j c(jw) = c(w)$ ise bütün silindirlerin ölçülerini korur ve gerisini @prop:mps-pi-system yapar.
3. İki toplam, uzunluğu $2n + 1$ olan $w$'ler için $c(w)$ sayılarının, $n = 0, 1, 2, \dots$ olmak üzere $x_{-n}, \dots, x_n$ koordinatları için tutarlı dağılımlar verdiğini gösterir. Koordinatları $0, -1, 1, -2, 2, \dots$ sırasıyla yazın ve genişleme teoremini uygulayın. Elde ettiğimiz ölçüde $x_s = w_0, \dots, x_{s+n-1} = w_{n-1}$ olayının ölçüsü her $s \in \mathbb{Z}$ için $c(w)$'dir. Bu olaylar, $\emptyset$ ve bütün uzayla birlikte, Borel kümelerini üreten bir π-sistemi içerir: $-n$'den $n$'ye kadar bütün sembolleri belirleyen olaylar. Demek ki kaydırma ölçüyü korur ve ölçü biriciktir.
:::

::: definition def:mps-bernoulli (Bernoulli kaydırması)
$p = (p_0, \dots, p_{k-1})$ bir olasılık vektörü olsun. $\mu_p[w] = p_{w_0} p_{w_1} \cdots p_{w_{n-1}}$ olan $\mu_p$ olasılığı sembolleri, her birinin dağılımı $p$ olacak biçimde bağımsız kılar. $(\Sigma_k, \mu_p, \sigma)$ sistemi, $p$'nin tek yönlü **Bernoulli kaydırması**dır (Bernoulli shift). $\Sigma_k^{\pm}$ üzerinde ise iki yönlü olanıdır.
:::

@lem:mps-cylinders içindeki iki toplam da $c(w) \sum_j p_j = c(w)$'dir. İki yönlü kaydırma bir homeomorfizmadır, dolayısıyla sistemi tersinirdir. $p_0 > 0$ ve $p_1 > 0$ olduğunu varsayın. O zaman tek yönlü kaydırma tersinir değildir. $\mu_p(X') = 1$ ise hemen hemen her $y$ için $0y$ ve $1y$ dizilerinin ikisi de $X'$'dedir ve kaydırma ikisini de $y$'ye gönderir.

::: definition def:mps-markov (Markov kaydırması)
$P$ bir $k \times k$ stokastik matris olsun: $P_{ij} \ge 0$'dır ve her satırın toplamı $1$'dir. Bir $p$ olasılık vektörü için $\mu_{p,P}$, $\Sigma_k$ üzerinde şu eşitliği sağlayan olasılık olsun:
$$ \mu_{p,P}[w] = p_{w_0} P_{w_0 w_1} P_{w_1 w_2} \cdots P_{w_{n-2} w_{n-1}} . $$ {#eq:mps-markov}
$\pi$ bir durağan dağılım olsun, yani $\pi P = \pi$ olsun. $(\Sigma_k, \mu_{\pi,P}, \sigma)$ sistemi, $P$ ve $\pi$'nin **Markov kaydırması**dır (Markov shift).
:::

Bu, başlangıç dağılımı $p$ ve geçiş matrisi $P$ olan Markov zincirinin dağılımıdır. $P$'nin her satırı $p$ ise bu, $p$'nin Bernoulli kaydırmasıdır. İndirgenemez bir $P$ matrisinin tek bir durağan dağılımı vardır ve bunun bütün elemanları pozitiftir (@thm:stationary-exists-unique). A1'de stokastik bir matrisin sütunlarının toplamı $1$'dir (@def:steady-state), dolayısıyla onun matrisleri bizimkilerin devrikleridir.

::: theorem thm:mps-stationary (Durağan dağılımlar ve değişmez dağılımlar)
$P$ bir stokastik matris ve $p$ bir olasılık vektörü olsun. Kaydırma, ancak ve ancak $pP = p$ ise $\mu_{p,P}$'yi korur.
:::

::: proof
$P$'nin satırlarının toplamı $1$'dir, dolayısıyla @eq:mps-right-sum geçerlidir. Bir $w$ kelimesi için
$$ \sum_j \mu_{p,P}[jw] = \Big( \sum_j p_j P_{j w_0} \Big) P_{w_0 w_1} \cdots P_{w_{n-2} w_{n-1}} . $$
$pP = p$ ise parantez içindeki toplam $p_{w_0}$'dır ve sağ taraf $\mu_{p,P}[w]$'dir. @lem:mps-cylinders gereğince kaydırma ölçüyü korur. Tersine, kaydırma onu korusun. Uzunluğu $1$ olan $w = i$ kelimesi $(pP)_i = p_i$ verir.
:::

::: example ex:mps-markov (İki durum)
$P$'nin satırları $(0.9, 0.1)$ ve $(0.5, 0.5)$ olsun. $\pi P = \pi$ denklemi $0.1 \, \pi_0 = 0.5 \, \pi_1$ verir, dolayısıyla $\pi = (\frac56, \frac16)$'dır. $010$'ın silindirinin ölçüsü $\frac56 \cdot \frac1{10} \cdot \frac12 = \frac1{24}$'tür. @fig:mps-markov uzunluğu $3$ olan bütün kelimeleri gösterir.

```go file=examples/N16/systems/systems.go region=cylinder
// Cylinder returns the measure of the cylinder [w] of the Markov shift.
func Cylinder(pi []float64, p [][]float64, w []int) float64 {
    c := pi[w[0]]
    for i := 1; i < len(w); i++ {
        c *= p[w[i-1]][w[i]]
    }
    return c
}
```
:::

::: figure fig:mps-markov {fig=n16-mps-markov width=0.95}
@ex:mps-markov örneğinin zinciri. Solda: geçiş olasılıklarıyla birlikte çizgesi. Sağda: uzunluğu $3$ olan silindirlere kesilmiş birim kare. Bir kutunun alanı, silindirinin ölçüsüdür.
:::

## Para atışlarından ikiye katlama dönüşümüne

$x \in \Sigma_2$ için $h(x) = \sum_{i \ge 0} x_i 2^{-i-1} \bmod 1$, yani çemberin ikili basamakları $x$ olan noktası olsun.

::: proposition prop:mps-digits (Basamaklar)
$\mu$, $(\frac12, \frac12)$'nin tek yönlü Bernoulli kaydırmasının ölçüsü ve $T$ ikiye katlama dönüşümü olsun. O zaman $h \circ \sigma = T \circ h$ ve $h_*\mu = m$'dir. Bir yerden sonra sabit olan dizilerin sayılabilir kümesinin dışında $h$ birebirdir.
:::

::: proof
$2 \sum_i x_i 2^{-i-1} = x_0 + \sum_i x_{i+1} 2^{-i-1}$ eşitliğinden $T(h(x)) = h(\sigma x)$ elde ederiz. $0 \le a < 2^n$ olmak üzere $J = [a 2^{-n}, (a+1) 2^{-n})$ olsun ve $w$, $a$'nın $n$ ikili basamağının kelimesi olsun. $h^{-1}(J)$ kümesi $[w]$'den en çok iki dizide farklıdır ve tek tek dizilerin ölçüsü $0$'dır. Demek ki $\mu(h^{-1}J) = 2^{-n} = m(J)$'dir. Bu aralıklar ve $\emptyset$, Borel kümelerini üreten bir π-sistemi oluşturur ve @prop:mps-pi-system $h_*\mu = m$ verir. İkili açılımı iki tane olan bir nokta $a / 2^n$ biçimindedir ve iki açılımı da bir yerden sonra sabittir.
:::

Demek ki ikiye katlama dönüşümü ile para atışı kaydırması, sıfır ölçülü kümeler farkıyla aynı sistemdir. Bölüm 9 böyle sistemlere izomorf der.

::: check chk:mps-shifts
1. @ex:mps-markov örneğinin matrisi ve $p = (1, 0)$ için $\mu_{p,P}(\sigma^{-1}[0])$'ı bulun.
2. Birden çok durağan dağılımı olan bir $2 \times 2$ stokastik matris verin.
3. $h$, $(1, 0)$'ın Bernoulli kaydırmasından $[0, 1)$ üzerinde hangi olasılığı yapar? İkiye katlama dönüşümü bunu korur mu?
:::

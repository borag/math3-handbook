---
title: Barisentrik formül
source: content/C1-numerical-analysis/03-interpolation/02-itp-barycentric.md
source_hash: "c6fc8d0d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lagrange biçimi @eq:itp-lagrange-form, her $x$ noktası için $n$ çarpanlı $n$ çarpım gerektirir, yani $O(n^2)$ işlem ister. Terimleri büyüktür ve her iki işarette de olur. Aynı formülde küçük bir değişiklik, her nokta için $O(n)$ işlem ister, bir düğüm eklemeyi ucuzlatır ve kayan nokta aritmetiğinde kararlıdır. Bu değişiklik tek bir polinoma dayanır.

## Düğüm polinomu ve ağırlıklar

::: definition def:itp-node-polynomial (Düğüm polinomu ve barisentrik ağırlıklar)
$x_0, \dots, x_n$ düğümlerinin **düğüm polinomu** (node polynomial) şudur:
$$ \ell(x) = (x - x_0)(x - x_1) \cdots (x - x_n) . $$
Barisentrik ağırlıklar şu sayılardır:
$$ w_j = \frac{1}{\prod_{k \ne j} (x_j - x_k)} = \frac{1}{\ell'(x_j)} \qquad (j = 0, \dots, n) . $$ {#eq:itp-weights}
:::

::: lean def:itp-node-polynomial
:::

Düğüm polinomunun derecesi $n + 1$'dir ve sıfır yerleri tam olarak düğümlerdir. $w_j$'nin iki biçimi birbirine eşittir, çünkü $\ell'(x_j)$, $\ell$'nin $x - x_j$ dışındaki çarpanlarının çarpımının $x_j$'deki değeridir. $\ell(x)/(x - x_j) = \prod_{k \ne j} (x - x_k)$ olduğundan Lagrange tabanı şudur:
$$ \ell_j(x) = \ell(x) \frac{w_j}{x - x_j} \qquad (x \ne x_j) . $$ {#eq:itp-lj-from-ell}

::: example ex:itp-weights (Üç düğümün ağırlıkları)
$0, 1, 3$ düğümleri için: $w_0 = 1/((0 - 1)(0 - 3)) = 1/3$, $w_1 = 1/((1 - 0)(1 - 3)) = -1/2$ ve $w_2 = 1/((3 - 0)(3 - 1)) = 1/6$.
:::

## İki barisentrik biçim

::: proposition prop:itp-barycentric (Barisentrik formül)
$p \in \mathcal{P}_n$ polinomu, $x_0, \dots, x_n$ düğümlerinde $f_0, \dots, f_n$ değerlerini interpole etsin. Düğüm olmayan $x$ için
$$ p(x) = \ell(x) \sum_{j = 0}^{n} \frac{w_j}{x - x_j} f_j \qquad \text{ve} \qquad p(x) = \frac{\displaystyle \sum_{j = 0}^{n} \frac{w_j}{x - x_j} f_j}{\displaystyle \sum_{j = 0}^{n} \frac{w_j}{x - x_j}} . $$ {#eq:itp-bary}
:::

::: proof
İlk biçim, @eq:itp-lj-from-ell ile birlikte yazılmış @eq:itp-lagrange-form formülüdür. Bunu kendi interpolasyon polinomu olan $1$ sabitine uygulayın: $1 = \ell(x) \sum_j w_j/(x - x_j)$. İlk biçimi buna bölünce $\ell(x)$ sadeleşir.
:::

::: lean prop:itp-barycentric
:::

İlk biçim değiştirilmiş Lagrange formülüdür. İkincisi **barisentrik formül** (barycentric formula) adını taşır, çünkü $p(x)$, toplamı 1 olan ağırlıklarla $f_j$ değerlerinin ağırlıklı ortalamasıdır. İkinci biçimde ağırlıklar bir oran içinde yer alır, bu yüzden bütün $w_j$'lerin ortak çarpanı sadeleşir. Ağırlıklar bir kez $O(n^2)$ işlem tutar, sonra $p$'nin her değeri yaklaşık $5n$ işlem tutar. Yeni bir $x_{n + 1}$ düğümü $O(n)$ işlem tutar: her $w_j$'yi $x_j - x_{n + 1}$'e bölün ve $w_{n + 1}$'i hesaplayın.

```go file=examples/C1/interp/interp.go region=weights
w := make([]float64, len(x))
for j := range x {
    p := 1.0
    for k := range x {
        if k != j {
            p *= x[j] - x[k]
        }
    }
    w[j] = 1 / p
}
return w
```

```go file=examples/C1/interp/interp.go region=barycentric
num, den := 0.0, 0.0
for j := range x {
    d := t - x[j]
    if d == 0 {
        return f[j] // t is a node
    }
    num += w[j] / d * f[j]
    den += w[j] / d
}
return num / den
```

`d == 0` testi, bir düğümde veriyi döndürür. Bir düğümün yakınında formül özen gerektirmez: payın içindeki büyük $w_j f_j/(x - x_j)$ terimi ile paydanın içindeki $w_j/(x - x_j)$ terimi aynı yuvarlama hatasını taşır ve bu hata oranda sadeleşir.

::: example ex:itp-bary-eval (Barisentrik formül elle)
@ex:itp-weights içindeki $0, 1, 3$ düğümlerini, $1, 3, 1$ değerlerini ve $x = 2$'yi alın. $w_j/(x - x_j)$ oranları $\frac{1}{6}$, $-\frac{1}{2}$ ve $-\frac{1}{6}$'dır ve toplamları $-\frac{1}{2}$'dir. Pay $\frac{1}{6} - \frac{3}{2} - \frac{1}{6} = -\frac{3}{2}$ olur, yani $p(2) = 3$. Gerçekten de $p(x) = 1 + 3x - x^2$.
:::

Bir karşı örnek: @eq:itp-weights içindeki ağırlıklarla orantılı olmayan ağırlıklarla @eq:itp-bary içindeki ikinci biçim düğümlerde yine $f_j$ değerlerini alır, ama bir polinom değil, bir rasyonel fonksiyondur. $0, 1, 3$ düğümleri, $1, -1, 1$ ağırlıkları ve $f = 1$ verisi için sonuç $1$'dir. $f_j = x_j$ verisi için sonuç $x$ değil, $2x^2/(x^2 - 2x + 3)$ olur. Berrut ve Trefethen [@berrut2004] bu tür rasyonel interpolasyon fonksiyonlarını anlatır.

## Eşit aralıklı düğümler

::: proposition prop:itp-weights-equispaced (Eşit aralıklı düğümler için ağırlıklar)
$x_j = a + jh$, $j = 0, \dots, n$ düğümleri için
$$ w_j = \frac{(-1)^{n - j}}{h^{n} \, n!} \binom{n}{j} . $$
:::

::: proof
$\prod_{k \ne j} (x_j - x_k) = h^{n} \prod_{k < j} (j - k) \prod_{k > j} (j - k) = h^{n} \, j! \, (-1)^{n - j} (n - j)!$.
:::

::: lean prop:itp-weights-equispaced
:::

$1/(h^n n!)$ ortak çarpanı ikinci biçimde sadeleşir, dolayısıyla $(-1)^j \binom{n}{j}$ ağırlıkları da iş görür. Bunların büyüklükleri $1$ ile yaklaşık $2^n/\sqrt{n}$ arasında değişir. @sec:itp-runge, eşit aralıklı düğümlerin kötü sonuç vermesinin nedeninin bu büyüklük oranı olduğunu gösterir.

## Kararlılık

N. Higham, her iki biçimin de kayan nokta aritmetiğinde kararlı olduğunu ispatladı [@higham2004]. İlk biçim geriye doğru kararlıdır: hesaplanan değer, $f_j (1 + \delta_j)$ verisinin kesin interpolasyon polinomudur ve $\lvert \delta_j \rvert$ en çok $n u$'nun küçük bir katıdır. İkinci biçim ileri kararlıdır: hatası en çok $n u \Lambda_n \max_j \lvert f_j \rvert$ mertebesindedir. Burada $\Lambda_n$, @sec:itp-runge içindeki Lebesgue sabitidir. Chebyshev noktalarında $\Lambda_n$ küçüktür, bu yüzden ikinci biçim uygulamada kullanılan her derece için doğru sonuç verir.

::: pitfall pit:itp-weight-overflow
Büyük $n$ için @eq:itp-weights içindeki ağırlıklar taşabilir ya da alttan taşabilir: $[0, 1]$ aralığındaki 1000 düğüm için her çarpımın 1'in altında 999 çarpanı vardır. Aralığı yaklaşık 4 uzunluğuna ölçekleyin ya da yalnızca ağırlıkların oranlarının önem taşıdığı @prop:itp-weights-equispaced ve @sec:itp-runge içindeki kapalı biçimleri kullanın.
:::

::: check chk:itp-barycentric
1. $-1, 1$ düğümlerinin $\ell$ polinomunu ve ağırlıklarını bulun ve @eq:itp-bary içindeki ikinci biçimi yazın. Bu, iki noktadan geçen doğru mudur?
2. İkinci biçimin bir değeri kaç işlem tutar ve bir düğüm eklemek kaç işlem tutar?
3. İkinci biçim, @prop:itp-weights-equispaced içindeki ağırlıklar yerine neden $(-1)^j \binom{n}{j}$ ağırlıklarını kullanabilir?
:::

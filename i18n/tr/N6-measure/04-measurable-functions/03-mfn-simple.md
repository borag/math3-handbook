---
title: Basit fonksiyonlar
source: content/N6-measure/04-measurable-functions/03-mfn-simple.md
source_hash: "9747b512"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:mfn-opening içindeki merdivenler yalnızca sonlu sayıda değer alır. Bu tür fonksiyonlar integralin tuğlalarıdır: Bölüm 5 her birine bir alan verir, sonra limite geçer.

## Basit fonksiyonlar ve standart biçimleri

::: definition def:mfn-simple (Basit fonksiyon)
$(X, \mathcal{A})$ ölçülebilir uzayında yalnızca sonlu sayıda değer alan ölçülebilir bir $\varphi : X \to \mathbb{R}$ fonksiyonuna **basit fonksiyon** (simple function) denir. $a_1, \dots, a_k$ fonksiyonun farklı değerleri ve $A_i = \{\varphi = a_i\}$ ise şu eşitlik geçerlidir:
$$ \varphi = \sum_{i=1}^k a_i \mathbf{1}_{A_i} , $$
Burada $A_i$ kümeleri ölçülebilir ve ayrıktır, ayrıca $X$'i örter. Bu toplama **basit fonksiyonun standart biçimi** (standard form of a simple function) denir.
:::

Aynı fonksiyonun başka birçok biçimi vardır. $\mathbb{R}$ üzerinde $\varphi = \mathbf{1}_{[0, 2]} + 2 \cdot \mathbf{1}_{[1, 3]}$ fonksiyonunu alın. Bu fonksiyon $[0, 1)$ üzerinde $1$, $[1, 2]$ üzerinde $3$, $(2, 3]$ üzerinde $2$ değerini alır, başka her yerde $0$'dır. Bu yüzden standart biçimi şudur:
$$ \varphi = 0 \cdot \mathbf{1}_{(-\infty, 0) \cup (3, \infty)} + 1 \cdot \mathbf{1}_{[0, 1)} + 2 \cdot \mathbf{1}_{(2, 3]} + 3 \cdot \mathbf{1}_{[1, 2]} . $$
Genel olarak, ölçülebilir $E_j$ kümeleriyle yazılan $\sum_{j=1}^m c_j \mathbf{1}_{E_j}$ toplamı basittir. Bu toplam @thm:mfn-operations ile ölçülebilirdir ve değerleri, $J \subseteq \{1, \dots, m\}$ olmak üzere $\sum_{j \in J} c_j$ biçimindeki $2^m$ toplamın arasındadır. Tersine, her basit fonksiyonun bir standart biçimi vardır. Basit fonksiyonların toplamları, çarpımları, maksimumları ve minimumları basittir.

Basit bir fonksiyonun basamak fonksiyonu olması gerekmez. Rasyonel sayıların $\mathbf{1}_{\mathbb{Q}}$ gösterge fonksiyonu basittir ve standart biçimi $1 \cdot \mathbf{1}_{\mathbb{Q}} + 0 \cdot \mathbf{1}_{\mathbb{R} \setminus \mathbb{Q}}$ olur, ama bir aralık üzerinde ona eşit olan hiçbir basamak fonksiyonu yoktur.

## Basamaklı yaklaşım

$y \in [0, \infty]$ ve $n \ge 1$ için $s_n(y)$, $y$'den büyük olmayan en büyük $2^{-n}$ katı olsun ve $n$'de kesilsin:
$$ s_n(y) = \min\big(n, \ 2^{-n} \lfloor 2^n y \rfloor\big), \qquad s_n(\infty) = n . $$
$y = 0.7$ için $s_1 = 0.5$, $s_2 = 0.5$ ve $s_3 = 0.625$ bulunur. $y = 2.5$ için $s_1 = 1$, $s_2 = 2$ ve $s_3 = 2.5$ bulunur. Burada $n$'deki kesme $n = 1, 2$ için etkilidir.

::: theorem thm:mfn-simple-approx (Basit fonksiyonlarla yaklaşım)
$f : X \to [0, \infty]$ ölçülebilir olsun ve $\varphi_n = s_n \circ f$ alalım. O zaman her $\varphi_n$ basittir ve şunlar geçerlidir:
$$ 0 \le \varphi_1 \le \varphi_2 \le \dots \le f , \qquad \varphi_n(x) \to f(x) \text{ şu noktaların her biri için: } x . $$
Bir gerçek $M$ için $f \le M$ olan her küme üzerinde yakınsaklık düzgündür.
:::

::: proof
$s_n$ fonksiyonu $0 \le k \le n 2^n$ için $k 2^{-n}$ değerlerini alır. Artandır, bu yüzden @prop:mfn-continuous-borel ile Borel ölçülebilirdir ve @prop:mfn-composition ile $\varphi_n$ basittir. Açıkça yazarsak şu eşitlik elde edilir:
$$ \varphi_n = \sum_{k=0}^{n 2^n - 1} \frac{k}{2^n} \mathbf{1}_{\{k 2^{-n} \le f < (k + 1) 2^{-n}\}} + n \mathbf{1}_{\{f \ge n\}} . $$

Dizi artandır. Bir gerçek $a$ için $2 \lfloor a \rfloor \le \lfloor 2a \rfloor$ olur, çünkü $2 \lfloor a \rfloor$, $2a$'dan büyük olmayan bir tam sayıdır. $a = 2^n y$ ile bu, $2^{-n} \lfloor 2^n y \rfloor \le 2^{-n-1} \lfloor 2^{n+1} y \rfloor$ verir. Ayrıca $n \le n + 1$ olduğundan $s_n(y) \le s_{n+1}(y)$ bulunur. Tanımı gereğince $s_n(y) \le y$ olur.

$f(x) < n$ olan bir noktada kesme etkili değildir ve $0 \le f(x) - \varphi_n(x) < 2^{-n}$ olur. $f(x) < \infty$ ise bu, $n > f(x)$ olan her $n$ için geçerlidir, dolayısıyla $\varphi_n(x) \to f(x)$ olur. $f(x) = \infty$ ise $\varphi_n(x) = n \to \infty$ olur. $f \le M$ olan bir küme üzerinde, $n > M$ olan her $n$ için hata her noktada aynı anda $2^{-n}$'nin altındadır.
:::

@fig:mfn-staircase ispatın tek bir $n$ için nasıl işlediğini gösteriyor. Görüntü kümesi dilimlere ayrılır ve $\varphi_n$ her dilimin ters görüntüsü üzerinde sabittir.

::: figure fig:mfn-staircase {fig=n6-mfn-staircase width=0.95}
$[0, 3]$ üzerinde $f(x) = 1 + \sin(3x)/2 + x/4$ fonksiyonu ve yüksekliği $2^{-2}$ olan $[k/4, (k+1)/4)$ dilimleri. Eksenin altında, $k = 3, 4, \dots, 8$ için $\varphi_2 = k/4$ olan küme çizilmiştir. $\{\varphi_2 = 5/4\}$ kümesinin üç parçası vardır.
:::

Gerçek değerli ölçülebilir bir $f$ için teoremi $f^+$ ve $f^-$ üzerine uygulayın. $\varphi_n^+ - \varphi_n^-$ farkları basittir, her noktada $f$'ye yakınsar ve $|\varphi_n^+ - \varphi_n^-| \le |f|$ sağlar. Böylece her ölçülebilir fonksiyon basit fonksiyonların noktasal limitidir ve her sınırlı fonksiyon bunların düzgün limitidir.

## Merdiveni hesaplamak

`examples/N6/simple` paketindeki `Stair` fonksiyonu $s_n(y)$ değerini hesaplar. Paket, bir fonksiyonu $[0, 1]$'in $M$ eşit hücresinin orta noktalarında örnekler ve @thm:mfn-simple-approx teoreminin iki iddiasını orada kontrol eder.

::: algorithm alg:mfn-staircase (Bir fonksiyonun bir ızgara üzerindeki merdivenleri)
1. girdi: $x_1, \dots, x_M$ noktalarında $f \ge 0$ değerleri ve en büyük adım $N$
2. $n = 1, \dots, N$ için:
3. | her noktada $\varphi_n(x_i) = \min(n, 2^{-n} \lfloor 2^n f(x_i) \rfloor)$ olsun
4. | $\varphi_0 = 0$ ile $\varphi_{n-1}(x_i) \le \varphi_n(x_i) \le f(x_i)$ eşitsizliğini test edin
5. | $f(x_i) < n$ olan yerlerde $f(x_i) - \varphi_n(x_i) \le 2^{-n}$ eşitsizliğini test edin
:::

Adım 3 şudur:

```go file=examples/N6/simple/simple.go region=stair
if y >= float64(n) {
    return float64(n)
}
step := math.Ldexp(1, -n) // 2^-n
return step * math.Floor(y/step)
```

Testler, $M = 1000$ ve $N = 12$ ile $\sqrt{x}$, $1/x$, $1 + \sin(20 x)$ ve $\lfloor 3x \rfloor$ için kontrolleri çalıştırır. $f(x) = 1/x$ için ayrıca $f - \varphi_n > 2^{-n}$ olan kümenin ölçüsünü de bulurlar. Bu küme $1/x > n + 2^{-n}$ olan kümedir ve ölçüsü $1/(n + 2^{-n})$'dir. Ölçü $0$'a yakınsar ama yakınsaklık düzgün değildir, çünkü $f$ sınırlı değildir.

::: check chk:mfn-simple
1. $\varphi = 3 \cdot \mathbf{1}_{[0, 2]} - \mathbf{1}_{[1, 4]}$ fonksiyonunu standart biçimde yazın.
2. $[0, 3]$ üzerinde $f(x) = x$ için $\varphi_1$ ve $\varphi_2$ fonksiyonlarını çizin.
3. Teoremde yalnızca $\varphi_n \to f$ değil, $\varphi_n \le f$ de neden gereklidir?
:::

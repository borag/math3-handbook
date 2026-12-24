---
title: Cebirsel olmayan bir sayı
source: content/T8-diophantine-approximation/03-liouville-e-pi/01-dliu-opening.md
source_hash: "de2befee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1844'te Liouville, $0$ polinomu dışında tam sayı katsayılı hiçbir polinomun kökü olmadığı ispatlanan ilk sayıları verdi. En iyi bilinen örnek şudur:
$$ L = \sum_{k=1}^{\infty} 10^{-k!} = 0.110001000000000000000001000\dots $$
İspat A5'tedir ve iki parçadan oluşur. $\alpha$, derecesi $d$ olan gerçek bir cebirsel sayı ise, $\alpha$'ya bağlı öyle bir $c > 0$ sabiti vardır ki bütün $p/q \neq \alpha$ kesirleri için $\lvert\alpha - p/q\rvert \geq c/q^d$ olur (@thm:aclo-liouville). Ama $L$'nin ondalık basamaklarını uzun bir sıfır dizisinden önce kesersek, paydası $q_n = 10^{n!}$ olan ve hatası $2/q_n^{n+1}$ değerinin altında kalan bir kesir elde ederiz (@ex:aclo-liouville-constant). Hiçbir $d$ ve $c$, bunun bütün $n$ değerleri için olmasına izin vermez. Demek ki $L$ bir [[transcendental-number]]dır.

Her $n \geq 1$ için $0 < \lvert\xi - p/q\rvert < q^{-n}$ olacak şekilde $p$ ve $q \geq 2$ tam sayıları varsa, $\xi$ gerçek sayısı bir [[liouville-number]]dır (@def:aclo-liouville). @fig:dliu-constant, $L$'nin neden böyle bir sayı olduğunu gösterir. Bu sayı bu test için kurulmuştur.

## Test $e$ için başarısız olur

$e$ ve $\pi$ de bu testi geçer mi? $e$ için cevap hayırdır. Bölüm 2, $\mu(e) = 2$ irrasyonellik üssünü buldu (@ex:dcfr-exponent-e). Her $\nu > 2$ için yalnızca sonlu sayıda kesir $0 < \lvert e - p/q\rvert < q^{-\nu}$ koşulunu sağlar. $\sqrt2$ sayısının üssü de aynıdır: $2$. Demek ki bir tek sayı için en iyi kesirlerin niteliği bize $e$'nin aşkın olduğunu, $\sqrt2$'nin ise olmadığını söyleyemez. Yeni fikir, birkaç sayıya aynı anda yaklaşmaktır. $m \geq 1$ olsun ve $e, e^2, \dots, e^m$ sayılarına birlikte bakalım. Bu sayıların ortak bir paydayla iyi yaklaşımları varsa, $e$ için $m$ dereceli bir polinom denklemi tam sayılar arasında bir denkleme dönüşür.

::: proposition prop:dliu-criterion (Birkaç sayı için bir payda) {lean="none: an elementary step, used in the proofs of this chapter"}
$\xi_1, \dots, \xi_m$ gerçek sayılar, $a_0, a_1, \dots, a_m$ tam sayılar olsun. Her $\varepsilon > 0$ için şu koşulları sağlayan $q, p_1, \dots, p_m$ tam sayılarının var olduğunu varsayalım:
$$ \lvert q\xi_k - p_k\rvert < \varepsilon \quad (1 \leq k \leq m) \qquad\text{ve}\qquad a_0q + a_1p_1 + \dots + a_mp_m \neq 0 . $$
O zaman $a_0 + a_1\xi_1 + \dots + a_m\xi_m \neq 0$ olur.
:::

::: proof
Toplamın $0$ olduğunu varsayalım. Toplamı $q$ ile çarpalım ve $N = a_0q + a_1p_1 + \dots + a_mp_m$ tam sayısından çıkaralım. Bu şunu verir:
$$ N = \sum_{k=1}^{m}a_k(p_k - q\xi_k), \qquad\text{dolayısıyla}\qquad \lvert N\rvert \leq \varepsilon\sum_{k=1}^{m}\lvert a_k\rvert . $$
$\varepsilon > 0$ sayısını $\varepsilon\sum\lvert a_k\rvert < 1$ olacak şekilde seçelim. O zaman $\lvert N\rvert < 1$ olur. Ama $N$, $0$'dan farklı bir tam sayıdır; bu bir çelişkidir.
:::

İspat, tam sayılar hakkında bir olgu kullanır: $0$ ile $1$ arasında, ikisinden de farklı bir tam sayı yoktur. Bu ciltteki bütün aşkınlık ispatları bu olguya ya da onun cebirsel sayılar için olan biçimine dayanır.

$N \neq 0$ koşulu bir formalite değildir. $\xi_1 = \sqrt2$ ve $\xi_2 = 1 + \sqrt2$ olsun; böylece $1 + \xi_1 - \xi_2 = 0$ olur. Her iki hata da $\frac12$'nin altındaysa $q + p_1 - p_2 = 0$ olur. Doğru bir bağıntı için, hatalar küçük olur olmaz bu koşul sağlanmaz hâle gelmek zorundadır. Bu yüzden bir ispat, $N \neq 0$ olduğunu tam sayıların kuruluş biçiminden göstermelidir. $e$ için zor olan kısım budur ve bu işi bir asal sayı yapacaktır.

::: example ex:dliu-two-powers ($e$'nin iki kuvveti)
$q = 6272$, $p_1 = 17\,049$ ve $p_2 = 46\,344$ alalım. O zaman şunlar geçerlidir:
$$ 6272e - 17049 = 0.0636\ldots, \qquad 6272e^2 - 46344 = 0.1598\ldots $$
$\lvert a_1\rvert, \lvert a_2\rvert \leq 4$ olmak üzere $a_0 + a_1e + a_2e^2 = 0$ olduğunu varsayalım. O zaman $N = 6272a_0 + 17\,049a_1 + 46\,344a_2$ sayısı $\lvert N\rvert \leq 4(0.0637 + 0.1599) < 1$ eşitsizliğini sağlar, dolayısıyla $N = 0$ olur. Modülo $3$ hesaplarsak $6272 \equiv 2$ olur ve öbür iki sayı $3$ ile bölünür. Demek ki $3 \mid a_0$. Böylece bir satırlık aritmetik, bu büyüklükte olup $3 \nmid a_0$ koşulunu sağlayan bütün bağıntıları dışlar.
:::

Bu üç tam sayı, Hermite'in 1873'te kullandığı bir integralden gelir. @sec:dliu-hermite bu sayıları kurar, @sec:dliu-e $e$'nin aşkın olduğunu ispatlar, @sec:dliu-pi ise kuruluşu $\pi$ için değiştirir. Bundan önce Liouville'in sayılarının ne kadar özel olduğunu sorarız ve alt sınırları tanımlarız. Sonda @sec:dliu-zeta-two, $\pi$'nin de bir Liouville sayısı olmadığını ispatlar.

::: check chk:dliu-opening
1. Paydası $10^6$ olan hangi kesir $L$'ye yakındır ve hata ne kadar büyüktür?
2. Bir $\xi$ gerçek sayısı için $\mu(\xi) = 3$ olsun. @thm:aclo-liouville, $\xi$ için hangi dereceleri dışlar?
3. @prop:dliu-criterion içinde $m = 1$ ve $\xi_1$ irrasyonel olsun. Sonuç hangi $(a_0, a_1)$ için yanlıştır?
:::

---
title: "Sudan algoritması"
source: content/D5-coding-theory/13-list-decoding/04-ldec-sudan.md
source_hash: "c5eba1ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Berlekamp-Welch algoritması, her $i$ için $N(\alpha_i) = y_i E(\alpha_i)$ olan $E$ ve $N$'yi bulur (@eq:bwd-welch). $Q(x, y) = N(x) - yE(x)$ yazın. Bu, alınan bütün $(\alpha_i, y_i)$ noktalarında 0 olan iki değişkenli bir polinomdur. İleti bir çarpandır: $N = fE$, $Q = -E \cdot (y - f)$ verir. Ama $Q$'nun $y$'ye göre derecesi 1'dir, dolayısıyla yalnızca bir ileti taşıyabilir. Birkaç ileti bulmak için $y$'nin daha çok kuvvetine izin veririz.

$Q(x, f(x))$'in derecesi gerekir. $\deg f < k$ ise $x^i y^j$ tek terimlisi, derecesi en çok $i + (k - 1)j$ olan bir polinom olur. @fig:ldec-monomials içinde bu sayı en çok 12'dir.

::: definition def:ldec-weighted-degree (Ağırlıklı derece)
$k \ge 2$ olsun. $x^i y^j$ tek terimlisinin $(1, k - 1)$-**ağırlıklı derece**si (weighted degree) $i + (k - 1)j$'dir. Bir $Q(x, y) \ne 0$ polinomunun $(1, k - 1)$-ağırlıklı derecesi, $Q$'daki tek terimlilerin ağırlıklı derecelerinin en büyüğüdür. Ağırlıklı derecesi en çok $D$ olan tek terimlilerin sayısı için $N_k(D)$ yazarız.
:::

::: lean def:ldec-weighted-degree
:::

::: figure fig:ldec-monomials {fig=d5-ldec-monomials width=0.72}
$k = 4$ için, $i + 3j \le 12$ olan $x^i y^j$ tek terimlileri. Bunlardan $N_4(12) = 35$ tane vardır. Bu 32'den çoktur, dolayısıyla $\operatorname{RS}_{32}[32, 4]$ için bu tek terimlilerle bir $Q$ polinomu vardır.
:::

::: proposition prop:ldec-interpolation (İki değişkenli interpolasyon)
$k \ge 2$ ve $D \ge 0$ olsun ve $\ell = \lfloor D/(k - 1) \rfloor$ yazın.

1. Şu geçerlidir:
$$ N_k(D) = (\ell + 1)(D + 1) - \frac{(k - 1)\ell(\ell + 1)}{2} > \frac{(D + 1)^2}{2(k - 1)} . $$ {#eq:ldec-count}
2. $N_k(D) > n$ ise her $y \in \mathbb{F}_q^n$ için, ağırlıklı derecesi en çok $D$ olan ve $1 \le i \le n$ için $Q(\alpha_i, y_i) = 0$ olan bir $Q \ne 0$ polinomu vardır.
:::

::: proof
1\. madde için $a = k - 1$ olsun. $0 \le j \le \ell$ olan her $j$ için $i$, $D + 1 - aj$ tane değer alır ve $j$ üzerinden toplam, formüldür. $1 \le s \le a$ olmak üzere $D + 1 = a\ell + s$ yazın. O zaman, açılımla, $2a N_k(D) - (D + 1)^2 = a^2 \ell + 2as - s^2$'dir. $s^2 \le as$ olduğu için bu pozitiftir.

2\. madde için bilinmeyenler $Q$'nun $N_k(D)$ katsayısıdır. Her $Q(\alpha_i, y_i) = 0$ koşulu, sabit terimi olmayan bir doğrusal denklemdir. Katsayılardan $n$ değere giden doğrusal dönüşümün rankı en çok $n$'dir. @thm:rank-nullity-maps gereğince çekirdeğinin boyutu en az $N_k(D) - n > 0$'dır.
:::

::: lean prop:ldec-interpolation
:::

::: proposition prop:ldec-divides (Çok uyuşma bir çarpan verir)
$k \ge 2$ olsun, $Q \ne 0$'ın ağırlıklı derecesi en çok $D$ olsun ve her $i$ için $Q(\alpha_i, y_i) = 0$ olsun. $\deg f < k$ ise ve $D$'den çok $i$ indisi için $f(\alpha_i) = y_i$ ise $y - f(x)$, $Q(x, y)$'yi böler.
:::

::: proof
$g(x) = Q(x, f(x))$ polinomunun derecesi en çok $D$'dir ya da $g$ 0'dır. $f(\alpha_i) = y_i$ olan her indis için $g(\alpha_i) = Q(\alpha_i, y_i) = 0$'dır. Demek ki $g$'nin $D$'den çok farklı kökü vardır. @thm:pring-roots gereğince $g = 0$'dır.

$Q$'yu, katsayıları $\mathbb{F}_q[x]$ halkasında olan, $y$'nin bir polinomu olarak görün. $y - f$ polinomu $y$'ye göre moniktir, dolayısıyla @thm:pring-division, $g_0 \in \mathbb{F}_q[x]$ ile $Q = (y - f)P + g_0$ verir. $y = f(x)$ koyun. O zaman $g_0 = Q(x, f(x)) = 0$'dır.
:::

::: lean prop:ldec-divides
:::

::: definition def:ldec-sudan (Sudan algoritması)
$2 \le k \le n$ olsun ve $D$, $N_k(D) > n$ olan en küçük sayı olsun. $\operatorname{RS}_q[n, k]$ için **Sudan algoritması** (Sudan's algorithm), @alg:ldec-sudan algoritmasıdır.
:::

::: lean def:ldec-sudan
:::

::: algorithm alg:ldec-sudan (Sudan)
1. girdi: birbirinden farklı $\alpha_1, \dots, \alpha_n$ noktaları, bir $k \ge 2$ boyutu ve bir $y$ kelimesi
2. $D \leftarrow$ $N_k(D) > n$ olan en küçük sayı
3. ağırlıklı derecesi en çok $D$ olan ve her $i$ için $Q(\alpha_i, y_i) = 0$ olan bir $Q \ne 0$'ı Gauss yok etme yöntemiyle bulun
4. $\deg f < k$ olan ve $y - f(x)$'in $Q$'yu böldüğü bütün $f$'leri bulun (Kısım 13.7)
5. çıktı: bunlardan, en az $D + 1$ tane $i$ indisi için $f(\alpha_i) = y_i$ olan $f$'ler
:::

::: theorem thm:ldec-sudan (Sudan)
$2 \le k \le n$ olsun ve $D$, @def:ldec-sudan tanımındaki gibi olsun. Her $y$ için Sudan algoritması, derecesi $k$'den küçük olan ve en çok $n - D - 1$ tane $i$ indisi için $f(\alpha_i) \ne y_i$ olan $f$ polinomlarının hepsini döndürür, başka hiçbir şey döndürmez. Bunların sayısı en çok $D/(k - 1)$'dir. Yarıçap şunu sağlar:
$$ n - D - 1 \ge n - \bigl\lceil \sqrt{2n(k - 1)} \, \bigr\rceil . $$ {#eq:ldec-sudan-radius}
:::

::: proof
@prop:ldec-interpolation gereğince bir $Q$ polinomu vardır. $f$, $y$ ile en çok $n - D - 1$ yerde uyuşmasın. O zaman en az $D + 1$ yerde uyuşur ve @prop:ldec-divides, 4. adımın onu bulduğunu söyler. 5. adım onu tutar ve ötekilerin hepsini atar.

Birbirinden farklı $f_i$'ler için $y - f_1, \dots, y - f_m$, $Q$'yu bölüyorsa, $f_i$'ler, $\mathbb{F}_q[x]$ tamlık bölgesi üzerinde $y$'nin bir polinomu olarak görülen $Q$'nun $m$ köküdür. @thm:pring-roots gereğince $m \le \deg_y Q \le D/(k - 1)$'dir.

Yarıçap için $D \ge 1$ olsun. $D$'nin seçimi gereğince $N_k(D - 1) \le n$'dir ve @eq:ldec-count $D^2 < 2(k - 1)n$ verir. Demek ki $D < \sqrt{2n(k - 1)}$'dir ve $D$ bir tam sayı olduğu için $D + 1 \le \lceil \sqrt{2n(k - 1)} \, \rceil$'dir. $D = 0$ için de son eşitsizlik doğrudur.
:::

::: lean thm:ldec-sudan
:::

::: example ex:ldec-sudan-hand (Bir kelime için iki kod kelimesi)
$0, 1, 2, 3, 4$ noktalarıyla $\operatorname{RS}_5[5, 2]$'yi alın. Kod için $d = 4$'tür ve kod bir hatayı düzeltir. $y = (0, 1, 2, 2, 1)$ alırız. $D = 2$ için 6 tek terimli, $1, x, y, x^2, xy, y^2$ vardır ve $6 > 5$'tir. $(0, 0), (1, 1), (2, 2), (3, 2), (4, 1)$ beş noktasında sıfır olan bir polinom şudur:
$$ Q = y^2 - x^2 = (y - x)(y + x) . $$
Çarpanlar $f_1 = x$ ve $f_2 = -x$ verir. Her biri $y$ ile $D + 1 = 3$ yerde uyuşur. Demek ki iki hatayla ileti $x$ ya da $-x$'tir ve $y$ hangisi olduğunu söylemez.
:::

@fig:ldec-sudan iki yanıtı olan başka bir kelime gösterir.

::: figure fig:ldec-sudan {fig=d5-ldec-sudan width=0.75}
$\operatorname{RS}_{13}[13, 2]$'nin alınan bir kelimesi ve $Q = 3(y - 2x - 1)(y + x - 1)(y - 4x^2 - 12x - 11)$'in sıfırları. $y = 2x + 1$ ve $y = 1 - x$ doğrularının her biri alınan beş noktadan geçer. Son çarpan öteki dört noktadan geçer.
:::

Burada $D = 4$'tür ve yarıçap $13 - 5 = 8$'dir; tek türlü çözmede ise 5'tir. $Q$'nun üçüncü çarpanı bir yanıt değildir, çünkü $\deg f = 2$ ve $k = 2$'dir.

## Ne zaman daha çok düzeltir

Sudan algoritması hiçbir zaman Bölüm 8'in algoritmasından kötü değildir. $D' = \lfloor (n + k - 1)/2 \rfloor$ olsun. $N_k(D') \ge 2(D' + 1) - (k - 1) > n$ için $j \le 1$ olan tek terimliler yeter. Demek ki $D \le D'$'dür ve yarıçap en az $n - D' - 1 = \lfloor (n - k)/2 \rfloor$'dir.

$n \to \infty$ ve $k/n \to R > 0$ için, sabit bir $\ell \ge 1$ ile, yalnızca $j \le \ell$ olan tek terimlileri kullanın. Bunların sayısı en az $(\ell + 1)(D + 1) - (k - 1)\ell(\ell + 1)/2$'dir. $1/(\ell + 1) + \ell R/2$'ye yakın $D/n$ için bu, $n$'den büyüktür. Demek ki hataların kesri şuna yakınsar:
$$ \max_{\ell \ge 1} \Bigl( \frac{\ell}{\ell + 1} - \frac{\ell R}{2} \Bigr) , $$ {#eq:ldec-sudan-rate}
burada $\ell = 1$, $(1 - R)/2$ verir. $\ell \ge 2$ için $\ell$ teriminin $(1 - R)/2$'yi aşması, ancak ve ancak $R < 1/(\ell + 1)$ ise olur. Demek ki Sudan algoritması, uzun kodlar için, ancak ve ancak $R < 1/3$ ise uzaklığın yarısından çok hatayı düzeltir. @eq:ldec-sudan-radius kestirimi $1 - \sqrt{2R}$ kesrini verir. Yalnızca $R < 3 - 2\sqrt{2} \approx 0.17$ için bir iyileşme gösterir.

::: check chk:ldec-sudan
1. $N_3(4)$'ü hesaplayın. $k = 3$ iken $D = 4$'ün yettiği en büyük $n$ kod uzunluğu nedir?
2. @ex:ldec-sudan-hand örneğinde $y = (0, 1, 2, 3, 4)$ olsun. $Q = (y - x) \cdot x$'in 3. adımın olası bir sonucu olduğunu gösterin. Algoritma hangi $f$'yi döndürür?
3. @prop:ldec-divides önermesinin ispatı, $\alpha_i$ noktalarının birbirinden farklı olduğunu kullanır. Nerede?
:::

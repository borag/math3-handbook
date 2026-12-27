---
title: "Üreteçler"
source: content/N16-ergodic-theory/08-entropy/04-kse-generators.md
source_hash: "49b81b90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kaydırma için yalnızca tek bir sembole göre bölüntüyü kullanmak isteriz. Buna izin vardır, çünkü onun kaydırılmış kopyaları bütün diziyi bilir.

::: definition def:kse-generator (Üreten bölüntü)
$\xi$, $H(\xi) < \infty$ olan sayılabilir bir bölüntü olsun. $j \ge 0$ olan $T^{-j}\xi$ bölüntüleri $\mathcal{B}$'yi sıfır ölçülü kümeler farkıyla üretiyorsa $\xi$'ye **üreten bölüntü** (generating partition) ya da üreteç denir. $T$ tersinirse ve $j \in \mathbb{Z}$ olan $T^{-j}\xi$ bölüntüleri $\mathcal{B}$'yi sıfır ölçülü kümeler farkıyla üretiyorsa $\xi$ iki yönlü bir üreteçtir.
:::

::: theorem thm:kse-kolmogorov-sinai (Kolmogorov ve Sinai)
$(X, \mathcal{B}, \mu, T)$ bir sistem olsun.

1. $\xi$ bir üreteçse $h_\mu(T) = h_\mu(T, \xi)$'dir.
2. $T$ tersinirse ve $\xi$ iki yönlü bir üreteçse $h_\mu(T) = h_\mu(T, \xi)$'dir.
3. $\xi_1, \xi_2, \dots$, entropileri sonlu olan, $\xi_{n+1}$'in $\xi_n$'yi incelttiği ve birlikte $\mathcal{B}$'yi sıfır ölçülü kümeler farkıyla üreten bölüntüler olsun. O zaman $h_\mu(T, \xi_n)$ artarak $h_\mu(T)$'ye yakınsar.
:::

::: proof
*Madde 3.* $\eta$ sonlu bir bölüntü olsun. $\sigma(\xi_n)$ σ-cebirleri artar ve $\eta$'nın her hücresi onların ürettiği σ-cebire aittir. Demek ki @thm:kse-entropy-rules teoreminin 5. ve 7. maddeleri gereğince $H(\eta \mid \xi_n) \to 0$'dır. @prop:kse-rate önermesinin 3. maddesi gereğince $h_\mu(T, \eta) \le h_\mu(T, \xi_n) + H(\eta \mid \xi_n)$'dir. Demek ki $h_\mu(T, \eta) \le \lim_n h_\mu(T, \xi_n)$'dir. $(\xi_{n+1})_0^{N-1}$, $(\xi_n)_0^{N-1}$'i incelttiği için limit vardır. Limit en çok $h_\mu(T)$'dir.

*Madde 1.* $\xi_n = \xi_0^n$ olsun. O zaman $(\xi_n)_0^{N-1} = \xi_0^{N+n-1}$ ve
$$ h_\mu(T, \xi_n) = \lim_{N \to \infty} \frac1N H(\xi_0^{N+n-1}) = h_\mu(T, \xi) , $$ {#eq:kse-same-rate}
olur, çünkü $\frac{N + n}{N} \to 1$'dir. Şimdi 3. maddeyi kullanın.

*Madde 2.* $\xi_n = T^n (\xi_0^{2n})$, yani $-n \le j \le n$ olan $T^{-j}\xi$'lerin ortak incelmesi olsun. $T$ tersinir olduğundan ve $\mu$'yü koruduğundan $(\xi_n)_0^{N-1}$ ve $(\xi_0^{2n})_0^{N-1}$ ortak incelmelerinin entropisi aynıdır. Demek ki $h_\mu(T, \xi_n) = h_\mu(T, \xi_0^{2n}) = h_\mu(T, \xi)$'dir ve 3. madde yine uygulanır.
:::

::: corollary cor:kse-bernoulli (Bernoulli kaydırmaları)
$p$ olasılık vektörü için tek yönlü ya da iki yönlü Bernoulli kaydırmasının entropisi $H(p) = -\sum_i p_i \log p_i$'dir.
:::

::: proof
$\xi$, $x_0$ sembolüne göre bölüntü olsun. [[cylinder-set|Silindirler]] $\mathcal{B}$'yi üretir, dolayısıyla $\xi$ bir üreteçtir. İki yönlü kaydırma için iki yönlü bir üreteçtir. $\sigma^{-j}\xi$ bölüntüleri bağımsızdır, dolayısıyla @eq:kse-subadditive gereğince $H(\xi_0^{n-1}) = n H(p)$'dir.
:::

Bu, Kısım 8.1'in sorusunu cevaplar. İki paranın entropileri $\log 2$ ve $\log 3$'tür, dolayısıyla sistemler izomorf değildir.

::: corollary cor:kse-markov (Markov kaydırmaları)
$P$, durağan vektörü $\pi$ olan stokastik bir matris olsun. $P$ ve $\pi$ için Markov kaydırmasının entropisi şudur:
$$ h = -\sum_{i, j} \pi_i P_{ij} \log P_{ij} . $$ {#eq:kse-markov}
:::

::: proof
$x_0$ sembolüne göre $\xi$ bölüntüsü bir üreteçtir. $x_0 \dots x_{n-1}$ silindirinin ölçüsü $\pi_{x_0} P_{x_0 x_1} \cdots P_{x_{n-2} x_{n-1}}$'dir. Demek ki
$$ I(\xi_0^{n-1})(x) = -\log \pi_{x_0} - \sum_{j=0}^{n-2} \log P_{x_j x_{j+1}} . $$
$(x_j, x_{j+1})$ çiftinin dağılımı $\pi_i P_{ij}$'dir. İntegral $H(\xi_0^{n-1}) = H(\pi) + (n - 1) h$'dir.
:::

Demek ki hız, $P$'nin satırlarının entropilerinin $\pi_i$ ağırlıklarıyla ortalamasıdır. @ex:kse-rate örneğindeki matris için bu, $\frac56 H(0.9, 0.1) + \frac16 \log 2 = 0.3864$, yani $0.5575$ bittir. Sıklıkları aynı $(\frac56, \frac16)$ olan bağımsız semboller $0.6500$ bit verirdi. Bir adımlık bellek, entropiyi sembol başına $0.0925$ bit azaltır.

::: example ex:kse-rotation (Dönmelerin entropisi sıfırdır)
Çember üzerinde, $m$ ile, $R_\alpha x = x + \alpha$ olsun. $0 < \alpha < 1$ için $\xi = \{ [0, 1 - \alpha), [1 - \alpha, 1) \}$ bölüntüsünü alın. Uçları $1$ modülünde $0$ ve $-\alpha$'dır. Demek ki $\xi_0^{n-1}$'in hücrelerinin uçları $0, -\alpha, -2\alpha, \dots, -n\alpha$ noktalarıdır.

$\alpha$ irrasyonelse bunlar $n + 1$ noktadır. Tümevarımla her hücre bir yaydır: $T^{-n}\xi$'nin uçları, zaten bir uç olan $-n\alpha$ ve $-(n + 1)\alpha$'dır. Demek ki yalnızca içinde yeni uç bulunan yay, iki yaya kesilir. Buna göre $\xi_0^{n-1}$'in $n + 1$ hücresi vardır. Demek ki $n$ uzunluğunda yalnızca $n + 1$ kelime vardır. $-j\alpha$ noktaları yoğundur, dolayısıyla $\xi$ bir üreteçtir ve
$$ h_m(R_\alpha) = \lim_{n \to \infty} \frac1n H(\xi_0^{n-1}) \le \lim_{n \to \infty} \frac{\log(n + 1)}{n} = 0 . $$
$\alpha = \frac pq$ ise $R_\alpha^q$ birim dönüşümdür. Demek ki her sonlu $\eta$ bölüntüsü ve $n \ge q$ için $\eta_0^{n-1} = \eta_0^{q-1}$'dir ve entropi yine $0$'dır.
:::

Demek ki geçmiş, sıfır ölçülü bir küme farkıyla, sonraki sembolü belirler. Bu, $h_\mu(T, \xi) = 0$ olan her sistemde geçerlidir (@exr:kse-zero).

Bir üreteç ne kadar küçük olabilir? @thm:kse-entropy-rules teoreminin 1. maddesi gereğince $k$ hücreli bir üreteç $h_\mu(T) \le \log k$ verir. Krieger bir karşıtını ispatladı: standart bir uzay üzerindeki, atomu olmayan ergodik tersinir bir sistemin, $h_\mu(T) < \log k$ ise $k$ hücreli iki yönlü bir üreteci vardır [@krieger1970]. @exr:kse-krieger alıştırması ana adımı içerir.

::: check chk:kse-generators
1. $(\frac14, \frac14, \frac14, \frac14)$ ve $(\frac12, \frac18, \frac18, \frac18, \frac18)$ için Bernoulli kaydırmalarının entropisi aynıdır. Bunu kontrol edin.
2. $\{ [0, \frac12), [\frac12, 1) \}$ bölüntüsü, $[0, 1)$ üzerinde entropisi $\log 3$ olan bir sistemin üreteci olabilir mi?
3. Satırları $(0, 1)$ ve $(\frac12, \frac12)$ olan Markov kaydırmasının entropisini hesaplayın.
:::

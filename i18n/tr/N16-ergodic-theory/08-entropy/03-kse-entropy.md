---
title: "Bir dönüşümün entropisi"
source: content/N16-ergodic-theory/08-entropy/03-kse-entropy.md
source_hash: "d325ecdb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(X, \mathcal{B}, \mu, T)$ bir sistem ve $\xi$ bir bölüntü olsun. $T^{-1}A$ kümesi, bir adım sonra $A$'da olacak noktalardan oluşur. Demek ki $x$'in $T^{-j}\xi = \{ T^{-j}A : A \in \xi \}$ içindeki hücresi, $T^j x$'in nerede olduğunu söyler. Şöyle yazarız:
$$ \xi_m^n = T^{-m}\xi \vee T^{-(m + 1)}\xi \vee \dots \vee T^{-n}\xi . $$ {#eq:kse-join}
$x$'in $\xi_0^{n-1}$ içindeki hücresi, $x$'in ilk $n$ sembolünü söyler: $x, Tx, \dots, T^{n-1}x$'in hücrelerini. Demek ki $H(\xi_0^{n-1})$, $n$ adımın bilgisidir. @fig:kse-cat-partition içindeki resim üç ortak incelme gösteriyor.

::: figure fig:kse-cat-partition {fig=n16-kse-cat-partition width=1.0 panels=3}
Simidin kedi dönüşümü ve dört kareye ayıran $\xi$ bölüntüsü. Soldan sağa: $\xi$, $\xi \vee T^{-1}\xi$ ve $\xi \vee T^{-1}\xi \vee T^{-2}\xi$. Renkler, son anda $\xi$'nin dört hücresini gösterir: $x$'in, $Tx$'in ve $T^2x$'in hücresi.
:::

$H(\xi_0^{n-1})$ çoğu zaman $n$'nin bir katı gibi büyür. Bu kat, adım başına bilgidir. $j \ge 1$ olan bütün $T^{-j}\xi$'lerin ürettiği σ-cebir $\xi$'nin geçmişidir ve onun için $\xi_1^\infty$ yazarız. Adım başına bilgi, $\xi$'nin geçmişe eklediği olmalıdır.

“Geçmiş” kelimesi, iki yönlü diziler üzerindeki $\sigma^{-1}$ dönüşümüne uyar. $\sigma$ kaydırması ve $x_0$ sembolüne göre bölüntü için $\xi_1^\infty$ σ-cebiri, daha sonra gelen $x_1, x_2, \dots$ sembollerini bilir.

::: proposition prop:kse-rate (Adım başına bilgi)
$H(\xi) < \infty$ olsun.

1. $\frac1n H(\xi_0^{n-1})$ sayıları infimumlarına yakınsar; buna $h_\mu(T, \xi)$ deriz.
2. $H(\xi \mid \xi_1^n)$ sayıları azalarak $H(\xi \mid \xi_1^\infty)$'a yakınsar ve $H(\xi \mid \xi_1^\infty) = h_\mu(T, \xi)$'dir.
3. $H(\eta) < \infty$ ise $h_\mu(T, \xi) \le h_\mu(T, \eta) + H(\xi \mid \eta)$'dır.
:::

::: proof
$a_n = H(\xi_0^{n-1})$ yazalım. Madde 1 için $\xi_0^{m+n-1} = \xi_0^{m-1} \vee T^{-m} \xi_0^{n-1}$'dir, dolayısıyla @eq:kse-subadditive ve @thm:kse-entropy-rules teoreminin 6. maddesi gereğince $a_{m+n} \le a_m + a_n$'dir. Fekete lemması (@lem:bkh-fekete) limiti verir.

Madde 2 için $b_0 = H(\xi)$ ve $b_n = H(\xi \mid \xi_1^n)$ olsun. @thm:kse-entropy-rules teoreminin 7. maddesi gereğince $b_n$ sayıları azalarak $H(\xi \mid \xi_1^\infty)$'a yakınsar. @eq:kse-chain zincir kuralı şunu verir:
$$ a_n = H(\xi_1^{n-1}) + H(\xi \mid \xi_1^{n-1}) = a_{n-1} + b_{n-1} , \qquad \text{dolayısıyla} \qquad a_n = b_0 + b_1 + \dots + b_{n-1} . $$ {#eq:kse-increments}
Demek ki $\frac{a_n}{n}$, ilk $n$ tane $b_j$ sayısının ortalamasıdır ve limiti $b_n$'ninkiyle aynıdır.

Madde 3 için @thm:kse-entropy-rules teoreminin 3. maddesi ve zincir kuralı $H(\xi_0^{n-1}) \le H(\eta_0^{n-1}) + H(\xi_0^{n-1} \mid \eta_0^{n-1})$ verir. Zincir kuralı ve 4. madde gereğince son terim en çok $\sum_{j < n} H(T^{-j}\xi \mid T^{-j}\eta) = n H(\xi \mid \eta)$'dır. $n$'ye bölün.
:::

$b_n$ azaldığından $b_{n-1} \le \frac{a_n}{n}$'dir. Demek ki aynı sayıda sembol için koşullu entropi daha iyi sınırdır.

::: example ex:kse-rate (Bir Markov kaydırmasının hızı)
@ex:mps-markov örneğindeki, satırları $(0.9, 0.1)$ ve $(0.5, 0.5)$ olan [[markov-shift|Markov kaydırmasını]] ve $x_0$'a göre bölüntüyü alın. Bir sembolde $H(\frac56, \frac16) = 0.6500$ bit vardır. İki sembolde $1.2075$ bit vardır, dolayısıyla $b_1 = 0.5575$ bittir. @cor:kse-markov, sonraki bütün $b_n$'lerin bu değerde olduğunu gösterir. $\frac{a_n}{n} = 0.5575 + \frac{0.0925}{n}$ ortalamalarının limite $0.001$ bit yakınlığa gelmesi için $n = 93$ gerekir (@fig:kse-rate).
:::

::: figure fig:kse-rate {fig=n16-kse-rate width=0.8}
@ex:kse-rate örneğindeki Markov kaydırması. $\frac1n H(\xi_0^{n-1})$ ortalamaları yavaşça iner, $H(\xi \mid \xi_1^{n-1})$ koşullu entropileri ise $n = 2$'den itibaren limite eşittir.
:::

::: definition def:kse-entropy (Sistemin entropisi)
Bir $(X, \mathcal{B}, \mu, T)$ için **sistemin entropisi** (entropy of a system) şudur:
$$ h_\mu(T) = \sup_\xi h_\mu(T, \xi) , $$
burada $\xi$, $X$'in sonlu bölüntülerini dolaşır. Buna Kolmogorov-Sinai entropisi de denir. $\infty$ değeri olabilir.
:::

Entropisi sonlu olan sayılabilir bölüntüler üzerinden supremumun değeri de aynıdır. Gerçekten, $\xi = \{ A_1, A_2, \dots \}$ olsun ve $\xi^{(k)}$'nin hücreleri $A_1, \dots, A_k$ ile öbür hücrelerin birleşimi olsun. $\sigma(\xi^{(k)})$ σ-cebirleri artar ve $\sigma(\xi)$'yi üretir. Demek ki @thm:kse-entropy-rules teoreminin 5. ve 7. maddeleri gereğince $H(\xi \mid \xi^{(k)}) \to 0$ ve $h_\mu(T, \xi) \le h_\mu(T, \xi^{(k)}) + H(\xi \mid \xi^{(k)})$'dir.

::: proposition prop:kse-invariant (Çarpanlar ve izomorf sistemler)
$(Y, \mathcal{C}, \nu, S)$, $(X, \mathcal{B}, \mu, T)$'nin bir [[factor-of-system|çarpanı]] olsun. O zaman $h_\nu(S) \le h_\mu(T)$'dir. İzomorf sistemlerin entropisi aynıdır.
:::

::: proof
$\varphi : X \to Y$ çarpan dönüşümü ve $\eta$, $Y$'nin sonlu bir bölüntüsü olsun. O zaman $\xi = \varphi^{-1}\eta$, $X$'in bir bölüntüsüdür. Sıfır ölçülü kümeler farkıyla $T^{-j}\varphi^{-1}B = \varphi^{-1}S^{-j}B$'dir, dolayısıyla $\xi_0^{n-1} = \varphi^{-1}(\eta_0^{n-1})$'dir. $\varphi$, $\mu$'yü $\nu$'ye taşıdığından iki ortak incelmenin entropisi aynıdır ve $h_\nu(S, \eta) = h_\mu(T, \xi) \le h_\mu(T)$'dir. İzomorf sistemler birbirinin çarpanıdır.
:::

Karşıtı, sonlu sayıda sembollü iki yönlü Bernoulli kaydırmaları için geçerlidir. Bu, Bölüm 9'daki Ornstein teoremidir. Tek yönlü kaydırmalar için geçersizdir: $(\frac14, \frac14, \frac14, \frac14)$ ve $(\frac12, \frac18, \frac18, \frac18, \frac18)$ ağırlıklarının ikisi de $2$ bit verir, ama bir noktanın birinci kaydırmada $4$, ikincisinde $5$ ters görüntüsü vardır.

::: check chk:kse-entropy
1. Birim dönüşümün entropisi nedir?
2. Bir sistem için $H(\xi_0^{0}) = 1$ ve $H(\xi_0^{1}) = 1.4$ bittir. $h_\mu(T, \xi)$ için $a_1$'den, $a_2$'den ve $b_1$'den gelen en iyi üst sınırlar nelerdir?
3. $\xi$ ve bütün $T^{-j}\xi$ ters görüntüleri bağımsız olsun. $h_\mu(T, \xi)$ nedir?
:::

---
title: "Tek bir nokta üzerine tek bir soru"
source: content/T3-analytic-number-theory/05-primes-in-progressions/02-anpr-reduction.md
source_hash: "ba92c3d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\chi$, 5 modülünde $\chi(2) = i$ olan karakter olsun. 5 modülündeki dört karakter $\chi_0$, $\chi$, $\chi_5 = \chi^2$ ve $\bar\chi$'dir. $\frac14 ( \chi_0 - i \chi - \chi_5 + i \bar\chi )$ fonksiyonu $n \equiv 2$ için 1, öbür bütün $n$'ler için 0'dır. Demek ki $p^{-s}$'nin $p \equiv 2 \pmod 5$ olan asallar üzerinden toplamı, dört $\sum_p \chi(p) p^{-s}$ toplamının bir bileşimidir. Şimdi böyle bir toplamı $\log L(s, \chi)$ ile karşılaştırıyoruz.

## Logaritma

Bir karmaşık sayının birçok logaritması vardır. Bu yüzden $L(s, \chi)$ değerinin bir logaritmasını almıyoruz. Bir seriyle bir logaritma tanımlıyoruz.

::: lemma lem:anpr-log-l (Bir L-fonksiyonunun logaritması)
$\chi$, $q$ modülünde bir karakter ve $\sigma > 1$ olsun. Şöyle tanımlayın:
$$ \log L(s, \chi) = \sum_p \sum_{k = 1}^\infty \frac{\chi(p)^k}{k \, p^{ks}} . $$ {#eq:anpr-log-l}

1. Çift katlı seri mutlak yakınsar ve $e^{\log L(s, \chi)} = L(s, \chi)$ olur.
2. $|R(s, \chi)| \le \frac12$ olmak üzere $\log L(s, \chi) = \sum_p \chi(p) p^{-s} + R(s, \chi)$ olur.
:::

::: proof
Mutlak değerlerin toplamı en çok $\sum_p \sum_k p^{-k\sigma} \le \sum_{n \ge 2} n^{-\sigma}$'dır, çünkü $p^k$ sayıları birbirinden farklıdır. Bu, sonludur. Bir asal için $z = \chi(p) p^{-s}$ olsun. O zaman $|z| < 1$ ve $e^{\sum_k z^k / k} = \frac{1}{1 - z}$ olur. Üstel fonksiyon süreklidir, dolayısıyla $e^{\log L(s, \chi)}$, $(1 - \chi(p) p^{-s})^{-1}$'in $p \le y$ asalları üzerinden çarpımlarının limitidir. @prop:anch-l-basic gereğince bu limit $L(s, \chi)$'dir.

2\. madde için, $k \ge 2$ olan terimlerin toplamı şunu sağlar:
$$ |R(s, \chi)| \le \sum_p \sum_{k \ge 2} \frac{1}{2 p^k} = \frac12 \sum_p \frac{1}{p (p - 1)} \le \frac12 \sum_{n \ge 2} \frac{1}{n (n - 1)} = \frac12 . $$
:::

Tabloda 5 modülündeki karakterler için gerçek kısımlar, @fig:anpr-log-l içinde de eğriler vardır. $\bar\chi$ için değerler, $\chi$ için olanların eşlenikleridir.

| $s$ | $\log\frac{1}{s - 1}$ | $\log L(s, \chi_0)$ | $\operatorname{Re} \log L(s, \chi)$ | $\log L(s, \chi_5)$ |
| --- | --- | --- | --- | --- |
| $1.1$ | $2.303$ | $2.173$ | $-0.103$ | $-0.765$ |
| $1.01$ | $4.605$ | $4.392$ | $-0.117$ | $-0.835$ |
| $1.001$ | $6.908$ | $6.686$ | $-0.118$ | $-0.842$ |

Yalnızca $\chi_0$ sütunu büyür. Bu sütun $\log \frac{1}{s - 1}$'i sınırlı bir farkla izler.

::: figure fig:anpr-log-l {fig=t3-anpr-log-l width=0.85}
5 modülündeki karakterler ve $1 < s \le 2$ için $\log L(s, \chi)$'nin gerçek kısmı. $\chi_0$'ın eğrisi (düz çizgi) $s = 1$'de sonsuza gider. $\chi$ ve $\bar\chi$'nin eğrilerinin (kesikli, gerçek kısım aynıdır) ve $\chi_5$'in eğrisinin (noktalı) sonlu bir limiti vardır.
:::

## İndirgeme

::: proposition prop:anpr-reduction (Her şey 1 noktasına bağlıdır)
$q \ge 1$ olsun ve $q$ modülündeki her $\chi \ne \chi_0$ karakteri için $L(1, \chi) \ne 0$ olduğunu varsayalım. O zaman $\gcd(a, q) = 1$ ve $1 < s \le 2$ için şu geçerlidir:
$$ \sum_{p \equiv a \, (q)} \frac{1}{p^s} = \frac{1}{\varphi(q)} \log \frac{1}{s - 1} + O_q(1) . $$ {#eq:anpr-reduction}
Demek ki $q$ modülündeki $a$ sınıfı sonsuz sayıda asal içerir.
:::

::: proof
$c_p = p^{-s}$ ile @eq:anch-class-sum ve @lem:anpr-log-l lemmasının 2. maddesi gereğince
$$ \sum_{p \equiv a \, (q)} \frac{1}{p^s} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_p \frac{\chi(p)}{p^s} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \log L(s, \chi) + R , \qquad |R| \le \frac12 . $$

*Esas karakter.* Burada $L(s, \chi_0) = \zeta(s) \prod_{p \mid q} (1 - p^{-s})$ pozitiftir, dolayısıyla @eq:anpr-log-l ile verilen logaritması gerçek logaritmadır. $(s - 1)\, \zeta(s)$ fonksiyonu $[1, 2]$ üzerinde sürekli ve pozitiftir, $s = 1$'deki değeri de 1'dir. Sonlu çarpım $\frac{\varphi(q)}{q}$ ile 1 arasındadır. Demek ki $\log L(s, \chi_0) = \log \frac{1}{s - 1} + O_q(1)$ ve $\overline{\chi_0(a)} = 1$ olur.

*Öbür karakterler.* $\chi \ne \chi_0$ olsun. @prop:anch-l-basic gereğince $L(s, \chi)$, $\sigma > 0$ için holomorftur ve $s > 1$ için sıfır değildir. Varsayım gereğince $s = 1$'de de sıfır değildir. Demek ki $\frac{L'(s, \chi)}{L(s, \chi)}$ oranı $[1, 2]$ üzerinde süreklidir ve orada sınırlıdır. $1 \le s \le 2$ için $G(s) = \log L(2, \chi) - \int_s^2 \frac{L'(u, \chi)}{L(u, \chi)} \, du$ olsun. O zaman $e^{-G(s)} L(s, \chi)$'nin türevi 0'dır ve $s = 2$'deki değeri 1'dir. Demek ki $e^{G(s)} = L(s, \chi)$ olur. $1 < s \le 2$ için $\log L(s, \chi) - G(s)$ farkı, değerleri $2\pi i\, \mathbb{Z}$'de olan sürekli bir fonksiyondur ve $s = 2$'de 0'dır. Demek ki her yerde 0'dır ve $\log L(s, \chi) = G(s)$, $1 < s \le 2$ için sınırlıdır. Bu, @eq:anpr-reduction eşitliğini ispatlar.

Sınıfta yalnızca sonlu sayıda asal olsaydı, sol taraf $s \to 1$ için sınırlı kalırdı. Ama sağ taraf sonsuza ıraksar.
:::

Demek ki Dirichlet teoremi, $\varphi(q) - 1$ sayı üzerine bir sorudur. $L(1, \chi)$'nin Euler çarpımının hiçbir çarpanı 0 değildir. Ama çarpım $s = 1$'de mutlak yakınsamaz ve sıfırdan farklı çarpanların bir çarpımı 0'a yakınsayabilir.

::: check chk:anpr-reduction
1. $n \equiv 1 \pmod 4$ için 1, öbür $n$'ler için 0 olan fonksiyonu 4 modülündeki iki karakterle yazın.
2. @lem:anpr-log-l içindeki $\frac12$ sınırı neden $q$'ya bağlı değildir?
3. @prop:anpr-reduction önermesinin ispatı, $L(1, \chi)$'nin sıfır olmadığını nerede kullanır?
:::

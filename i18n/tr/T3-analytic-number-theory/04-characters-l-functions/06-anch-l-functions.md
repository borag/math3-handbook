---
title: "Karakterlerin L-fonksiyonları"
source: content/T3-analytic-number-theory/04-characters-l-functions/06-anch-l-functions.md
source_hash: "6a83f56e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:anch-l-function (Bir karakterin L-fonksiyonu)
$\chi$, $q$ modülünde bir karakter olsun. $\sigma > 1$ için şu olsun:
$$ L(s, \chi) = \sum_{n = 1}^{\infty} \frac{\chi(n)}{n^s} . $$ {#eq:anch-l-function}
:::

Bu bir Dirichlet serisidir (@def:ands-dirichlet-series) ve $q = 1$ için $\zeta(s)$'dir.

::: remark rem:anch-l-name (Adın bulunduğu yer)
Dirichlet L-fonksiyonu T2'nin bir kavramıdır. Bu bölüm tanımı yineler ve sonraki bölümlerin kullandığı her şeyi ispatlar.
:::

## İlk özellikler

::: proposition prop:anch-l-basic (Yakınsaklık ve Euler çarpımı)
$\chi$, $q$ modülünde bir karakter olsun.

1. $\sigma > 1$ için seri mutlak yakınsar ve $L(s, \chi) = \prod_p \big( 1 - \chi(p) p^{-s} \big)^{-1} \neq 0$'dır.
2. $\chi \neq \chi_0$ olsun. O zaman seri $\sigma > 0$ için yakınsar ve $L(s, \chi)$ orada holomorftur. Her gerçek $x \ge 1$ için
$$ \Big| \sum_{n > x} \frac{\chi(n)}{n^s} \Big| \le \frac{q \, |s|}{\sigma} \, x^{-\sigma} \quad \text{ve} \quad |L(s, \chi)| \le \frac{q \, |s|}{\sigma} . $$ {#eq:anch-l-tail}
3. $\chi$'yi $f$ modülündeki $\chi^*$ ilkel karakteri indüklesin. O zaman $\sigma > 1$ için
$$ L(s, \chi) = L(s, \chi^*) \prod_{p \mid q} \Big( 1 - \frac{\chi^*(p)}{p^s} \Big) . $$ {#eq:anch-l-induced}
Esas karakter için bu, $L(s, \chi_0) = \zeta(s) \prod_{p \mid q} (1 - p^{-s})$'dir.
:::

::: proof
Madde 1, $|\chi(n)| \le 1$ ve $\chi$ tam çarpımsal olduğundan, @thm:ands-euler-product teoremidir.

Madde 2 için $A(t) = \sum_{x < n \le t} \chi(n)$ olsun. @eq:anch-trivial-sum gereğince $|A(t)| \le q$'dur. Kısmi toplama gereğince (@thm:ands-partial-summation) $x < n \le y$ üzerinden toplam $A(y) y^{-s} + s \int_x^y A(t) t^{-s - 1} \, dt$'dir. $y \to \infty$ iken birinci terim $0$'a yakınsar ve mutlak değerlerin integrali en çok $q \frac{x^{-\sigma}}{\sigma}$'dır. Bu, birinci sınırı verir; $x = 1$ ile $A(t) = \sum_{n \le t} \chi(n)$ de ikincisini verir. @thm:ands-convergence gereğince toplam $\sigma > 0$ için holomorftur.

Madde 3 için Euler çarpımlarını karşılaştırın. $p \nmid q$ ise $\chi(p) = \chi^*(p)$'dir. $p \mid q$ ise sonlu çarpım, $L(s, \chi^*)$'ın çarpanını götürür.
:::

::: example ex:anch-l-one (1'de iki değer)
@thm:ands-convergence gereğince $L(1, \chi)$, $s$ azalarak $1$'e yaklaşırken $L(s, \chi)$'nin limitidir. $\chi_{-4}$ için bu, Leibniz'in $1 - \frac13 + \frac15 - \frac17 + \cdots = \frac\pi4 = 0.785398\ldots$ serisidir. $\chi_5$ için @eq:anch-chi-expansion eşitliğini $g(\chi_5) = \sqrt5$ ile kullanın. $0 < \theta < 1$ için $\sum_{n \ge 1} \frac{e(n\theta)}{n}$ serisi $-\log(1 - e(\theta))$'dır ve bunun gerçek kısmı $-\log(2 \sin \pi\theta)$'dır. Demek ki
$$ L(1, \chi_5) = - \frac{1}{\sqrt5} \sum_{a = 1}^4 \chi_5(a) \log\Big( 2 \sin \frac{\pi a}{5} \Big) = \frac{2}{\sqrt5} \log \frac{\sin(2\pi/5)}{\sin(\pi/5)} = \frac{2}{\sqrt5} \log \frac{1 + \sqrt5}{2} = 0.430409\ldots $$
Son adım $\frac{\sin 2x}{\sin x} = 2 \cos x$ ve $2 \cos \frac\pi5 = \frac{1 + \sqrt5}{2}$'dir.
:::

## Hurwitz zeta fonksiyonuyla devam

Bir karakter, $q$ modülündeki her $a$ sınıfı üzerinde sabittir. Demek ki $L(s, \chi)$, $\sum (a + nq)^{-s} = q^{-s} \sum (\frac aq + n)^{-s}$ toplamlarının sonlu bir bileşimidir.

::: definition def:anch-hurwitz (Hurwitz zeta fonksiyonu)
$0 < a \le 1$ ve $\sigma > 1$ için **Hurwitz zeta fonksiyonu** (Hurwitz zeta function) $\zeta(s, a) = \sum_{n = 0}^\infty \frac{1}{(n + a)^s}$'dir.
:::

Demek ki $\zeta(s, 1) = \zeta(s)$ ve $\zeta(s, \frac12) = \sum_{n \ge 0} \frac{2^s}{(2n + 1)^s} = (2^s - 1) \zeta(s)$'dir (@fig:anch-hurwitz). $q$ modülündeki her $\chi$ karakteri ve $\sigma > 1$ için
$$ L(s, \chi) = q^{-s} \sum_{a = 1}^q \chi(a) \, \zeta\Big( s, \frac aq \Big) . $$ {#eq:anch-l-hurwitz}

Kısım 2.3'ün Euler-Maclaurin formülü $\zeta(s, a)$ için de işler. $T_k(s, x) = \frac{B_{2k}}{(2k)!} \, s (s + 1) \cdots (s + 2k - 2) \, x^{1 - s - 2k}$ olsun; bu, $N$ yerine $x > 0$ gerçek sayısıyla @eq:anzf-em-term terimidir.

::: proposition prop:anch-continuation (Devam)
$K \ge 0$ ve $N \ge 0$ tam sayılar, $0 < a \le 1$ ve $x = N + a$ olsun.

1. $\zeta(s, a)$ fonksiyonunun $\mathbb{C} \setminus \{1\}$ kümesine holomorf bir devamı vardır; $1$'de, rezidüsü $1$ olan basit bir kutbu vardır. $\sigma > -2K - 1$ ve $s \neq 1$ için
$$ \zeta(s, a) = \sum_{n = 0}^{N - 1} \frac{1}{(n + a)^s} + \frac{x^{1 - s}}{s - 1} + \frac{x^{-s}}{2} + \sum_{k = 1}^K T_k(s, x) + R , \qquad |R| \le \frac{|s + 2K + 1|}{\sigma + 2K + 1} \, |T_{K + 1}(s, x)| . $$ {#eq:anch-hurwitz-em}
2. $\chi \neq \chi_0$ ise $L(s, \chi)$ bir tam fonksiyona genişler. $\chi = \chi_0$ ise $\mathbb{C} \setminus \{1\}$ kümesine genişler ve $1$'de, rezidüsü $\frac{\varphi(q)}{q}$ olan basit bir kutbu vardır. @eq:anch-l-hurwitz ve @eq:anch-l-induced formülleri bütün $s \neq 1$ için geçerlidir.
3. $\zeta(0, a) = \frac12 - a$'dır ve $\chi \neq \chi_0$ için $L(0, \chi) = - \frac1q \sum_{a = 1}^q a \chi(a)$'dır.
:::

::: proof
@thm:anzf-zeta-em ispatını, $u^{-s}$ yerine $[N, \infty)$ üzerinde $f(u) = (u + a)^{-s}$ için kullanın. Adım 1 ve 2, @eq:anch-hurwitz-em eşitliğini şununla verir:
$$ R = \frac{s (s + 1) \cdots (s + 2K + 1)}{(2K + 2)!} \int_N^\infty \frac{B_{2K + 2} - \tilde B_{2K + 2}(u)}{(u + a)^{s + 2K + 2}} \, du , $$
bu da $\sigma > -2K - 1$ için holomorftur. Adım 3 ve 4 sınırı verir, çünkü $(u + a)^{-\sigma - 2K - 2}$ pozitiftir ve $u$'ya göre azalan ve dışbükeydir. Biricik kutup, $\frac{x^{1 - s}}{s - 1}$'in rezidüsü $1$ olan kutbudur.

Madde 2, @eq:anch-l-hurwitz eşitliğinden çıkar. $s = 1$'de sağ tarafın rezidüsü $\frac1q \sum_a \chi(a)$'dır; bu, $\chi \neq \chi_0$ için $0$, $\chi_0$ için $\frac{\varphi(q)}{q}$'dur. Formüller @thm:cif-identity gereğince her yerde geçerlidir.

Madde 3 için @eq:anch-hurwitz-em içine $s = 0$, $K = 0$ ve $N = 0$ koyun. $T_1(0, x) = 0$ olduğundan $R = 0$'dır. Demek ki $\zeta(0, a) = -a + \frac12$'dir. Bunu @eq:anch-l-hurwitz içine yerleştirin ve $\sum_a \chi(a) = 0$'ı kullanın.
:::

::: figure fig:anch-hurwitz {fig=t3-anch-hurwitz width=0.85}
$-3$'ten $4$'e gerçek $\sigma$ ve $a = 1$ (düz çizgi), $\frac34$ (noktalı kesikli), $\frac12$ (kesikli) ve $\frac14$ (noktalı) için $\zeta(\sigma, a)$. Bütün eğrilerin $1$'de kutbu vardır. $\sigma = 0$'da $\frac12 - a$'dan geçerler (noktalar).
:::

::: example ex:anch-l-zero (0'daki değerler)
$L(0, \chi_{-4}) = -\frac14(1 - 3) = \frac12$ ve $L(0, \chi_{-3}) = -\frac13(1 - 2) = \frac13$'tür. $\chi \neq \chi_0$ çift karakter ise $a$ ve $q - a$ sınıfları birlikte $\chi(a)(a + q - a) = q \chi(a)$ verir. Demek ki toplam $\frac q2 \sum_a \chi(a) = 0$ ve $L(0, \chi) = 0$'dır.
:::

$N = 0$ ile @eq:anch-hurwitz-em içinde, sınırlı $\sigma$ ve $|t| \ge 1$ için her terim $|t|$'nin bir kuvvetiyle sınırlıdır. $|t| \le 1$ için $L$'nin sürekli olduğunu kullanın. Demek ki sabit tutulan $\chi \neq \chi_0$ ve $a < b$ için, $\chi$, $a$ ve $b$'ye bağlı öyle $C$ ve $A$ sabitleri vardır ki
$$ |L(\sigma + it, \chi)| \le C (|t| + 2)^A \qquad (a \le \sigma \le b) . $$ {#eq:anch-l-polynomial}

## 1 doğrusunun yakınında

Bölüm 6 ve 8'de modül değişir, dolayısıyla $q$'ya nasıl bağlı olduğunu gösteren bir sınıra ihtiyacımız var. Şunu alın:
$$ \mathcal{L} = \log\big( q (|t| + 2) \big) . $$ {#eq:anch-script-l}

::: proposition prop:anch-near-one (1 doğrusunun yakınında sınırlar)
$c > 0$ olsun. Her $q$, $q$ modülündeki her $\chi \neq \chi_0$ karakteri ve $\sigma \ge 1 - \frac{c}{\mathcal{L}}$ olan her $s = \sigma + it$ için
$$ L(s, \chi) = O_c(\mathcal{L}) , \qquad L'(s, \chi) = O_c(\mathcal{L}^2) . $$ {#eq:anch-near-one}
Sabitler yalnızca $c$'ye bağlıdır.
:::

::: proof
Önce $\sigma \ge \frac12$ olsun. Seriyi $x = q(|t| + 2) = e^{\mathcal{L}}$'de kesin. $n \le x$ için $n^{-\sigma} \le \frac1n n^{c/\mathcal{L}} \le \frac{e^c}{n}$'dir. Demek ki $n \le x$ olan terimlerin toplamı en çok $e^c (1 + \mathcal{L})$'dir. Geri kalanı için @eq:anch-l-tail eşitsizliğini kullanın. $\frac{|s|}{\sigma} \le 1 + 2|t| \le 2(|t| + 2)$ olduğundan geri kalanı en çok $2 q (|t| + 2) x^{-\sigma} = 2 x^{1 - \sigma} \le 2e^c$'dir. Demek ki $|L(s, \chi)| \le e^c (\mathcal{L} + 3)$ olur.

Şimdi $\sigma < \frac12$ olsun. O zaman $\mathcal{L} < 2c$'dir, dolayısıyla $q$ ve $|t|$, $c$ cinsinden sınırlıdır. Ayrıca $q \ge 3$ ve $\mathcal{L} > 1$ olduğundan $\sigma \ge 1 - c$'dir. Demek ki $s$ kompakt bir kümededir ve sonlu sayıda $\chi$ karakteri vardır. Dolayısıyla $|L(s, \chi)|$, $c$ cinsinden sınırlıdır.

Türev için, merkezi $s$ ve yarıçapı $\frac{1}{\mathcal{L}} < 1$ olan çember üzerinde Cauchy kestirimini, yani @eq:cif-estimates eşitsizliğini kullanın. Bunun üzerindeki bir $s'$ noktası için $\mathcal{L}'$, @eq:anch-script-l sayısı olsun. O zaman $|t'| \le |t| + 1$ ve $\mathcal{L}' \le \mathcal{L} + \log\frac32 \le 2\mathcal{L}$'dir. Demek ki $\sigma' \ge 1 - \frac{c + 1}{\mathcal{L}} \ge 1 - \frac{2c + 2}{\mathcal{L}'}$ olur. $c$ yerine $2c + 2$ ile ilk parça gereğince $L(s', \chi) = O_c(\mathcal{L})$'dir.
:::

::: check chk:anch-l-functions
1. $\chi$, $6$ modülünde $\chi_{-3}$'ten indüklenmiş karakter olsun. $L(0, \chi)$'yi iki yolla bulun.
2. Her $\zeta(s, \frac aq)$'nun bir kutbu olduğu hâlde, $\chi \neq \chi_0$ için $L(s, \chi)$ neden tam fonksiyondur?
:::

---
title: İyi kesirlerde küçük değerler
source: content/T8-diophantine-approximation/08-roth/05-drot-small-value.md
source_hash: "9f3085a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Planın 2. adımı, $P$'nin bir türevinin bir rasyonel noktadaki değeri için iki sınırı karşılaştırır. Üst sınır $(\alpha, \dots, \alpha)$ noktasındaki indeksten ve iyi kesirlerden, alt sınır ise paydadan gelir. Liouville'in ispatı en küçük durumdur: $m = 1$ ve $P = f$.

## Derecelerin dengesi

Bir Taylor teriminin çarpanları $\lvert\alpha - p_h/q_h\rvert^{j_h} < q_h^{-(2+\varepsilon)j_h}$ biçimindedir. Bütün $q_h^{d_h}$ sayıları yaklaşık olarak bir $Q$ sayısına eşitse, ağırlığı $w$ olan bir terim yaklaşık $Q^{-(2+\varepsilon)w}$ olur ve bir değerin paydası $\prod_hq_h^{d_h}$, yani yaklaşık $Q^m$ olur. Bu yüzden dereceler şu koşulla seçilmelidir:
$$ d_1\log q_1 \approx d_2\log q_2 \approx \dots \approx d_m\log q_m . $$ {#eq:drot-balance}
@fig:drot-degrees bu çarpımları alanları yaklaşık eşit olan dikdörtgenler olarak çizer.

::: figure fig:drot-degrees {fig=t8-drot-degrees width=0.85}
$m = 4$ için genişliği $\log q_h$ ve yüksekliği $d_h$ olan dikdörtgenler. $d_h\log q_h$ alanları bir $1 + \eta$ çarpanı farkıyla aynıdır. Kesikli çizgili dikdörtgenin alanı $(1 + \eta)d_1\log q_1$'dir.
:::

## Önerme

$\alpha$'yı önceki gibi, @prop:drot-polynomial içindeki $c = 4(1 + H(f))$ ile birlikte sabit tutalım ve $C_1 = 16c\max(1, \lvert\alpha\rvert)$ koyalım. Bu sayı yalnızca $\alpha$'ya bağlıdır.

::: proposition prop:drot-index-at-fractions (İyi kesirlerde indeks) {lean="none: for this chapter only"}
$P \in \mathbb{Z}[x_1, \dots, x_m]$ polinomunun $x_h$'ye göre derecesi en çok $d_h$ olsun, $H(P) \leq c^{d_1+\dots+d_m}$ olsun ve $(\alpha, \dots, \alpha)$ noktasındaki indeksi en az $t$ olsun. $\varepsilon > 0$ ve $\eta > 0$ olsun. $p_1/q_1, \dots, p_m/q_m$ kesirlerinde $p_h$ ve $q_h \geq 1$ tam sayılar olsun ve şunlar sağlansın:

1. her $h$ için $\lvert\alpha - p_h/q_h\rvert < q_h^{-2-\varepsilon}$;
2. her $h$ için $q_h \geq q_1$ ve $q_1^{d_1} \leq q_h^{d_h} \leq q_1^{(1+\eta)d_1}$;
3. $q_1^\eta \geq C_1$.

O zaman $P$'nin $r = (p_1/q_1, \dots, p_m/q_m)$ noktasında aynı ağırlıklarla indeksi en az $t - \frac{m(1 + \eta)^2}{2 + \varepsilon}$ olur.
:::

::: proof
$Q = q_1^{d_1}$ ve $D = d_1 + \dots + d_m$ olsun. Varsayım 3, $q_1 \geq C_1 > 1$ verir, dolayısıyla $Q > 1$ olur. $J$'nin ağırlığı $w \leq t - \frac{m(1 + \eta)^2}{2 + \varepsilon}$ olsun. $\partial_JP(r) = 0$ olduğunu gösterelim. O zaman $r$ noktasındaki sıfırdan farklı her Taylor katsayısının ağırlığı daha büyüktür ve iddia elde edilir. $R = \partial_JP$ olsun.

*Dereceler.* Varsayım 2 gereğince $d_h\log q_h \leq (1 + \eta)d_1\log q_1$ ve $q_h \geq q_1$ olur, dolayısıyla $d_h \leq (1 + \eta)d_1$ ve $D \leq m(1 + \eta)d_1$ olur. Varsayım 3 ile birlikte şunu buluruz:
$$ C_1^D \leq C_1^{m(1+\eta)d_1} \leq q_1^{\eta m(1+\eta)d_1} = Q^{\eta m(1+\eta)} . $$ {#eq:drot-c-power}

*Üst sınır.* $R$'yi $a = (\alpha, \dots, \alpha)$ noktasında @eq:drot-taylor ile açalım:
$$ R(r) = \sum_I\partial_IR(a)\,\prod_{h=1}^m\Bigl(\frac{p_h}{q_h} - \alpha\Bigr)^{i_h} . $$
Toplam, kutunun $I$ noktaları üzerindendir ve bunların sayısı en çok $N \leq 2^D$'dir. @prop:drot-index-rules içindeki kural 3 gereğince $\operatorname{ind}R \geq t - w$ olur, dolayısıyla yalnızca ağırlığı en az $t - w$ olan $I$'ler sıfırdan farklı bir terim verir. Bunlar için, varsayım 1 ve 2 gereğince,
$$ \prod_h\Bigl\lvert\frac{p_h}{q_h} - \alpha\Bigr\rvert^{i_h} < \prod_hq_h^{-(2+\varepsilon)i_h} \leq \prod_hQ^{-(2+\varepsilon)i_h/d_h} \leq Q^{-(2+\varepsilon)(t-w)} , $$
çünkü $q_h \geq Q^{1/d_h}$ ve $t - w \geq 0$. $\partial_IR = \partial_I\partial_JP$ polinomunun en çok $2^D$ tek terimlisi vardır ve @eq:drot-divided-monomial eşitliğinin ikinci sonucu iki kez kullanılırsa katsayıları en çok $4^DH(P) \leq (4c)^D$ olur. Her tek terimli $a$ noktasında en çok $\max(1, \lvert\alpha\rvert)^D$ olur. Buna göre
$$ \lvert R(r)\rvert \leq 2^D \cdot 2^D(4c)^D\max(1, \lvert\alpha\rvert)^D\,Q^{-(2+\varepsilon)(t-w)} = C_1^DQ^{-(2+\varepsilon)(t-w)} . $$

*Alt sınır.* $R$ polinomunun katsayıları tam sayıdır ve $x_h$'ye göre derecesi en çok $d_h$'dir. Dolayısıyla $q_1^{d_1}\cdots q_m^{d_m}R(r)$ bir tam sayıdır. $R(r) \neq 0$ ise varsayım 2 gereğince $\lvert R(r)\rvert \geq \prod_hq_h^{-d_h} \geq Q^{-m(1+\eta)}$ olur.

*Karşılaştırma.* $R(r) \neq 0$ ise Taylor toplamının en az bir terimi $0$ değildir, dolayısıyla üst sınır kesin eşitsizlikle sağlanır. İki sınır ve @eq:drot-c-power birlikte $Q^{-m(1+\eta)} < Q^{\eta m(1+\eta) - (2+\varepsilon)(t-w)}$ verir. $Q > 1$ olduğundan bu, $(2 + \varepsilon)(t - w) < m(1 + \eta) + \eta m(1 + \eta) = m(1 + \eta)^2$ demektir ve $w$'nin seçimiyle çelişir. O hâlde $R(r) = 0$ olur.
:::

## Önermenin verdiği

Yardımcı polinomu önermede yerine koyalım. $t = (\frac12 - \eta)m$ ise $r$ noktasındaki indeks en az şu kadardır:
$$ m\Bigl(\frac12 - \eta - \frac{(1 + \eta)^2}{2 + \varepsilon}\Bigr) . $$ {#eq:drot-gamma}
Küçük $\eta$ için parantez yaklaşık $\frac12 - \frac1{2+\varepsilon} = \frac\varepsilon{2(2 + \varepsilon)} > 0$ olur. Dolayısıyla rasyonel noktadaki indeks en az $m$'nin sabit bir pozitif katıdır. $2$ üssü, parantezin işaret değiştirdiği yerdir. Üssü $\tau$ olan bir kesir, indeksin her birimini bir $Q^{-\tau}$ çarpanına dönüştürür, $(\alpha, \dots, \alpha)$ noktasındaki indeks yaklaşık $\frac m2$'dir ve paydanın bedeli $Q^m$'dir. İkisi $\tau\frac m2 = m$ olduğunda, yani $\tau = 2$ iken buluşur.

::: check chk:drot-small-value
1. $m = 1$ ve $P = f$ alın. Neden $f(p/q) \neq 0$ olur ve ispattaki alt sınır ne söyler?
2. $m = 3$, $q_1 = 10$, $d_1 = 12$ olsun. $q_2 = 10^4$ ve $q_3 = 10^{12}$ için hangi $d_2$ ve $d_3$ değerleri $\eta = \frac16$ ile varsayım 2'yi sağlar?
3. @eq:drot-gamma içindeki parantezi $\varepsilon = 1$ ve $\eta = \frac1{12}$ için bulun.
:::

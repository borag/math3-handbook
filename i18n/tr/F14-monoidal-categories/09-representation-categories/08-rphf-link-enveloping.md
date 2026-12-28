---
title: Hopf cebiri olarak zarf cebirleri
source: content/F14-monoidal-categories/09-representation-categories/08-rphf-link-enveloping.md
source_hash: "03c5ed6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hopf cebiri olarak zarf cebirleri {#sec:rphf-a9-link link=A9}

Bu kısım bölümü A9'a bağlar ve kitabın geri kalanı ona dayanmaz.

$L$, bir $K$ cismi üzerinde bir Lie cebiri olsun. $V$ ve $W$, $L$ üzerinde modüller ise $x \in L$, $V \otimes W$ üzerinde $x (v \otimes w) = xv \otimes w + v \otimes xw$ ile, $V^*$ üzerinde ise $(xf)(v) = -f(xv)$ ile etki eder (@prop:lalg-new-modules). Bu, ilkel bir $x$ ile @thm:rphf-bialgebra ve @prop:rphf-dual örüntüsüdür. Arkasındaki cebir $U(L)$ [[universal-enveloping-algebra|evrensel zarf cebiridir]], çünkü onun modülleri $L$-modülleridir (@prop:pbw-modules).

::: proposition prop:rphf-enveloping (Bir Lie cebirinin Hopf cebiri)
$L$, bir $K$ cismi üzerinde, herhangi bir boyutta bir Lie cebiri olsun.

1. $U(L)$ cebirinin, her $x \in L$'nin ilkel olduğu tam olarak bir Hopf cebiri yapısı vardır. Bu yapıda $x \in L$ için $\varepsilon(x) = 0$ ve $S(x) = -x$'tir ve yapı kodeğişmelidir. Modüllerinin tensör çarpımı ve duali, $L$-modüllerininkilerdir.
2. $K$'nin karakteristiği 0 ise $U(L)$'nin ilkel elemanları $L$'nin elemanlarıdır.
:::

::: proof
*Madde 1.* $x \in L$ için $\Delta(x) = x \otimes 1 + 1 \otimes x$ olsun. $x \otimes 1$ ve $1 \otimes y$ elemanları değişmelidir, dolayısıyla
$$ \Delta(x) \Delta(y) - \Delta(y) \Delta(x) = [x, y] \otimes 1 + 1 \otimes [x, y] = \Delta([x, y]) . $$
@thm:pbw-universal gereğince bu dönüşüm tam olarak bir $\Delta \colon U(L) \to U(L) \otimes U(L)$ cebir homomorfizmasına, $x \mapsto 0$ ise $\varepsilon \colon U(L) \to K$'ye genişler. Bir kocebirin yasaları cebir homomorfizmaları arasında eşitliklerdir, dolayısıyla onları $x \in L$ için kontrol etmek yeterlidir. Orada kobirleşme yasasının her iki yanı $x \otimes 1 \otimes 1 + 1 \otimes x \otimes 1 + 1 \otimes 1 \otimes x$'tir. Kobirim yasaları ve kodeğişmelilik yasası aynı nedenle geçerlidir. @prop:pbw-products gereğince $S(1) = 1$, $S(uv) = S(v) S(u)$ ve $S(x) = -x$ olan bir $S$ doğrusal dönüşümü vardır. $x \in L$ için $S(x) 1 + S(1) x = 0 = \varepsilon(x) 1$'dir, dolayısıyla @lem:hpfm-generators gereğince $S$ bir antipottur. Kobirim ve antipot $\Delta$ ile belirlenir. $x$ elemanı $V \otimes W$ üzerinde $\Delta(x)$ ile, $V^*$ üzerinde $S(x)$ ile etki eder ve bunlar önermeden önceki formüllerdir. $L$, $U(L)$'yi ürettiğinden bu, son iddiayı ispatlar.

*Madde 2.* $(x_i)_{i \in I}$, $I$ üzerinde bir tam sıralamayla, $L$'nin bir tabanı olsun. Hemen hemen hepsi 0 olan doğal sayıların bir $a = (a_i)$ ailesi için $x^{(a)}$, $x_i^{a_i} / a_i!$ elemanlarının $I$'nın sırasındaki çarpımı olsun. @thm:pbw-theorem gereğince bu elemanlar $U(L)$'nin bir tabanıdır. $\Delta(x_i)^n = (x_i \otimes 1 + 1 \otimes x_i)^n$ içinde iki terim değişmelidir. Demek ki binom teoremi $\Delta(x_i^n / n!) = \sum_{j + k = n} x_i^j / j! \otimes x_i^k / k!$ verir. Bütün $i$'ler üzerinden sırayla alınan çarpım şudur:
$$ \Delta(x^{(a)}) = \sum_{b + c = a} x^{(b)} \otimes x^{(c)} . $$ {#eq:rphf-divided}
$u = \sum_a k_a x^{(a)}$ ilkel olsun. $b \ne 0$ ve $c \neq 0$ için $x^{(b)} \otimes x^{(c)}$'nin katsayısı $\Delta(u)$ içinde $k_{b + c}$, $u \otimes 1 + 1 \otimes u$ içinde ise 0'dır. Demek ki $a_i$'lerin toplamı en az 2 ise $k_a = 0$ olur. $1 \otimes 1$'in katsayısı $k_0 = 2 k_0$ verir, dolayısıyla $k_0 = 0$'dır. Buna göre $u$, $x_i$'lerin bir doğrusal bileşimidir.
:::

Demek ki karakteristik 0'da $U(L)$ Hopf cebiri, $K[G]$ grup cebirinin $G$'yi grup benzeri elemanları olarak hatırlaması gibi, $L$ Lie cebirini $xy - yx$ paranteziyle birlikte hatırlar. Karakteristik $p > 0$'da, $L \ne 0$ ise madde 2 geçerli değildir. $x \in L$ için $x^p$ elemanı da ilkeldir, çünkü uçlar arasındaki binom katsayıları $p$ ile bölünür. $x \neq 0$ ise, $L$'nin $x$'i içeren bir tabanı için @thm:pbw-theorem gereğince, $x^p$, $L$'nin içinde değildir.

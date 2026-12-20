---
title: Fatou lemması
source: content/N6-measure/06-convergence-theorems/03-mct-fatou.md
source_hash: "d8abd9f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dizi yakınsamadığında da, alt limitinin integralinin dizinin integralleriyle nasıl karşılaştığını sorabiliriz. @fig:mct-fatou iki kare arasında sıçrayan bir dizi gösteriyor: $n$ tek ise $f_n = \mathbf{1}_{[0, 1]}$, $n$ çift ise $f_n = \mathbf{1}_{[1, 2]}$.

::: figure fig:mct-fatou {fig=n6-mct-fatou width=0.85}
$f_n$ fonksiyonları sırayla $\mathbf{1}_{[0, 1]}$ (soldaki kare) ve $\mathbf{1}_{[1, 2]}$ (sağdaki kare) olur. Her birinin integrali $1$'dir. Alt limitleri $\liminf_n f_n$, yalnızca karelerin buluştuğu $1$ noktasında (işaretli nokta) $1$'dir, başka her yerde $0$'dır. Bu yüzden integrali $0$'dır.
:::

Her $\int f_n = 1$ olur. $x \ne 1$ noktasında $f_n(x)$ dizisi sonsuz kez $0$ değerini alır, dolayısıyla $\liminf_n f_n(x) = 0$ ve $\int \liminf_n f_n = 0 < 1 = \liminf_n \int f_n$ bulunur.

## Lemma

::: theorem thm:mct-fatou (Fatou lemması)
$f_1, f_2, \dots$, $X \to [0, \infty]$ ölçülebilir fonksiyonlar olsun. O zaman
$$ \int \liminf_{n \to \infty} f_n \, d\mu \le \liminf_{n \to \infty} \int f_n \, d\mu . $$ {#eq:mct-fatou}
:::

Bu eşitsizliğe **Fatou lemması** (Fatou's lemma) denir. Yakınsaklık gerektirmez: alt limit her dizi için vardır.

::: proof
$g_k = \inf_{n \ge k} f_n$ olsun. Bunlar @thm:mfn-limits gereğince ölçülebilirdir ve $\liminf_n f_n$ fonksiyonuna doğru artar. Her $n \ge k$ için $g_k \le f_n$ olur, dolayısıyla $\int g_k \le \int f_n$ ve buradan $\int g_k \le \inf_{n \ge k} \int f_n$ çıkar. @thm:mct-monotone gereğince
$$ \int \liminf_n f_n = \lim_k \int g_k \le \lim_k \inf_{n \ge k} \int f_n = \liminf_n \int f_n . $$
:::

Sözle söylersek: limitte kütle kaybedilebilir ama kazanılamaz. @sec:mct-escape kısmındaki üç dizi kesin eşitsizlik, yani $0 < 1$ verir. @fig:mct-fatou içindeki dizi de verir ve o yakınsak bile değildir.

## İki kullanım

Lemma çoğu zaman şu biçimde kullanılır.

::: corollary cor:mct-fatou-bound
$f_n \ge 0$ ve $f$ ölçülebilir olsun; hemen her yerde $f_n \to f$ ve her $n$ için $\int f_n \le C$ olsun. O zaman $\int f \le C$ olur.
:::

::: proof
Hemen her yerde $f = \liminf_n f_n$ olur. Dolayısıyla @prop:lint-zero-ae ve @thm:mct-fatou gereğince $\int f = \int \liminf_n f_n \le \liminf_n \int f_n \le C$ bulunur.
:::

Örneğin, $\mathbb{R}$ üzerindeki $f_n$ olasılık yoğunluklarının hemen her yerdeki limiti $f$ için $\int f \le 1$ olur. Bu değer daha küçük de olabilir: $\frac1n \mathbf{1}_{[0, n]}$ yoğunlukları $0$'a yakınsar.

Eşitsizlik ters çevrilemez ve $f_n \ge 0$ koşulu kaldırılamaz. $f_n = -t_n = -n \mathbf{1}_{(0, 1/n)}$ için $\liminf_n f_n = 0$ ama $\int f_n = -1$ olur, dolayısıyla $\int \liminf_n f_n = 0 > -1$ bulunur. $t_n$ iğnelerinin kendileri için de $\int \limsup_n t_n = 0 < 1 = \limsup_n \int t_n$ olur. Kaybedilen kütle $\limsup$ ile geri kazanılamaz.

::: check chk:mct-fatou
1. $n$ çift ise $f_n = \mathbf{1}_{[0, 1]}$, $n$ tek ise $f_n = 2 \cdot \mathbf{1}_{[0, 1/2]}$ olsun. @eq:mct-fatou eşitsizliğinin iki tarafını da hesaplayın.
2. İspatta, $f_n$ yakınsamasa bile $g_k$ neden ölçülebilirdir?
3. Her noktada $0$'a yakınsayan ve $\int f_n = n$ olan bir $f_n \ge 0$ dizisi verin.
:::

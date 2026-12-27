---
title: "Birim kökler"
source: content/T5-local-fields/06-unramified-ramified/08-lunr-cyclotomic.md
source_hash: "702ca6d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi $p$ ile aralarında asal olan birim kökler dallanmamış genişlemeler verir. Mertebesi $p$'nin bir kuvveti olan birim kökler karşıt durumu verir.

::: theorem thm:lunr-cyclotomic (Mertebesi $p$'nin bir kuvveti olan birim kökler) {lean="none: this library has only one step of the proof, the shifted cyclotomic polynomial"}
$p$ bir asal, $n \geq 1$ ve $\zeta \in \bar{\mathbb{Q}}_p$, mertebesi $p^n$ olan bir birim kök olsun. $L = \mathbb{Q}_p(\zeta)$ olsun.

1. $L/\mathbb{Q}_p$, $\varphi(p^n) = p^{n - 1}(p - 1)$ dereceli tam dallanan bir genişlemedir.
2. $1 - \zeta$, $L$'nin, normu $N_{L/\mathbb{Q}_p}(1 - \zeta) = p$ olan bir yerel üretecidir ve $\mathcal{O}_L = \mathbb{Z}_p[\zeta]$'dır.
3. $L/\mathbb{Q}_p$ Galois'dır ve $\sigma(\zeta) = \zeta^a$ olmak üzere $\sigma \mapsto a$, bir $\operatorname{Gal}(L/\mathbb{Q}_p) \to (\mathbb{Z}/p^n)^\times$ izomorfizmasıdır.
:::

::: proof
$\zeta$ sayısı şunun bir köküdür:
$$ \Phi_{p^n}(x) = \frac{x^{p^n} - 1}{x^{p^{n - 1}} - 1} = \sum_{j = 0}^{p - 1} x^{jp^{n - 1}} . $$
$g(x) = \Phi_{p^n}(x + 1)$ olsun. Bu, $p^{n - 1}(p - 1)$ dereceli monik bir polinomdur. $p$ modülünde $(x + 1)^{p^n} - 1 = x^{p^n}$ ve $(x + 1)^{p^{n - 1}} - 1 = x^{p^{n - 1}}$'dir. Demek ki $g(x)$'in indirgemesi $x^{p^{n - 1}(p - 1)}$'dir. Sabit terim $g(0) = \Phi_{p^n}(1) = p$'dir. Dolayısıyla $g(x)$, $\zeta - 1$ kökü olan bir Eisenstein polinomudur. @thm:lunr-eisenstein gereğince 1. madde geçerlidir, $\zeta - 1$ bir yerel üreteçtir ve $\mathcal{O}_L = \mathbb{Z}_p[\zeta - 1] = \mathbb{Z}_p[\zeta]$'dır.

$\zeta$'nın eşlenikleri $\Phi_{p^n}(x)$'in bütün kökleridir, dolayısıyla $1 - \zeta$'nın normu $\Phi_{p^n}(1) = p$'dir.

$L$, $\zeta$'nın bütün kuvvetlerini içerir, dolayısıyla Galois'dır. $\sigma \mapsto a$ dönüşümü, mertebesi $\varphi(p^n) = [L : \mathbb{Q}_p]$ olan bir gruba giden birebir bir homomorfizmadır. Demek ki bir izomorfizmadır.
:::

$\mathbb{Q}$ için bütün siklotomik polinomların indirgenemezliğine (A5, @thm:cycl-irreducible) gerek duymuştuk. $\mathbb{Q}_p$ üzerinde $\Phi_m(x)$ polinomu yalnızca özel $m$'ler için indirgenemezdir. Sıradaki sonuç çarpanlarının derecelerini söyler.

::: corollary cor:lunr-cyclotomic (Bütün birim kökler) {lean="none: Mathlib has no p-adic cyclotomic fields with their ramification index and residue degree"}
$p \nmid m'$ ve $n \geq 0$ ile $m = p^nm'$ olsun ve $\zeta_m \in \bar{\mathbb{Q}}_p$, mertebesi $m$ olan bir birim kök olsun. $r$, $p$'nin $(\mathbb{Z}/m')^\times$'teki mertebesi olsun. O zaman $L = \mathbb{Q}_p(\zeta_m)$ için şu geçerlidir:
$$ e(L/\mathbb{Q}_p) = \varphi(p^n) , \qquad f(L/\mathbb{Q}_p) = r , \qquad \mathcal{O}_L = \mathbb{Z}_p[\zeta_m] . $$ {#eq:lunr-cyclotomic}
$L$, dallanmamış $\mathbb{Q}_p(\zeta_{m'})$ cismi ile tam dallanan $\mathbb{Q}_p(\zeta_{p^n})$ cisminin bileşik cismidir.
:::

::: proof
$\zeta_m$'nin kuvvetleri arasında mertebeleri $m'$ ve $p^n$ olan birim kökler vardır ve bunların çarpımı aynı grubu üretir. Demek ki $L$ bu bileşik cisimdir. $\mathbb{Q}_p(\zeta_{m'})$ cismi $r$ dereceli dallanmamış bir genişlemedir ve tam sayıları $\mathbb{Z}_p[\zeta_{m'}]$'dür (@cor:lunr-each-degree, @thm:lunr-unramified). $p$ sayısı bu cismin bir yerel üretecidir. Demek ki son ispattaki $g(x)$ polinomu onun üzerinde bir Eisenstein polinomudur ve gerisini @thm:lunr-eisenstein verir.
:::

@fig:lunr-cyclotomic iki yönü gösterir.

::: figure fig:lunr-cyclotomic {fig=t5-lunr-cyclotomic width=0.9}
$m = p^nm'$ ile, bir bileşik cisim olarak $\mathbb{Q}_p(\zeta_m)$ cismi. Sola doğru yukarı çıkan adımlar, $(\mathbb{Z}/p^n)^\times$ grubuyla tam dallanır. Sağa doğru yukarı çıkan adımlar, $p$'nin $(\mathbb{Z}/m')^\times$'te ürettiği devirli grupla, dallanmamıştır. Aşağıdaki örnek $p = 2$ ve $m = 12$'dir.
:::

$m = 12$ ve $p = 2$ için, $e = 2$ ve $f = 2$ ile $\mathbb{Q}_2(\zeta_{12}) = \mathbb{Q}_2(i, \zeta_3)$'tür.

::: example ex:lunr-cyclotomic-table (Küçük mertebeler)
Tablo, @eq:lunr-cyclotomic ile, $\mathbb{Q}_p(\zeta_m)$'nin $e$ ve $f$'sini verir.

| $m$ | $p = 2$ | $p = 3$ | $p = 5$ | $p = 7$ |
| --- | --- | --- | --- | --- |
| $3$ | $1$, $2$ | $2$, $1$ | $1$, $2$ | $1$, $1$ |
| $5$ | $1$, $4$ | $1$, $4$ | $4$, $1$ | $1$, $4$ |
| $7$ | $1$, $3$ | $1$, $6$ | $1$, $6$ | $6$, $1$ |
| $9$ | $1$, $6$ | $6$, $1$ | $1$, $6$ | $1$, $3$ |
| $16$ | $8$, $1$ | $1$, $4$ | $1$, $4$ | $1$, $2$ |
| $20$ | $2$, $4$ | $1$, $4$ | $4$, $1$ | $1$, $4$ |
| $21$ | $1$, $6$ | $2$, $6$ | $1$, $6$ | $6$, $1$ |

Her satır, $\varphi(m)$ dereceli tek bir $\mathbb{Q}(\zeta_m)$ cismine aittir ve onun $p$'nin üstündeki yerlerinin sayısı $\frac{\varphi(m)}{ef}$'dir (@thm:lext-tensor). $m = 7$ ve $p = 2$ için $\frac63 = 2$ yer vardır. Bunlar, @ex:lunr-q2-cubic örneğindeki $\eta$'nın iki değerine karşılık gelir. $m = 20$ ve $p = 5$ için $\frac84 = 2$ yer vardır, çünkü $i \in \mathbb{Q}_5$'tir.
:::

$p$-inci birim köklerin cismi uysaldır ve derecesi $p - 1$'dir. Demek ki @thm:lunr-tame gereğince onu $\mathbb{Q}_p$'nin bir yerel üretecinin bir kökü üretir. Bu hangi yerel üreteçtir?

::: proposition prop:lunr-zeta-p ($p$-inci birim köklerin cismi) {lean="none: Mathlib has no p-adic cyclotomic fields"}
$\zeta$, mertebesi $p$ olan bir birim kök olsun. O zaman şu geçerlidir:
$$ \mathbb{Q}_p(\zeta) = \mathbb{Q}_p(\sqrt[p - 1]{-p}) . $$ {#eq:lunr-zeta-p}
:::

::: proof
$\lambda = 1 - \zeta$ olsun. Norm formülü şunu söyler: $p = \prod_{j = 1}^{p - 1}(1 - \zeta^j)$. Burada
$$ \frac{1 - \zeta^j}{1 - \zeta} = 1 + \zeta + \dots + \zeta^{j - 1} \equiv j \pmod \lambda . $$
Demek ki, Wilson teoremi (@thm:zn-wilson) gereğince, $u \equiv (p - 1)! \equiv -1 \pmod \lambda$ ile $p = \lambda^{p - 1}u$'dur. O zaman $-u$, $\mathbb{Q}_p(\zeta)$'nın bir esas birimidir. $p - 1$, $p$ ile aralarında asal olduğundan @prop:lhen-powers, $-u = z^{p - 1}$ verir. Dolayısıyla $-p = (\lambda z)^{p - 1}$'dir ve $\mathbb{Q}_p(\zeta)$, $x^{p - 1} + p$'nin bir kökünü içerir. Bu, $p - 1 = [\mathbb{Q}_p(\zeta) : \mathbb{Q}_p]$ dereceli bir Eisenstein polinomudur. Demek ki kök, cismi üretir. Öteki kökler bundan, mertebesi $p - 1$'i bölen birim kök çarpanlarıyla ayrılır ve bu birim kökler $\mathbb{Q}_p$'dedir.
:::

::: example ex:lunr-zeta-three (Küçük asallar)
$p = 3$ için cisim $\mathbb{Q}_3(\sqrt{-3})$'tür. Bu, $\mathbb{Q}$ üzerinde de zaten doğrudur. $p = 5$ için $\mathbb{Q}_5(\sqrt[4]{-5})$'tir. $\mathbb{Q}$ üzerinde bu yanlıştır: $\mathbb{Q}(\zeta_5)$ cismi $\mathbb{Q}$ üzerinde devirlidir, dolayısıyla $\mathbb{Q}(\sqrt5)$ onun biricik kuadratik alt cismidir. Ama $\mathbb{Q}(\sqrt[4]{-5})$, $\sqrt{-5}$'i içerir. $\mathbb{Q}_5$'te çelişki yoktur, çünkü $\sqrt{-1} \in \mathbb{Q}_5$'tir.
:::

Bütün bu genişlemeler değişmelidir. T6'da karşıtı ispatlanır: $\mathbb{Q}_p$'nin her sonlu değişmeli genişlemesi bir $\mathbb{Q}_p(\zeta_m)$'nin içindedir. $\mathbb{Q}$ üzerinde bu, Kronecker-Weber teoremidir (@thm:cycl-kronecker-weber).

::: check chk:lunr-cyclotomic
1. $\mathbb{Q}_3(\zeta_{45})$'in $e$ ve $f$'sini bulun.
2. $\Phi_{15}(x)$, $\mathbb{Q}_2$ üzerinde kaç indirgenemez çarpana ayrılır?
3. $v(3) = 1$ olmak üzere, $\mathbb{Q}_3$ üzerinde mertebesi $9$ olan bir $\zeta$ birim kökü için $1 - \zeta^3$'ün değerlemesini hesaplayın.
:::

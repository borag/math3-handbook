---
title: "Bağlantı: bir kümenin büyüklüğü"
source: content/T5-local-fields/02-completions/10-lcmp-link-n6.md
source_hash: "7c30d3df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım ileriye, N6 Ölçü kitabına bakar. Bu kitabın sonraki hiçbir kısmı buna bağlı değildir.

## Bir ölçü çarpanı olarak mutlak değer {#sec:lcmp-n6-link link=N6}

$K$, kalan sınıfı cisminde $q$ eleman olan bir yerel cisim olsun. Toplamsal grubu yerel kompakttır. N6'nın bir teoremi gereğince bir $\mu$ [[haar-measure|Haar ölçüsü]], yani bütün $x \in K$ ve bütün $E$ Borel kümeleri için $\mu(x + E) = \mu(E)$ olan bir ölçü vardır. Kompakt kümelerde sonludur ve boş olmayan açık kümelerde pozitiftir. Bu özelliklerle $\mu$, sabit bir çarpan dışında biriciktir (@thm:rmk-haar). Çarpanı $\mu(\mathcal{O}_K) = 1$ olacak biçimde seçeriz.

$\mathcal{O}_K$ halkası, $\pi^n\mathcal{O}_K$'nin $q^n$ ötelemesinin ayrık birleşimidir (@exr:lcmp-index). Bunların ölçüsü aynıdır, dolayısıyla $\mu(\pi^n\mathcal{O}_K) = q^{-n}$ olur. $\mathbb{Q}_p$'nin, yarıçapı $p^{-n}$ olan bir diskinin ölçüsü $p^{-n}$'dir. Birimlerin ölçüsü $\mu(U_K) = \mu(\mathcal{O}_K) - \mu(\pi\mathcal{O}_K) = 1 - \frac1q$'dur.

::: proposition prop:lcmp-haar (Bir çarpan olarak normalleştirilmiş mutlak değer) {lean="none: Mathlib has the Haar character of a field, but not its equality with the normalized absolute value"}
$x \in K^\times$ ve her $E \subseteq K$ Borel kümesi için $\mu(xE) = \lvert x \rvert_K \, \mu(E)$ olur.
:::

::: proof
$x$ ile çarpma, $K$'nin bir homeomorfizması ve toplamsal grubunun bir otomorfizmasıdır. Demek ki $E \mapsto \mu(xE)$ de bir Haar ölçüsüdür ve bir $c > 0$ sayısıyla $c\mu$'dür. $E = \mathcal{O}_K$ ve bir $u$ birimiyle $x = \pi^nu$ alın. O zaman $xE = \pi^n\mathcal{O}_K$ ve $c = \mu(\pi^n\mathcal{O}_K) = q^{-n} = \lvert x \rvert_K$ olur; $n < 0$ için bunun nedeni $\mathcal{O}_K = \pi^{-n}(\pi^n\mathcal{O}_K)$ olmasıdır.
:::

Formülün Arşimetçi yerel cisimler için de anlamı vardır. $\mathbb{R}$ üzerinde çarpan, alışılmış $\lvert x \rvert$'tir. $\mathbb{C}$ üzerinde $\lvert x \rvert^2$'dir, çünkü $x$ ile çarpma alanları $\lvert x \rvert^2$ katına çıkarır. Bu, bir sayı cisminin çarpım formülünün bir karmaşık yerde gerektirdiği karedir (@thm:padl-places). Demek ki tek bir tanım bütün yerlerde doğru çarpanı verir: $x$ ölçüyü ne kadar gerer?

---
title: "Bağlantı: yaklaşım ve kafesler uzayı"
source: content/T8-diophantine-approximation/01-dirichlet/09-dgeo-link-g12.md
source_hash: "74a77b18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım G12 Lie Grupları cildinin okurları içindir. Sonraki bölümler bu kısma dayanmaz. Bir köşegen matrisler grubu $\Lambda_A$ kafesini hareket ettirdiğinde $A$'nın yaklaşım özellikleri görünür olur.

## Yaklaşım ve kafesler uzayı {#sec:dgeo-link-lattices link=G12}

$N = m + n$ olsun. Eş hacmi $1$ olan, $\mathbb{R}^N$ içindeki bütün kafeslerin $X_N$ uzayı, $SL(N, \mathbb{R})/SL(N, \mathbb{Z})$ bölümüdür (G12, @def:mahl-space-of-lattices). Gerçek bir $n \times m$ matrisi $A$ için @eq:dgeo-lattice-of-system ile verilen $\Lambda_A$ kafesi, $X_N$ uzayının bir noktasıdır. $t \geq 0$ için $g_t$, $g_t(x, y) = (e^{-nt}x, e^{mt}y)$ ile verilen, $\mathbb{R}^m \times \mathbb{R}^n$ uzayının doğrusal dönüşümü olsun. Determinantı $1$'dir, bu yüzden $X_N$ uzayının noktalarını hareket ettirir.

::: theorem thm:dgeo-dani (Dani karşılık gelmesi) {lean="none: Mathlib has neither the space of lattices nor Mahler's criterion"}
Gerçek bir $n \times m$ matrisi $A$, ancak ve ancak $\{ g_t\Lambda_A : t \geq 0 \}$ yörüngesinin $X_N$ içindeki kapanışı kompakt ise kötü yaklaşılabilirdir.
:::

::: proof
$T = e^t$ diyelim. $\Lambda_A$ kafesinin sıfırdan farklı bir vektörü, $(q, p) \neq (0, 0)$ olmak üzere $(q, Aq - p)$ biçimindedir ve $g_t$ altındaki görüntüsü $(T^{-n}q, T^m(Aq - p))$ olur. Buna göre @lem:dgeo-bad-box gereğince $A$, ancak ve ancak şu koşul sağlanıyorsa kötü yaklaşılabilirdir: öyle bir $\delta > 0$ vardır ki sıfırdan farklı bütün $v \in g_t\Lambda_A$ ve bütün $t \geq 0$ için $|v|_\infty \geq \delta$ olur. $|v|_\infty \leq |v|_2 \leq \sqrt N\,|v|_\infty$ olduğundan burada uzunluğu kullanabiliriz. Mahler ölçütü gereğince (G12, @thm:mahl-mahler) bu, kapanışın kompakt olmasıyla aynı şeydir.
:::

G12, @thm:mahl-dani $m = n = 1$ durumunu ele alır ve kesin sabiti verir. Genel durumu Dani ispatlamıştır [@dani1985].

::: check chk:dgeo-link-lattices
1. $m = n = 1$ ve $A = 0$ olsun. $g_t\Lambda_A$ kafesinin hangi vektörü $0$'a yakınsar?
2. Bu bölümün hangi sonucu, $\Lambda_A$ kafesinin yörüngesinin ancak ve ancak $\Lambda_{A^{\mathsf T}}$ kafesinin yörüngesi sınırlı ise sınırlı olduğunu söyler?
:::

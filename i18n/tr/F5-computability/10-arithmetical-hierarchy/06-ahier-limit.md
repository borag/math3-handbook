---
title: Limit lemması
source: content/F5-computability/10-arithmetical-hierarchy/06-ahier-limit.md
source_hash: "2ccc16eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\Delta_2$ kümelerinin ikinci bir betimlemesi kâhine ihtiyaç duymaz: bir program tahmin yürütür ve fikrini yalnızca sonlu sayıda kez değiştirir.

::: definition def:ahier-limit-computable (Limitte hesaplanabilir)
Bir $f \colon \mathbb{N} \to \mathbb{N}$ tam fonksiyonuna, $f(x) = \lim_{s \to \infty} g(x, s)$ eşitliğini her $x$ için sağlayan tam hesaplanabilir bir $g \colon \mathbb{N}^2 \to \mathbb{N}$ varsa **limitte hesaplanabilir** (limit computable) denir. Gösterge fonksiyonu limitte hesaplanabilir olan kümeye de limitte hesaplanabilir denir.
:::

::: lean def:ahier-limit-computable
:::

Durma kümesi limitte hesaplanabilirdir. $P_e$ programı $e$ girdisinde $s$ adım içinde duruyorsa $g(e, s) = 1$, aksi hâlde $g(e, s) = 0$ olsun. Tahmin en çok bir kez değişir ve limiti $\chi_K(e)$ olur.

::: theorem thm:ahier-limit (Limit lemması) {lean="none: the proof needs the use principle, which this library has not stated yet"}
$A \subseteq \mathbb{N}$ kümesi için aşağıdakiler denktir:

1. $A$, $\Delta_2$'dir;
2. $A \le_T \emptyset'$;
3. $A$ limitte hesaplanabilirdir.
:::

::: proof
($1 \Leftrightarrow 2$) Bu, @thm:ahier-post teoreminin $n = 1$ için 3. maddesidir.

($2 \Rightarrow 3$) @prop:ahier-empty-jump ve @prop:ahier-preorder gereğince $A \le_T K$ olur. $e$ kâhinli programı, $K$ kâhiniyle $\chi_A$'yı hesaplasın. $K[s]$, $P_d$ programının $d$ girdisinde $s$ adım içinde durduğu $d < s$ sayılarının kümesi olsun. Bu sonlu kümeler artar ve birleşimleri $K$ olur. $g(x, s)$, $e$ programının $x$ girdisinde $K[s]$ kâhiniyle $s$ adım içinde durması hâlinde çıktısı, aksi hâlde $0$ olsun. $x$'i sabitleyin. $K$ kâhiniyle yapılan çalışma bir $t$ için $t$ adımda durur ve yalnızca bir $u$ sayısının altındaki sayıları sorar. Öyle bir $s_0 \ge t$ vardır ki her $s \ge s_0$ için $K[s] \cap \{ 0, \dots, u - 1 \} = K \cap \{ 0, \dots, u - 1 \}$ olur. Bu $s$ değerleri için @prop:ahier-use gereğince $g(x, s) = \chi_A(x)$ olur.

($3 \Rightarrow 1$) $\chi_A = \lim_s g(\cdot, s)$ ise
$$ x \in A \iff \exists s \, \forall t \ge s \; g(x, t) = 1, \qquad x \notin A \iff \exists s \, \forall t \ge s \; g(x, t) = 0 . $$
Dolayısıyla $A$ hem $\Sigma_2$ hem $\Pi_2$'dir.
:::

## Bir $\Pi_2$ kümesi için tahminler

$\mathrm{Tot}$, $\Delta_2$ değildir (@sec:ahier-post), bu yüzden onun için hiçbir tahmin yakınsamaz. Ama başka türden bir tahmini vardır. $\ell(e, s)$, $P_e$ programının her $x < n$ girdisinde $s$ adım içinde durduğu en büyük $n \le s$ sayısı olsun. $\ell(e, s) > \ell(e, s - 1)$ ise $s \ge 1$ aşamasına genişleyen aşama denir.

::: algorithm alg:ahier-limit (Tamlık için tahmin)
Girdi: bir $P_e$ programı ve bir $s$ aşaması. Çıktı: $1$ ya da $0$.

1. $\ell(e, s)$ ve $\ell(e, s - 1)$ değerlerini hesaplayın. Bunun için $P_e$ programını, biri zamanında durmayana kadar $0, 1, 2, \dots$ girdilerinde çalıştırın.
2. $s \ge 1$ ve $\ell(e, s) > \ell(e, s - 1)$ ise $1$, aksi hâlde $0$ döndürün.
:::

```go file=examples/F5/hier/limit.go region=guess
if s > 0 && Length(p, s) > Length(p, s-1) {
    return 1
}
return 0
```

::: proposition prop:ahier-expansionary (Genişleyen aşamalar) {lean="none: the proof is long and is left to a later pass"}
Ancak ve ancak @alg:ahier-limit algoritmasının tahmini sonsuz sayıda aşamada $1$ ise $e \in \mathrm{Tot}$ olur.
:::

::: proof
$\ell(e, s)$ uzunluğu $s$ arttıkça hiç azalmaz. $P_e$ tam ise ve bir $n$ verilmişse, $n$'nin altındaki girdilerdeki durma zamanlarını sınırlayan bir $s \ge n$ alın. O zaman $\ell(e, s) \ge n$ olur, yani $\ell$ sınırsızdır ve sonsuz sayıda aşamada yükselir. $P_e$ programı $x_0$ girdisinde durmuyorsa $\ell(e, s) \le x_0$ olur, dolayısıyla en çok $x_0$ kez yükselir.
:::

Bu, $\forall s \, \exists t > s \, g(e, t) = 1$ $\Pi_2$ biçimidir. @fig:ahier-limit iki tür tahmini karşılaştırıyor. Geriye sayan $P_{1298} = \mathrm{dec}(1, 3), \mathrm{dec}(0, 1)$ programı $x$ girdisinde $2x + 1$ adımda durur, bu yüzden tahmini, numarası tek sayı olan aşamalarda $1$'dir. `Three` $= \mathrm{dec}(1, 5), \mathrm{dec}(1, 5), \mathrm{dec}(1, 5), \mathrm{dec}(0, 4)$ programı $0$, $1$ ve $2$ girdilerinde sırasıyla $1$, $2$ ve $3$ adımda durur, daha büyük girdilerde döngüye girer.

::: figure fig:ahier-limit {fig=f5-ahier-limit width=1.0}
Üst: $e \in K$ için tahminler; $P_2$, $1$. aşamada $1$'e geçer, $P_{374}$ ise $749$. aşamada geçer, $P_{22}$ ise $0$'da kalır. Alt: $P_{1298}$ ve `Three` için tamlık tahminleri.
:::

::: check chk:ahier-limit
1. $\overline{K}$ için bir tahmin verin. Kaç kez değişebilir?
2. $P_{22} = \mathrm{dec}(0, 1)$ için $\ell(22, s)$ nedir?
3. @thm:ahier-limit teoreminin ispatı neden $s_0 \ge t$ seçiyor?
:::

---
title: "Yüzeyler üzerindeki doğrular"
source: content/G7-algebraic-varieties/10-grassmannians/05-grsm-lines.md
source_hash: "b89281a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Koşulları saymak

$\mathbb{P}^3$ içindeki bir düzlem, doğruların bir $\mathbb{P}^2$'sini içerir. $x_0x_3 = x_1x_2$ kuadriği, her biri tek bir parametreye bağlı iki doğru ailesi içerir (@ex:mrat-quadric). Daha yüksek dereceli yüzeylerde ne olur?

$F \ne 0$; $x_0, x_1, x_2, x_3$'te derecesi $d \ge 1$ olan bir form ve $X = V(F) \subset \mathbb{P}^3$ olsun. Bir $L$ doğrusu ancak ve ancak $F$'nin $L$'ye kısıtlaması $0$ ise $X$ içindedir. Bu kısıtlama, iki değişkenli, $d + 1$ katsayısı olan $d$ dereceli bir formdur. Demek ki $L$'nin dört parametresi üzerinde $d + 1$ koşulumuz vardır. Boyutu $3 - d$ olan bir aile bekleriz: $3$ dereceli bir yüzeyin sonlu sayıda doğrusu olmalı, $4$ dereceli bir yüzeyin ise hiç doğrusu olmamalıdır.

Bu bir tahmindir. Bir **yüzey üzerindeki doğruların varyetesi** (variety of lines on a surface), $X = V(F)$ yüzeyi için, $L \subset X$ olan $L \in \mathrm{Gr}(2, 4)$ doğrularının $\mathcal{L}(X)$ kümesidir. Bu küme, şu üzerinde bulunma varyetesinin bir izdüşümünün lifidir:
$$ J = \{ (L, [F]) \in \mathrm{Gr}(2, 4) \times \mathbb{P}(S_d) : F = 0 \text{, şunun üzerinde: } L \} \ \to \ \mathbb{P}(S_d) $$ {#eq:grsm-lines-incidence}
Bu varyete @prop:grsm-incidence önermesindendir, dolayısıyla $\mathcal{L}(X)$, $\mathrm{Gr}(2, 4)$'ün kapalı bir alt kümesidir. Burada $S = k[x_0, x_1, x_2, x_3]$'tür.

::: example ex:grsm-three-lines (Üç doğrusu olan bir kübik yüzey)
$\mathbb{P}^3$'ün koordinatlarını $x, y, z, w$ ile gösterin ve $X$, $xyz = w^3$ yüzeyi olsun. $w = 0$ düzleminde denklem $xyz = 0$ olur. Demek ki $X$; $x = w = 0$, $y = w = 0$ ve $z = w = 0$ doğrularını içerir (@fig:grsm-three-lines). Başka doğru yoktur.

Bunu görmek için $L \subset X$, $w = 0$ düzleminde bulunmayan bir doğru olsun. $L$ üzerinde dört koordinat $x, y, z, w \in k[s, t]$ doğrusal formlarıdır ve $w \ne 0$'dır. $k[s, t]$ içinde $xyz = w^3$ olur. $w$ doğrusal formu indirgenemezdir ve $k[s, t]$'de tek türlü çarpanlama vardır. Demek ki $x$, $y$ ve $z$, $w$'nin sabit katlarıdır. Ama o zaman $w$'nin sıfırında dört koordinatın hepsi $0$'dır; bu ise $\mathbb{P}^3$'ün bir noktası için olanaksızdır. İspat her karakteristikte geçerlidir.
:::

::: figure fig:grsm-three-lines {fig=g7-grsm-three-lines width=0.62}
$xyz = w^3$ yüzeyinin üç doğrusu, $w = 0$ düzlemindeki bir üçgenin kenarlarıdır. Bu düzlemin dışındaki bir doğru yüzeyin içinde bulunmaz.
:::

## Her kübik yüzey bir doğru içerir

::: theorem thm:grsm-lines-surfaces (Yüzeyler üzerindeki doğrular) {lean="none: Mathlib has no incidence variety of lines and surfaces and no theorem on the dimension of fibres, so the lines on surfaces have no statement there"}
$S_d$, $k$ üzerinde dört değişkenli $d$ dereceli formların uzayı olsun.

1. $3$ dereceli her $F \ne 0$ formu için $V(F) \subset \mathbb{P}^3$ yüzeyi bir doğru içerir.
2. $\mathbb{P}(S_3)$'ün, içindeki her $[F]$ için $V(F)$ yüzeyinin yalnızca sonlu sayıda doğru içerdiği, boş olmayan açık bir alt kümesi vardır.
3. $d \ge 4$ için $\mathbb{P}(S_d)$'nin, içindeki her $[F]$ için $V(F)$ yüzeyinin hiçbir doğru içermediği, boş olmayan açık bir alt kümesi vardır.
:::

::: proof
$N = \dim \mathbb{P}(S_d)$ olsun. $r = 2$ ve $n = 4$ ile @prop:grsm-incidence gereğince, @eq:grsm-lines-incidence içindeki $J$ varyetesi projektiftir ve indirgenemezdir ve
$$ \dim J = 4 + N - (d + 1) = N + 3 - d . $$
$\pi : J \to \mathbb{P}(S_d)$ izdüşüm olsun. $\pi(J)$ görüntüsü, $V(F)$'nin bir doğru içerdiği $[F]$'lerin kümesidir. Kapalıdır (@cor:mrat-image). $J$ indirgenemez olduğundan o da indirgenemezdir ve $\dim \pi(J) \le \dim J$ olur (@thm:vdim-fibres).

*Derece en az 4.* Bu durumda $\dim \pi(J) \le N + 3 - d < N$ olur. Demek ki $\pi(J) \ne \mathbb{P}(S_d)$'dir ve $\pi(J)$'nin tümleyeni 3. maddedeki açık kümedir.

*Derece 3.* Bu durumda $\dim J = N$'dir. @ex:grsm-three-lines gereğince $\pi$'nin $[xyz - w^3]$ noktası üzerindeki lifinin tam üç noktası vardır, dolayısıyla boyutu $0$'dır. $J \to \pi(J)$'ye uygulanan @thm:vdim-fibres teoreminin 1. maddesi gereğince, bu lifin her bileşeninin boyutu en az $\dim J - \dim \pi(J)$'dir. Demek ki $\dim \pi(J) \ge \dim J = N$ olur. İndirgenemez $\mathbb{P}(S_3)$ varyetesinin boyutu $N$ olan kapalı bir alt kümesi uzayın tamamıdır. Demek ki $\pi$ örtendir; bu da 1. maddedir. @thm:vdim-fibres teoreminin 2. maddesi gereğince, üzerinde liflerin saf boyutunun $N - N = 0$ olduğu, boş olmayan açık bir küme vardır. Bu lifler sonlu kümelerdir.
:::

Pürüzsüz bir kübik yüzey üzerindeki doğruların sayısı her zaman aynıdır. Bölüm 11 bunu ispatlar ve sayıyı bulur; oradaki ispat, 1. madde gereğince, bir doğruyla başlar.

::: pitfall pit:grsm-special (Genel, her demek değildir)
3\. madde açık bir kümenin noktaları hakkındadır, $d \ge 4$ dereceli bütün yüzeyler hakkında değildir. $x^d + w^d = y^d + z^d$ yüzeyi her $d$ için $x = y$, $w = z$ doğrusunu içerir. Bir düzlem, $d - 1$ dereceli herhangi bir yüzeyle birlikte, sonsuz çoklukta doğrusu olan $d$ dereceli bir yüzeydir.
:::

Başka cisimler üzerinde 1. madde geçersiz olabilir. @exr:grsm-f2-cubic, $\mathbb{F}_2$ üzerinde, denklemleri $\mathbb{F}_2$ üzerinde olan hiçbir doğru içermeyen pürüzsüz bir kübik yüzey ister.

## Başka dereceler ve boyutlar

$d = 1$ için doğruların varyetesi, Klein kuadriğindeki $\Pi_h$ düzlemidir. $d = 2$ için her yüzey bir doğru içerir (@exr:grsm-quadric-line) ve pürüzsüz bir kuadrik yüzey için doğrular Klein kuadriğinde iki konik oluşturur (@exr:grsm-quadric-conics).

::: example ex:grsm-expected (Hiperyüzeyler üzerindeki doğrular)
$\mathbb{P}^{n - 1}$ içindeki doğruların $2(n - 2)$ parametresi vardır ve $d$ dereceli bir hiperyüzey $d + 1$ koşul verir. Demek ki onun doğrularının ailesinin beklenen boyutu şudur:
$$ 2(n - 2) - (d + 1) . $$ {#eq:grsm-expected}
Bu sayı negatif ise 3. maddenin ispatı, $d$ dereceli genel bir hiperyüzeyin hiçbir doğru içermediğini gösterir. $\mathbb{P}^3$ içindeki kübik yüzeyler, $\mathbb{P}^4$ içindeki $5$ dereceli hiperyüzeyler ve genel olarak $\mathbb{P}^{n - 1}$ içinde $2n - 5$ derecesi için sayı $0$'dır. Bu durumlarda doğruların sayısı sorulabilir. $\mathbb{P}^4$ içinde $5$ derecesi için yanıt $2875$'tir (@exr:grsm-quintic).
:::

::: check chk:grsm-lines
1. 1\. maddenin ispatı $d = 4$ için nerede geçersiz olur?
2. $xyz = w^3$ yüzeyinin sonlu sayıda doğrusu vardır. Bu, ona yakın bir $V(F)$ yüzeyinin, yani $F$'si $xyz - w^3$'ü içeren boş olmayan bir açık kümede bulunan bir yüzeyin, sonlu sayıda doğrusu olduğunu gösterir mi? @cor:vdim-semicontinuous sonucunu kullanın.
3. $\mathbb{P}^4$ içindeki $3$ dereceli bir hiperyüzey üzerindeki doğruların ailesinin beklenen boyutu nedir?
:::

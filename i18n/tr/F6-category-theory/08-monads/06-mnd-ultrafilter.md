---
title: "Ultrafiltre monadı"
source: content/F6-category-theory/08-monads/06-mnd-ultrafilter.md
source_hash: "fe846e28"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir liste biçimsel bir çarpımdır, bir alt küme biçimsel bir en küçük üst sınırdır. Bir ultrafiltre ise biçimsel bir limittir. Bu kısım $\mathsf{Set}$ üzerindeki ultrafiltre monadını kurar ve Manes teoremini ifade eder: bu monadın cebirleri kompakt Hausdorff uzaylarıdır.

## Funktör ve birim

Bir $X$ kümesi üzerindeki bir ultrafiltrenin, her $A \subseteq X$ için $A$'yı ya da $X \setminus A$'yı içeren, $X$ üzerindeki bir $\mathcal{U}$ [[set-filter|filtresi]] olduğunu hatırlayalım (F3, @def:club-ultrafilter). $\beta X$, $X$ üzerindeki ultrafiltrelerin kümesi olsun. Bir $f \colon X \to Y$ fonksiyonu için $\beta f(\mathcal{U}) = f(\mathcal{U}) = \{B \subseteq Y : f^{-1}(B) \in \mathcal{U}\}$ olsun; @prop:fil-image-ultrafilter gereğince bu bir ultrafiltredir. $\eta_X(x) = \{A \subseteq X : x \in A\}$ birimi $x$'i, $x$ noktasındaki esas ultrafiltreye gönderir.

Sonlu bir küme üzerinde her ultrafiltre esastır (@prop:club-finite-principal). Demek ki $X$ sonlu olduğunda $\eta_X \colon X \to \beta X$ birebir örtendir. @fig:mnd-ultrafilter içindeki resim, $3$ nokta üzerindeki $3$ ultrafiltreyi gösterir.

::: figure fig:mnd-ultrafilter {fig=f6-mnd-ultrafilter width=0.95}
$3$ elemanlı bir $X$ kümesinin ultrafiltreleri onun esas ultrafiltreleridir, dolayısıyla $\beta X = X$. Her panel, $X = \{a, b, c\}$ kümesinin $8$ alt kümesini Hasse diyagramıyla gösterir; bir ultrafiltrenin $4$ üyesi renklidir. Solda: $a$'yı içeren kümelerin ultrafiltresi. Ortada: $b$'yi içerenlerinki. Sağda: $c$'yi içerenlerinki. $X$'in alt kümelerinden oluşan $256$ aileden tam olarak $3$ tanesi ultrafiltredir ve bunlar $a$, $b$ ve $c$ noktalarındaki esas ultrafiltrelerdir. Program, sonlu kesişimler ve üst kümeler altında kapalı olan, $\varnothing$'yi içermeyen ve her $A$ için $A$'yı ya da tümleyenini içeren aileleri listeler.
:::

Sonsuz bir küme üzerinde, tümleyeni sonlu olan kümeler bir filtre oluşturur. Ultrafiltre lemması (@thm:club-ultrafilter-exists) gereğince bu filtre bir ultrafiltrenin içindedir ve bu ultrafiltre hiçbir sonlu küme içermez, dolayısıyla esas değildir. Demek ki $\beta \mathbb{N}$, $\mathbb{N}$'den büyüktür. `monad` paketi, $\{0, \dots, n - 1\}$ üzerindeki ultrafiltreleri @alg:mnd-ultrafilter algoritmasıyla listeler.

::: algorithm alg:mnd-ultrafilter (Sonlu bir küme üzerindeki ultrafiltreler)
1. $X$'in alt kümelerinden oluşan her $\mathcal{F}$ ailesi için:
2. | $\varnothing \in \mathcal{F}$ ya da $X \notin \mathcal{F}$ ise $\mathcal{F}$'yi eleyin
3. | her $A \subseteq X$ için: $A$ ve $X \setminus A$'dan $\mathcal{F}$ içinde olanların sayısı bir değilse $\mathcal{F}$'yi eleyin
4. | her $A, B \subseteq X$ için: $A \in \mathcal{F}$, $A \subseteq B$ ve $B \notin \mathcal{F}$ ise ya da $A, B \in \mathcal{F}$ ve $A \cap B \notin \mathcal{F}$ ise $\mathcal{F}$'yi eleyin
5. | $\mathcal{F}$'yi kaydedin
:::

::: lean alg:mnd-ultrafilter
:::

$2^{2^n}$ aile vardır ve her test $O(4^n)$ adım alır, bu yüzden program $n = 4$'te durur. Tam olarak $n$ ultrafiltre bulur ve hepsi esastır. Alt kümeler bit maskeleri olmak üzere, bir ailenin testi şudur.

```go file=examples/F6/monad/monad.go region=ultrafilter
ok := !in(0) && in(full)
for a := 0; a <= full && ok; a++ {
    if in(a) == in(full&^a) { // exactly one of A and X \ A
        ok = false
    }
    for b := 0; b <= full && ok; b++ {
        if in(a) && a&b == a && !in(b) { // upward closed
            ok = false
        }
        if in(a) && in(b) && !in(a&b) { // closed under ∩
            ok = false
        }
    }
}
```

## Çarpma

$A \subseteq X$ için $\widehat{A} = \{\mathcal{U} \in \beta X : A \in \mathcal{U}\}$ olsun. O zaman $\widehat{A \cap B} = \widehat{A} \cap \widehat{B}$, $\widehat{X \setminus A} = \beta X \setminus \widehat{A}$ ve $\widehat{\varnothing} = \varnothing$ olur. $\beta X$ üzerindeki bir $\mathfrak{U}$ ultrafiltresi için şunu alın:
$$ \mu_X(\mathfrak{U}) = \{A \subseteq X : \widehat{A} \in \mathfrak{U}\} . $$
$\widehat{A}$ için olan üç kural, $\mu_X(\mathfrak{U})$'nun $X$ üzerinde bir ultrafiltre olduğunu gösterir. Monad yasaları bu kümelerle yapılan hesaplardır.

1. $\mu_X(\eta_{\beta X}(\mathcal{U})) = \{A : \mathcal{U} \in \widehat{A}\} = \mathcal{U}$.
2. $\eta_X^{-1}(\widehat{A}) = A$, dolayısıyla $\mu_X(\beta \eta_X(\mathcal{U})) = \{A : \eta_X^{-1}(\widehat{A}) \in \mathcal{U}\} = \mathcal{U}$.
3. $\mu_X^{-1}(\widehat{A})$, $\widehat{A} \in \mathfrak{U}$ olan $\mathfrak{U}$'ların kümesidir ve bu, $\beta \beta X$'in $\widehat{\widehat{A}}$ kümesidir. Demek ki hem $\mu_X(\beta \mu_X(\mathfrak{W}))$ hem $\mu_X(\mu_{\beta X}(\mathfrak{W}))$, $\{A : \widehat{\widehat{A}} \in \mathfrak{W}\}$'dir.

Doğallık, aynı biçimde $(\beta f)^{-1}(\widehat{B}) = \widehat{f^{-1}(B)}$ eşitliğinden çıkar. Bu, ultrafiltre monadıdır.

## Manes teoremi

Bir $X$ [[top-compact-space|kompakt]] [[hausdorff-space|Hausdorff uzayında]] her $\mathcal{U}$ ultrafiltresi yakınsar (@thm:fil-compact-ultrafilters) ve en çok bir limiti vardır (@thm:fil-closure-filters). Bu limiti $\lim \mathcal{U}$ ile yazalım.

::: theorem thm:mnd-manes (Manes)
$X$ bir kompakt Hausdorff uzayı olsun. O zaman $(X, \lim)$, ultrafiltre monadının bir cebiridir ve kompakt Hausdorff uzayları arasındaki her sürekli dönüşüm bir cebir morfizmasıdır. Tersine, her $(X, a)$ cebiri bu yolla $X$ üzerindeki tek bir kompakt Hausdorff topolojisinden gelir ve her cebir morfizması süreklidir. Demek ki ultrafiltre monadının Eilenberg-Moore kategorisi $\mathsf{CHaus}$'a izomorftur.
:::

::: proof
İlk iki ifadeyi ispatlarız, karşıtını ise @exr:mnd-manes ispatlar. $a = \lim$ olsun. $x$ noktasındaki esas ultrafiltre $x$'in her komşuluğunu içerir, dolayısıyla $x$'e yakınsar ve $a \circ \eta_X = 1$ olur.

$\mathfrak{U}$, $\beta X$ üzerinde bir ultrafiltre olsun ve $y = a(\beta a(\mathfrak{U}))$ olsun. $V$, $y \in V$ olan bir açık küme olsun. $\beta a(\mathfrak{U})$, $y$'ye yakınsadığından $a^{-1}(V) = \{\mathcal{F} : \lim \mathcal{F} \in V\}$ kümesi $\mathfrak{U}$'nun içindedir. $\lim \mathcal{F} \in V$ ise $V$ açık olduğundan $V \in \mathcal{F}$ olur. Demek ki $a^{-1}(V) \subseteq \widehat{V}$ ve $\widehat{V} \in \mathfrak{U}$ olur. Bu, $V \in \mu_X(\mathfrak{U})$ demektir. Demek ki $\mu_X(\mathfrak{U})$, $y$'ye yakınsar ve limitlerin tekliği gereğince $a(\mu_X(\mathfrak{U})) = y$ olur. Bu, birleşme yasasıdır.

$f \colon X \to Y$ sürekli olsun. $\mathcal{U}$, $x$'e yakınsıyorsa $f(\mathcal{U})$, $f(x)$'e yakınsar (@thm:fil-closure-filters). Demek ki $f(\lim \mathcal{U}) = \lim \beta f(\mathcal{U})$ olur ve bu, $f$'nin bir cebir morfizması olduğunu söyler.
:::

::: lean thm:mnd-manes
:::

Üç örnek verelim.

1. Sonlu bir ayrık uzay kompakt Hausdorff'tur. Burada $\beta X = X$'tir ve yapı dönüşümü $\eta_X$'in tersidir.
2. $[0, 1]$'de, her $n$ için $[0, 1/n)$ kümesini içeren bir ultrafiltre $0$'a gider. Bir dizi nasıl kendi limitini seçiyorsa yapı dönüşümü de limiti öyle seçer.
3. $(\beta X, \mu_X)$ serbest cebiri, açık kümelerin bir tabanı $\widehat{A}$ kümeleri olmak üzere, ayrık $X$ uzayının Stone-Čech kompaktlaştırmasıdır. Sonlu $X$ için bu $X$'tir.

$\mathsf{CHaus} \to \mathsf{Set}$ unutkan funktörü, $\mathsf{Top}$ içine içermenin ardından $U$'dur. İkisinin de sol eşleniği vardır (@prop:aft-stone-cech, @prop:adj-discrete-indiscrete), bu yüzden onun da bir sol eşleniği vardır (@prop:adj-compose). Monadı ultrafiltre monadıdır (@exr:mnd-chaus), dolayısıyla Manes teoremi gereğince bu funktör monadiktir. Demek ki bir kompakt Hausdorff uzayı, iki yasaya uyan, sonsuz sayıda argüman alan tek bir işlemi, yani bir ultrafiltrenin limiti işlemi olan bir kümedir.

::: check chk:mnd-ultrafilter
1. $X = \{a, b\}$ ve $A = \{a\}$ için $\widehat{A} \subseteq \beta X$ nedir?
2. $\mathbb{N}$ üzerinde, tümleyeni sonlu olan bütün kümeleri içeren hiçbir ultrafiltre neden $\eta_{\mathbb{N}}$'nin görüntüsünde değildir?
3. $(0, 1]$ uzayı Hausdorff'tur. Bu uzayda limiti olmayan bir ultrafiltre bulun.
:::

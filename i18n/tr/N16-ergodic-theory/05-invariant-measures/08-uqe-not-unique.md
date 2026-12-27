---
title: "Minimal ama tek türlü ergodik değil"
source: content/N16-ergodic-theory/05-invariant-measures/08-uqe-not-unique.md
source_hash: "9fb2ce44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek türlü ergodik bir dönüşümün, boş olmayan her açık kümede pozitif olan bir değişmez ölçüsü varsa dönüşüm minimaldir. Çünkü o zaman $f \ne 0$ olan sürekli bir $f \ge 0$ fonksiyonunun ortalamaları her noktada $\int f \, d\mu > 0$ değerine yakınsar, dolayısıyla her yörünge boş olmayan her açık kümeye uğrar. Tersine, minimal bir dönüşümün yalnız bir değişmez ölçüsü mü vardır? Kompakt grupların dönmeleri ve ilkel yerine koymalar için öyledir, ama genel olarak değil.

| | tek türlü ergodik | tek türlü ergodik değil |
| --- | --- | --- |
| minimal | irrasyonel dönmeler, ilkel yerine koymalar | @thm:uqe-minimal-torus, @thm:uqe-minimal-subshift |
| minimal değil | $[0, 1]$ üzerinde $x \mapsto \frac x2$ | $[0, 1]$ üzerinde $x \mapsto x^2$, ikiye katlama dönüşümü |

Tablodaki iki teorem metinde ispatlanmaz. Bunları @exr:uqe-minimal-torus ve @exr:uqe-minimal-subshift çözümleri ispatlar.

::: theorem thm:uqe-minimal-torus (Minimal bir çarpık çarpım, ispatsız)
Öyle bir irrasyonel $\alpha$ ve öyle bir sürekli $c : \mathbb{T} \to \mathbb{T}$ vardır ki $\mathbb{T}^2$'nin $F(x, y) = (x + \alpha, y + c(x))$ homeomorfizması minimaldir ve tek türlü ergodik değildir.
:::

Kaynak [@furstenberg1961]'dir. Nedeni, hemen hemen her $x$ için $g(x + \alpha) - g(x) = c(x)$ olan ölçülebilir bir $g : \mathbb{T} \to \mathbb{T}$ fonksiyonudur. $l \ne 0$ olan hiçbir $l g$ katı, sürekli bir fonksiyona hemen her yerde eşit değildir. O zaman $y - g(x)$, $F$ altında değişmezdir ve $g$'nin bir sabit kadar yukarı kaydırılmış grafiği bir ergodik ölçü taşır. Her sabit için bu başka bir ölçüdür. Ama grafik öyle düzensizdir ki simidin her noktasına yaklaşır.

::: theorem thm:uqe-minimal-subshift (Minimal bir alt kaydırma, ispatsız)
$\sigma(X) = X$ olan öyle bir kapalı $X \subseteq \Sigma_2^{\pm}$ kümesi vardır ki $\sigma$, $X$ üzerinde minimaldir ve en az iki ergodik ölçüsü vardır.
:::

Oxtoby böyle bir alt kaydırma kurdu [@oxtoby1952]. @exr:uqe-minimal-subshift içindeki kuruluş farklıdır. $A_0 = 0$ ve $B_0 = 1$ kelimeleriyle başlar ve şunu tekrarlar:
$$ A_{i+1} = A_i A_i \dots A_i B_i , \qquad B_{i+1} = A_i B_i \dots B_i B_i $$ {#eq:uqe-oxtoby}
Her sırada $n_i$ eşit kelime ve bir başka kelime vardır. Her iki kelime de her iki sırada bulunur, dolayısıyla sistem minimaldir. Ama $n_i$ hızlı büyürse $A_i$'lerdeki $1$'lerin oranı küçük, $B_i$'lerdeki $1$'lerin oranı büyük kalır.

::: pitfall pit:uqe-dense-orbits (Yoğun, eşit dağılımlı demek değildir)
@thm:uqe-minimal-torus içindeki dönüşümün bütün yörüngeleri yoğundur, ama öyle iki yörünge ve öyle bir sürekli fonksiyon vardır ki fonksiyonun bunlar üzerindeki ortalamalarının limitleri farklıdır.
:::

::: check chk:uqe-not-unique
1. $T$, $\mu$ ölçüsüyle tek türlü ergodik olsun ve $K$, $\mu(K) = 1$ olan en küçük kapalı küme olsun. $T$'nin her minimal kümesinin $K$'ye eşit olduğunu gösterin.
2. @eq:uqe-oxtoby içinde $n_i = 3$ olsun. $A_1$, $B_1$, $A_2$ ve $B_2$'deki $1$'lerin oranını bulun.
3. $g$ sürekli olmak üzere $c(x) = g(x + \alpha) - g(x)$ olsun. $F$ neden minimal değildir?
:::

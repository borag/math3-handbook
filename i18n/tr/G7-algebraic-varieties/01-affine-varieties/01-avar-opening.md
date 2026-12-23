---
title: "Bir eğri ve fonksiyonları"
source: content/G7-algebraic-varieties/01-affine-varieties/01-avar-opening.md
source_hash: "f7f8ec59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta $k$, metin aksini söylemedikçe, karakteristiği ne olursa olsun, cebirsel kapalı bir cisimdir. Bu kısımda
$$ C = V(y^2 - x^3 - x^2) \subseteq k^2 $$
@fig:avar-opening içindeki eğridir. Ona düğümlü kübik denir ve çoğu bölümde geri gelir.

## Eğrinin noktaları

Orijinden geçen bir $y = tx$ doğrusu $C$'yi $t^2x^2 = x^3 + x^2$ olan yerde, yani $x = 0$ ya da $x = t^2 - 1$ olan yerde keser. Demek ki her $t$ eğimi tek bir nokta verir:
$$ \varphi(t) = (t^2 - 1, \; t(t^2 - 1)) = (t^2 - 1, \; t^3 - t) . $$ {#eq:avar-node-map}
$t = 2$ için bu $(3, 6)$'dır ve $36 = 27 + 9$'dur.

::: proposition prop:avar-node-points (Düğümlü kübiğin noktaları)
$\varphi$ dönüşümü $k$'yi $C$ üzerine gönderir. $a \neq 0$ olan bir $(a, b) \in C$ noktası yalnız bir $t$ değerinden, $t = b/a$ değerinden gelir. $a = 0$ olan tek nokta orijindir ve o, $t = 1$ ve $t = -1$ değerlerinden gelir.
:::

::: proof
$\varphi(t)$ noktası $C$ üzerindedir, çünkü $(t^3 - t)^2 = t^2(t^2 - 1)^2$'dir ve $x = t^2 - 1$'de $x^3 + x^2 = x^2(x + 1) = (t^2 - 1)^2t^2$'dir. $a \neq 0$ olmak üzere $(a, b) \in C$ olsun ve $t = b/a$ koyun. $b^2 = a^3 + a^2$ eşitliğini $a^2$'ye bölmek $t^2 = a + 1$ verir. Demek ki $a = t^2 - 1$ ve $b = ta = t^3 - t$'dir; bu, $\varphi(t) = (a, b)$ demektir. Tersine, $a \neq 0$ olmak üzere $\varphi(s) = (a, b)$ olması $s = b/a$ verir. $a = 0$ ise $b^2 = 0$, dolayısıyla $b = 0$'dır ve ancak ve ancak $t^2 = 1$ ise $\varphi(t) = (0, 0)$ olur.
:::

::: lean prop:avar-node-points
:::

$k$'nin karakteristiği $2$ değilse $1 \neq -1$'dir ve eğri orijinden iki kez geçer. Karakteristik $2$'de $1 = -1$'dir ve $\varphi$ bir birebir eşlemedir. O zaman denklem $(y + x)^2 = x^3$ olarak okunur, dolayısıyla $x$ ve $y + x$ koordinatları $C$'yi @sec:avar-maps kısmındaki sivri noktalı kübiğe dönüştürür. “Düğüm” hakkındaki bir önerme, karakteristiğin $2$'den farklı olmasını gerektirir.

$\mathbb{C}$ üzerinde $t = i$ değeri, gerçek resmin göstermediği $(-2, -2i)$ noktasını verir.

## Eğri üzerindeki fonksiyonlar

Bir $f \in k[x, y]$ polinomu bir $C \to k$ fonksiyonu verir. Hangi polinomlar $0$ fonksiyonunu verir? $F = y^2 - x^3 - x^2$'nin katları verir. Başkasının olmadığını gösterir ve bütün bu fonksiyonların halkasını buluruz.

::: proposition prop:avar-node-ring (Düğümlü kübik üzerindeki fonksiyonlar) {lean="none: the ideal of the nodal cubic and the image ring k[t^2 - 1, t^3 - t] need a computation with polynomial ideals and subrings that Mathlib does not give as a short proof"}
1. $C$ üzerinde sıfır olan bütün polinomların ideali $(F)$'dir.
2. $f \mapsto f(t^2 - 1, t^3 - t)$ dönüşümü, $k[x, y]/(F)$'den $k[t]$'nin $R = k[t^2 - 1, \, t^3 - t]$ alt halkasına bir izomorfizma indükler.
3. $R$, $u, w \in k[z]$ ve $w(1) = 0$ olmak üzere $u(t^2) + t\,w(t^2)$ polinomlarından oluşur.
:::

::: proof
$\alpha : k[x, y] \to k[t]$, $f \mapsto f(t^2 - 1, t^3 - t)$ yerine koyması olsun. $y$'nin bir polinomu olarak $F$ moniktir ve derecesi $2$'dir. Kalanlı bölme $f = qF + r_0(x) + r_1(x)y$ verir, dolayısıyla
$$ \alpha(f) = r_0(t^2 - 1) + t\,(t^2 - 1)\,r_1(t^2 - 1) . $$ {#eq:avar-node-image}
Birinci terimde $t$'nin yalnızca üssü çift sayı olan kuvvetleri, ikincisinde yalnızca üssü tek sayı olan kuvvetleri vardır. Demek ki $\alpha(f) = 0$ yalnızca $r_0 = r_1 = 0$ için, yani $f \in (F)$ için geçerlidir. O hâlde $\alpha$'nın çekirdeği $(F)$'dir; bu, 2. maddeyi ispatlar. @eq:avar-node-image eşitliğinde $r_0(z - 1)$ herhangi bir $u(z)$ polinomu, $(z - 1)r_1(z - 1)$ ise $w(1) = 0$ olan herhangi bir $w(z)$ polinomudur. Bu, 3. maddedir.

@prop:avar-node-points gereğince $f$, ancak ve ancak $t$'nin $\alpha(f)$ polinomunun $k$'nin her elemanındaki değeri $0$ ise $C$ üzerinde sıfır olur. Cebirsel kapalı bir cisim sonsuzdur, dolayısıyla bu $\alpha(f) = 0$ demektir (A4, @thm:pring-roots). Bu, 1. maddeyi ispatlar.
:::

$t$ fonksiyonu $R$'de yoktur, çünkü burada $w = 1$ ve $w(1) \neq 0$'dır.

$R$ kesişme hakkında ne bilir? $g = u(t^2) + t\,w(t^2)$ için $g(1) - g(-1) = 2w(1)$'dir. Demek ki $2$'den farklı karakteristikte
$$ R = \{ g \in k[t] : g(1) = g(-1) \} . $$ {#eq:avar-node-condition}
$t$'nin bir polinomu, ancak ve ancak düğümdeki iki $t$ değerini birbirinden ayırt edemiyorsa eğri üzerinde bir fonksiyondur. Karakteristik $2$'de bu koşul boştur.

::: example ex:avar-node-maximal (Maksimal idealler olarak noktalar)
$p = (a, b)$, $C$'nin bir noktası olsun. $p$'deki değeri $0$ olan $g \in R$ fonksiyonları bir $\mathfrak{m}_p$ ideali oluşturur; bu, örten bir $R \to k$ homomorfizmasının çekirdeğidir. Demek ki $\mathfrak{m}_p$ bir maksimal idealdir. Daha büyük olan $k[t]$ halkasında, karakteristik $2$ olmadığında $(t - 1)$ ve $(t + 1)$ maksimal idealleri farklıdır. Ama @eq:avar-node-condition gereğince $(t - 1) \cap R = (t + 1) \cap R = \mathfrak{m}_{(0, 0)}$'dır. Demek ki $k[t]$'nin iki maksimal ideali $R$'nin aynı maksimal idealinin üstündedir ve bu, doğrunun iki noktasının birbirine yapıştırıldığını kaydeder. $k[t]$ halkası $R$ üzerinde tamdır, çünkü $t$, $t^2 \in R$ olmak üzere $z^2 - t^2$'nin bir köküdür; dolayısıyla bu, üstte bulunmanın bir durumudur (A7, @thm:intx-lying-over).
:::

@sec:avar-dictionary, böyle bir halkanın her maksimal idealinin yalnız bir $p$ noktası için $\mathfrak{m}_p$ olduğunu ispatlar.

::: check chk:avar-opening
1. $k = \mathbb{C}$ olsun. $C$'nin $(8, -24)$ ve $(-1, 0)$ noktaları için $t$ değerlerini bulun.
2. $t^3$, $t^3 - t$, $t^4 + 5$ ve $t^5 - t^3$'ten hangileri $R$'dedir?
3. Orijinden geçen hangi doğrular $C$'yi yalnızca orijinde keser?
:::

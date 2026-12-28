---
title: "Homotopi değişmezliği"
source: content/G5-algebraic-topology/06-singular-homology/05-shom-invariance.md
source_hash: "87a0e499"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Temel grup homotopi altında değişmez (@thm:fgrp-homotopy-invariance). Homoloji aynı özelliğe sahiptir ve bu, tekil simpleksleri listelemeden tekil homolojiyi hesaplamanın başlıca aracıdır. İspat bir prizmayı simplekslere böler ve bir homotopiyi bir zincir homotopisine dönüştürür.

## Prizma

$F \colon X \times I \to Y$, $f$'den $g$'ye bir homotopi olsun; yani $F(x, 0) = f(x)$ ve $F(x, 1) = g(x)$'tir. Bir $\sigma \colon \Delta^n \to X$ tekil simpleksi $F \circ (\sigma \times \mathrm{id}) \colon \Delta^n \times I \to Y$ dönüşümünü verir. Tabanı $f \circ \sigma$, tavanı $g \circ \sigma$'dır. $\Delta^n \times I$ prizması bir simpleks değildir, ama $n + 1$ boyutlu $n + 1$ tane simpleksin birleşimidir (@fig:shom-prism).

$\mathbb{R}^{n+1} \times \mathbb{R}$'de $v_i = (e_i, 0)$ ve $w_i = (e_i, 1)$ alın; bunlar tabanın ve tavanın köşeleridir. $0 \le i \le n$ için $[v_0, \ldots, v_i, w_i, \ldots, w_n] \colon \Delta^{n+1} \to \Delta^n \times I$ afin dönüşümü, $e_i$'nin üzerindeki düşey ayrıt boyunca tabandan tavana çıkar. Prizma dışbükey olduğundan görüntüsü prizmanın içindedir.

::: figure fig:shom-prism {fig=g5-shom-prism width=0.9}
Simplekslere bölünmüş $\Delta^1 \times I$ ve $\Delta^2 \times I$ prizmaları. Solda iki üçgen, $[v_0, w_0, w_1]$ ve $[v_0, v_1, w_1]$. Sağda üç dörtyüzlü, $[v_0, w_0, w_1, w_2]$, $[v_0, v_1, w_1, w_2]$ ve $[v_0, v_1, v_2, w_2]$; her biri prizmanın kendi kopyasında boyalıdır.
:::

::: proposition prop:shom-prism (Prizma operatörü) {lean="none: Mathlib has the chain homotopy of a homotopy, but not its formula by the prism operator"}
$F \colon X \times I \to Y$, $f$'den $g$'ye bir homotopi olsun. Bir $\sigma \colon \Delta^n \to X$ tekil simpleksi için
$$ P \sigma = \sum_{i=0}^{n} (-1)^i \, F \circ (\sigma \times \mathrm{id}) \circ [v_0, \ldots, v_i, w_i, \ldots, w_n] , $$ {#eq:shom-prism}
alın ve $P$'yi zincirlere doğrusal olarak genişletin. O zaman $P \colon C_n(X) \to C_{n+1}(Y)$ şu eşitliği sağlar:
$$ \partial P + P \partial = g_\sharp - f_\sharp . $$
Demek ki $P$, $f_\sharp$'dan $g_\sharp$'ya bir zincir homotopisidir.
:::

::: proof
$\sigma$'yı sabitleyin ve $F \circ (\sigma \times \mathrm{id}) \circ [u_0, \ldots, u_k]$ tekil simpleksi için $[u_0, \ldots, u_k]$ yazın. $[v_0, \ldots, v_i, w_i, \ldots, w_n]$ simpleksinin $n + 2$ köşesi vardır. $j \le i$ olan $v_j$'yi atlamak $j$ numaralı yüzü, $j \ge i$ olan $w_j$'yi atlamak $j + 1$ numaralı yüzü verir. Demek ki
$$ \partial P \sigma = \sum_{j \le i} (-1)^{i+j} [v_0, \ldots, \hat{v}_j, \ldots, v_i, w_i, \ldots, w_n] + \sum_{j \ge i} (-1)^{i+j+1} [v_0, \ldots, v_i, w_i, \ldots, \hat{w}_j, \ldots, w_n] . $$
Önce $j = i$ olan terimleri alın. Birinci toplam $+1$ işaretiyle $[v_0, \ldots, v_{i-1}, w_i, \ldots, w_n]$, ikinci toplam $-1$ işaretiyle $[v_0, \ldots, v_i, w_{i+1}, \ldots, w_n]$ verir. Birinci toplamın indisi $i \ge 1$ olan terimi, ikinci toplamın indisi $i - 1$ olan terimini götürür. İki terim kalır: $i = 0$ için $[w_0, \ldots, w_n] = g \circ \sigma$ ve $i = n$ için $-[v_0, \ldots, v_n] = -f \circ \sigma$.

Şimdi $P \partial \sigma = \sum_j (-1)^j P(\sigma \circ \delta_j)$'yi hesaplayın. $\delta_j \times \mathrm{id}$ dönüşümü $\Delta^{n-1} \times I$'nın köşelerini $\Delta^n \times I$'nın $v_j$ ve $w_j$ dışındaki köşelerine gönderir. Demek ki $P(\sigma \circ \delta_j)$, $k$ üzerinden, $(-1)^k$ ile çarpılmış şu simplekslerin toplamıdır: $k < j$ için $[v_0, \ldots, v_k, w_k, \ldots, \hat{w}_j, \ldots, w_n]$ ve $k \ge j$ için $[v_0, \ldots, \hat{v}_j, \ldots, v_{k+1}, w_{k+1}, \ldots, w_n]$. Birinci durumda $i = k$ ve ikincide $i = k + 1$ ile
$$ P \partial \sigma = \sum_{i < j} (-1)^{i+j} [v_0, \ldots, v_i, w_i, \ldots, \hat{w}_j, \ldots, w_n] + \sum_{j < i} (-1)^{i+j-1} [v_0, \ldots, \hat{v}_j, \ldots, v_i, w_i, \ldots, w_n] . $$
Bunlar $\partial P \sigma$'nın $j \ne i$ olan terimleridir ve her birinin işareti terstir. Demek ki $\partial P \sigma = g \circ \sigma - f \circ \sigma - P \partial \sigma$ olur.
:::

Düşük derecelerde formül gözle görülür. Bir $x$ noktası, yani bir tekil $0$-simpleks için $P x$, $f(x)$'ten $g(x)$'e giden $t \mapsto F(x, t)$ yoludur ve $\partial P x = g(x) - f(x)$'tir. Bir $\sigma$ yolu için $P \sigma$, işaretleri $+1$ ve $-1$ olan $[v_0, w_0, w_1]$ ve $[v_0, v_1, w_1]$ üçgenlerine bölünmüş $F \circ (\sigma \times \mathrm{id})$ karesidir. Sınırı, $g \circ \sigma$ tavanı, eksi $f \circ \sigma$ tabanı, artı $[v_0, w_0]$ sol kenarı, eksi $[v_1, w_1]$ sağ kenarıdır. Köşegenler birbirini götürür. İki düşey kenar $[v_0, w_0] - [v_1, w_1] = -P(\partial \sigma)$ verir.

## Homotop dönüşümler

::: theorem thm:shom-homotopy-invariance (Homotopi değişmezliği)
$f, g \colon X \to Y$ homotop ise her $n$ için $f_* = g_* \colon H_n(X) \to H_n(Y)$ olur ve aynısı indirgenmiş homoloji için de geçerlidir. $f \colon X \to Y$ bir homotopi denkliği ise her $n$ için $f_* \colon H_n(X) \to H_n(Y)$ bir izomorfizmadır, $f_* \colon \tilde{H}_n(X) \to \tilde{H}_n(Y)$ de öyledir.
:::

::: proof
@prop:shom-prism gereğince $f_\sharp$ ve $g_\sharp$ zincir dönüşümleri zincir homotoptur, dolayısıyla @prop:shom-chain-homotopy gereğince $f_* = g_*$ olur. İndirgenmiş homoloji için $n \ge 0$ derecelerinde $P$'yi, $-1$ derecesinde $\tilde{C}_{-1}(X) \to C_0(Y)$ sıfır dönüşümünü kullanın. $-1$ derecesinde $f_\sharp$ de $g_\sharp$ de $\mathbb{Z}$'nin birim dönüşümüdür ve özdeşliğin iki tarafı da $0$'dır. $0$ derecesinde özdeşlik $\partial P x = g(x) - f(x)$ biçimindedir ve bu geçerlidir.

$g \colon Y \to X$, $f$'nin bir homotopi tersi olsun (@def:htpy-equivalence). O zaman $g \circ f \simeq \mathrm{id}_X$ ve $f \circ g \simeq \mathrm{id}_Y$ olur. İlk kısım ve @lem:shom-functor gereğince $g_* f_* = (g \circ f)_* = \mathrm{id}$ ve $f_* g_* = \mathrm{id}$ olur. Demek ki $f_*$ bir izomorfizmadır ve tersi $g_*$'dır. Genişletilmiş kompleksler üzerinde $(g \circ f)_\sharp = g_\sharp f_\sharp$ olduğundan, indirgenmiş homolojideki dönüşümler de funktör kurallarını sağlar. Demek ki aynı argüman, indirgenmiş homoloji için olan ilk kısımla, $\tilde{H}_n$ üzerindeki izomorfizmayı verir.
:::

::: lean thm:shom-homotopy-invariance
:::

::: corollary cor:shom-contractible (Büzülebilir uzaylar)
$X$ büzülebilir ise bütün $n$ için $\tilde{H}_n(X) = 0$'dır. Demek ki $H_0(X) \cong \mathbb{Z}$ ve $n \ge 1$ için $H_n(X) = 0$'dır.
:::

::: proof
Büzülebilir bir uzay bir $P$ noktasına homotopi denktir (@def:htpy-contractible). @thm:shom-homotopy-invariance gereğince indirgenmiş homolojisi $P$'ninkidir ve bu, @thm:shom-point gereğince $0$'dır.
:::

::: lean cor:shom-contractible
:::

## Örnekler

$\mathbb{R}^n$'nin boş olmayan her dışbükey alt kümesi @prop:htpy-convex gereğince büzülebilirdir. Demek ki $\mathbb{R}^n$, $D^n$ diski ve $\Delta^n$ simpleksi bir noktanın homolojisine sahiptir. Her $C X$ konisi de öyledir (@prop:htpy-cone-contractible); bütün $S^n$ kürelerini içermesine rağmen $S^\infty$ sonsuz küresi de öyledir (@prop:cw-s-infinity).

Bir deformasyon retraksiyonu bir homotopi denkliğidir (@lem:htpy-deformation-equivalence). $\mathbb{R}^n \setminus \{ 0 \}$ delinmiş uzayının $S^{n-1}$ üzerine bir deformasyon retraksiyonu vardır (@prop:htpy-punctured-space), dolayısıyla her $k$ için $H_k(\mathbb{R}^n \setminus \{ 0 \}) \cong H_k(S^{n-1})$'dir. Möbius şeridinin orta çemberi üzerine bir deformasyon retraksiyonu vardır (@ex:htpy-mobius), dolayısıyla $S^1$'in homolojisine sahiptir. Teta çizgesi ile sekiz şekli aynı homotopi tipindedir (@prop:htpy-theta), dolayısıyla homolojileri aynıdır; @sec:shom-examples kısmı bunu teta çizgesi için bulmuştu. Bir $f \colon X \to Y$ dönüşümünün dönüşüm silindirinin $Y$ üzerine bir deformasyon retraksiyonu vardır (@thm:htpy-mapping-cylinder), dolayısıyla $Y$'nin homolojisine sahiptir.

Teorem, homotopi tipi için bir test verir. Homoloji grupları farklı olan iki uzayın homotopi tipleri farklıdır ve özellikle homeomorf değildirler. $S^1$'in ya da $S^2$'nin tekil homolojisini henüz bilmiyoruz. Kısım 6.6 $\pi_1$'den $H_1(S^1) \cong \mathbb{Z}$ verir. Bölüm 7, bütün $n$ ve $k$ için $H_n(S^k)$'yi eksizyonla hesaplar ve $\tilde{H}_n(S^k)$'nin $n = k$ için $\mathbb{Z}$, öteki durumlarda $0$ olduğunu bulur. O zaman hiçbir iki küre aynı homotopi tipinde değildir ve hiçbir küre büzülebilir değildir.

::: check chk:shom-invariance
1. Bir $x$ noktası ve bir $F$ homotopisi için $P x$ nedir ve $\partial P x$ nedir?
2. Bir $\sigma$ tekil $1$-simpleksi için $P \sigma$'yı, iki tekil $2$-simpleksin işaretli toplamı olarak yazın.
3. @cor:shom-contractible sonucunu kullanarak çember üzerindeki koninin homolojisini bulun.
:::

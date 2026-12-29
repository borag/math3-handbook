---
title: "Bol demetler"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/04-sfin-ample.md
source_hash: "537e0568"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir kuadrik üzerinde iki yön

Bir $k$ cismi üzerinde $Q = \mathbb{P}^1_k \times_k \mathbb{P}^1_k$ ve $\mathcal{F} = \mathcal{O}(0, -2)$ olsun. $\mathcal{F}$'yi $\mathcal{O}(1, 1)$'in kuvvetleriyle ve $\mathcal{O}(1, 0)$'ın kuvvetleriyle burgularız. @ex:cech-quadric gereğince $h^1$ sayıları şunlardır.

| $m$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| $h^1(\mathcal{O}(m, m - 2))$ | $1$ | $0$ | $0$ | $0$ | $0$ |
| $h^1(\mathcal{O}(m, -2))$ | $1$ | $2$ | $3$ | $4$ | $5$ |

$\mathcal{O}(1, 1)$ ile burgular $H^1$'i yok eder. $\mathcal{O}(1, 0)$ ile burgular onu büyütür. Birinci demet boldur, ikincisi değildir (@exr:lbd-ample-quadric). Ama $\mathcal{O}(1, 0)$ global kesitleriyle üretilir, dolayısıyla bu özellik sıfırlanma için fazla zayıftır.

## Ölçüt

Kısım 4.2, $\mathbb{P}^n_A$'ya bir gömme gerektirir. Sonraki teorem yalnızca $X$ ve $\mathcal{L}$'den söz eder. Bol sözcüğü @def:lbd-ample tanımındaki anlamdadır: her $\mathcal{F}$ koherent demeti için $\mathcal{F} \otimes \mathcal{L}^m$ demeti bütün büyük $m$'ler için global üreteçlidir.

::: theorem thm:sfin-ample (Bol demetler ve sıfırlanma) {lean="none: the statement uses ample sheaves, which Mathlib does not have"}
$A$ bir Noether halkası, $X$, $A$ üzerinde has bir şema ve $\mathcal{L}$, $X$ üzerinde bir tersinir demet olsun. Aşağıdakiler denktir.

1. $\mathcal{L}$ boldur.
2. $X$ üzerindeki her $\mathcal{F}$ koherent demeti için, bütün $i > 0$ ve bütün $m \geq m_0$ için $H^i(X, \mathcal{F} \otimes \mathcal{L}^m) = 0$ olan bir $m_0$ vardır.
3. Her $\mathcal{I} \subseteq \mathcal{O}_X$ koherent ideal demeti için, bütün $m \geq m_0$ için $H^1(X, \mathcal{I} \otimes \mathcal{L}^m) = 0$ olan bir $m_0$ vardır.
:::

::: proof
*1'den 2'ye.* $X$ şeması $A$ üzerinde sonlu tiplidir. @thm:lbd-ample gereğince bir $d \geq 1$ ve $A$ üzerinde, $\mathcal{L}^d \cong u^\ast\mathcal{O}(1)$ olan bir $u : X \to \mathbb{P}^N_A$ daldırması vardır. Tanım gereği $u$, bir $W$ açık alt şemasına bir kapalı daldırmadır. @prop:vlc-image gereğince görüntüsü $\mathbb{P}^N_A$'da kapalıdır. Demek ki $u$, kapalı bir küme üzerine bir homeomorfizmadır. $\mathcal{O} \to u_\ast\mathcal{O}_X$ dönüşümü, $W$'nun noktalarındaki saplarda örtendir. Öteki bütün noktalarda $u_\ast\mathcal{O}_X$'in sapı $0$'dır. Demek ki $u$ bir kapalı daldırmadır ve $X$, $\mathbb{P}^N_A$'nın, $\mathcal{O}_X(1) \cong \mathcal{L}^d$ olan bir kapalı alt şemasıdır.

$0 \leq r < d$ olsun. $\mathcal{F} \otimes \mathcal{L}^r$ koherent demeti için @thm:sfin-serre gereğince şu koşulu sağlayan bir $q_r$ vardır:
$$ H^i(X, \mathcal{F} \otimes \mathcal{L}^{r + dq}) = 0 \quad \text{bütün değerler için: } i > 0 \text{ ve } q \geq q_r . $$
Her $m \geq 0$, böyle bir $r$ için $r + dq$'dur. Demek ki $m_0 = d \cdot \max(q_0, \dots, q_{d-1}, 0)$ yeter.

*2'den 3'e.* Bu bir özel durumdur.

*3'ten 1'e.* $P$, $X$'in bir kapalı noktası olsun. $m \geq 1$ ve $\mathcal{L}^m$'nin, $X_s$ afin olacak ve $P$'yi içerecek biçimde bir $s$ kesitini arıyoruz. $U$, $P$'nin, üzerinde $\mathcal{L}$'nin serbest olduğu bir afin açık komşuluğu ve $Y = X \setminus U$ olsun. $\mathcal{I}_Y$ ve $\mathcal{I}_P$, indirgenmiş yapılarıyla $Y$ ve $P$'nin ideal demetleri ve $\mathcal{I}' = \mathcal{I}_Y \cap \mathcal{I}_P$ olsun. @eq:cech-point-sequence dizisindeki gibi, bir burgu şu tam diziyi verir:
$$ 0 \to \mathcal{I}' \otimes \mathcal{L}^m \to \mathcal{I}_Y \otimes \mathcal{L}^m \to \kappa(P) \otimes \mathcal{L}^m \to 0 . $$ {#eq:sfin-point-sequence}
Varsayım gereğince bir $m \geq 1$ için $H^1(X, \mathcal{I}' \otimes \mathcal{L}^m) = 0$'dır. Demek ki $\mathcal{I}_Y \otimes \mathcal{L}^m \subseteq \mathcal{L}^m$'nin $s(P) \neq 0$ olan bir $s$ kesiti vardır. $Y$'nin her noktasında sıfır olur, dolayısıyla $P \in X_s \subseteq U$'dur. $U$ üzerinde $s$ kesiti, bir $g$ fonksiyonu çarpı $\mathcal{L}^m$'nin bir üretecidir. Demek ki $X_s = D(g)$ afindir.

Bu $X_s$ kümelerinin birleşimi açıktır ve bütün kapalı noktaları içerir. $X$'in boş olmayan her kapalı alt kümesi, @exr:schm-no-closed-point gereğince bir kapalı nokta içerir. Demek ki $X_s$ kümeleri $X$'i örter ve bunların sonlu sayıda olanı yeter. Kesitlerin yerine kuvvetlerini koyarız. Bu, $X_s$ kümelerini değiştirmez ve o zaman bütün $s_1, \dots, s_r$ kesitleri, $d \geq 1$ ile, aynı $\mathcal{L}^d$ kuvvetine aittir.

$\mathcal{F}$ koherent olsun. $X_{s_i}$ afin kümesi üzerinde $\mathcal{F}$'yi sonlu sayıda $t_{ij}$ kesiti üretir. @lem:qcoh-extend gereğince, $t_{ij} \otimes s_i^n$'nin $\mathcal{F} \otimes \mathcal{L}^{dn}$'nin $X$ üzerindeki bir kesitine genişlediği bir $n$ vardır. $n$ yetiyorsa $n + 1$ de yeter. Demek ki tek bir $n_0$, bütün $i, j$'ler ve bütün $n \geq n_0$ için genişlemeler verir. $X_{s_i}$ üzerinde $s_i^n$ kesiti $\mathcal{L}^{dn}$'yi üretir. Demek ki bütün $n \geq n_0$ için $\mathcal{F} \otimes \mathcal{L}^{dn}$ global üreteçlidir. Bu yüzden $\mathcal{L}^d$ boldur ve @lem:lbd-ample-rules lemmasının 1. maddesi gereğince $\mathcal{L}$ boldur.
:::

Demek ki bir Noether halkası üzerinde has olan $X$ için “bol”, $H^1$ hakkında bir ifadedir. 1'den 2'ye adım, $X$'in has olmasını gerektirir: $\mathbb{A}^2_k$ afin şeması üzerinde $\mathcal{O}$ demeti boldur ve $U = \mathbb{A}^2_k \setminus \{0\}$ açık alt kümesi üzerinde de boldur. Ama $H^1(U, \mathcal{O}_U) \neq 0$'dır ve $\mathcal{O}_U$'nun bütün kuvvetleri $\mathcal{O}_U$'dur.

## Nilpotent fonksiyonlar ve bileşenler

Kohomoloji şemalar arasında iyi taşındığı için ölçüt de iyi taşınır. İlk kullanım şudur: bolluk için nilpotent fonksiyonları unutabilir ve her seferinde tek bir bileşene bakabiliriz.

::: corollary cor:sfin-ample-reduced (Bileşenler üzerinde bolluk) {lean="none: the statement uses ample sheaves, which Mathlib does not have"}
$A$ bir Noether halkası, $X$, $A$ üzerinde has bir şema ve $\mathcal{L}$, $X$ üzerinde bir tersinir demet olsun. $X_1, \dots, X_s$, indirgenmiş yapılarıyla $X$'in indirgenemez bileşenleri olsun. O zaman $\mathcal{L}$, ancak ve ancak her $j$ için $\mathcal{L}|_{X_j}$ bol ise boldur. Özel olarak $\mathcal{L}$, ancak ve ancak $\mathcal{L}|_{X_{\mathrm{red}}}$ bol ise boldur.
:::

::: proof
Bileşenler kapalı alt şemalardır, dolayısıyla bir yön @lem:lbd-ample-rules lemmasının 2. maddesidir. Bütün $\mathcal{L}|_{X_j}$'ler bol olsun. $\mathcal{I}_j$, $X_j$'nin ideal demeti ve $\mathcal{J} = \mathcal{I}_1\mathcal{I}_2 \cdots \mathcal{I}_s$ olsun. Her nokta bir $X_j$ üzerinde bulunduğundan, $\mathcal{J}$'nin bir yerel kesiti bütün asal ideallerdedir. Demek ki nilpotenttir. $X$ bir Noether şeması olduğundan bir $N$ için $\mathcal{J}^N = 0$'dır.

$\mathcal{F}$, $X$ üzerinde koherent olsun. $\mathcal{I}_1$ ile, sonra $\mathcal{I}_2$ ile çarpar, böyle sürdürür ve listenin üzerinden $N$ kez geçeriz:
$$ \mathcal{F} \supseteq \mathcal{I}_1\mathcal{F} \supseteq \mathcal{I}_1\mathcal{I}_2\mathcal{F} \supseteq \cdots \supseteq \mathcal{J}\mathcal{F} \supseteq \mathcal{I}_1\mathcal{J}\mathcal{F} \supseteq \cdots \supseteq \mathcal{J}^N\mathcal{F} = 0 . $$
İki komşunun her bölümünü bir $\mathcal{I}_j$ sıfırlar. Demek ki bu bölüm, $v : X_j \to X$ kapsaması ve $X_j$ üzerindeki bir $\mathcal{G}$ koherent demeti için $v_\ast\mathcal{G}$'dir. İzdüşüm formülü (@prop:cech-projection) ve @eq:shfc-closed şunu verir:
$$ H^i(X, v_\ast\mathcal{G} \otimes \mathcal{L}^m) \cong H^i(X_j, \mathcal{G} \otimes (\mathcal{L}|_{X_j})^m) . $$
$X_j$ şeması $A$ üzerinde hastır. @thm:sfin-ample gereğince bu grup bütün $i > 0$ ve bütün büyük $m$'ler için $0$'dır. Sonlu sayıda katman vardır, dolayısıyla $m$ için tek bir sınır hepsine yeter. @lem:shfc-filtration gereğince bütün $i > 0$ ve büyük $m$'ler için $H^i(X, \mathcal{F} \otimes \mathcal{L}^m) = 0$'dır. Demek ki @thm:sfin-ample gereğince $\mathcal{L}$ boldur.

$X_{\mathrm{red}}$ şemasının bileşenleri aynı $X_j$'lerdir. Demek ki son cümle, birinci önermenin $X$ için ve $X_{\mathrm{red}}$ için kullanılmasından çıkar.
:::

Örneğin $X \subset \mathbb{P}^2_k$, $x = 0$ ve $y = 0$ doğrularının birleşimi olsun. $X$ üzerindeki bir tersinir demetin doğruların birine kısıtlaması $\mathcal{O}(a)$, ötekine kısıtlaması $\mathcal{O}(b)$'dir. @ex:lbd-ample-pn gereğince, ancak ve ancak $a > 0$ ve $b > 0$ ise boldur. $x^2 = 0$ çift katlı doğrusu üzerinde $\mathcal{L}$ demeti, ancak ve ancak $x = 0$ doğrusuna $\mathcal{O}(a)$ kısıtlaması için $a > 0$ ise boldur.

## Sonlu morfizmalar

::: proposition prop:sfin-ample-finite (Bir sonlu morfizmayla geri çekme) {lean="none: the statement uses ample sheaves, which Mathlib does not have"}
$A$ bir Noether halkası, $X$, $A$ üzerinde has bir şema, $f : X' \to X$ bir sonlu morfizma ve $\mathcal{L}$, $X$ üzerinde bir bol tersinir demet olsun. O zaman $f^\ast\mathcal{L}$ boldur.
:::

::: proof
Bir sonlu morfizma hastır (@prop:vlc-finite-proper), dolayısıyla $X'$, $A$ üzerinde hastır. $\mathcal{F}$, $X'$ üzerinde koherent olsun. $f$ sonlu olduğundan $f_\ast\mathcal{F}$ koherenttir. @prop:cech-projection gereğince $f_\ast(\mathcal{F} \otimes f^\ast\mathcal{L}^m) \cong f_\ast\mathcal{F} \otimes \mathcal{L}^m$'dir. Demek ki @cor:cech-affine-morphism şunu verir:
$$ H^i(X', \mathcal{F} \otimes f^\ast\mathcal{L}^m) \cong H^i(X, f_\ast\mathcal{F} \otimes \mathcal{L}^m) . $$ {#eq:sfin-finite-pullback}
$i > 0$ ve büyük $m$'ler için sağ taraf @thm:sfin-ample gereğince $0$'dır. Demek ki sol taraf $0$'dır ve aynı teorem gereğince $f^\ast\mathcal{L}$ boldur.
:::

$X$, $k$ üzerinde has ve $f : X \to \mathbb{P}^n_k$ sonlu ise $f^\ast\mathcal{O}(1)$ boldur, dolayısıyla $X$ projektiftir. Sonlu olmayan bir morfizma için sonuç geçersiz olabilir. Birinci çarpana $Q \to \mathbb{P}^1_k$ izdüşümü altında $\mathcal{O}(1)$'in geri çekmesi, bol olmayan $\mathcal{O}(1, 0)$'dır. $f$ sonlu ve örten ise bir karşıt sonuç vardır: @exr:sfin-ample-descends.

::: check chk:sfin-ample

1. 3'ten 1'e olan ispatta varsayım hangi ideal demeti için ve kaç $m$ üssü için kullanılır?
2. $k$ bir cisim ve $X$, $k$ üzerinde sonlu sayıda noktası olan has bir şema olsun. $X$ üzerindeki hangi tersinir demetler boldur?
3. $Q$ üzerinde $\mathcal{L} = \mathcal{O}(a, b)$ olsun. Bütün büyük $m$'ler için $\mathcal{O}(0, -2) \otimes \mathcal{L}^m$ ve $\mathcal{O}(-2, 0) \otimes \mathcal{L}^m$'nin $h^1$ ve $h^2$'sinin $0$ olduğunu varsayın. @ex:cech-quadric ile $a > 0$ ve $b > 0$ olduğunu gösterin.
:::

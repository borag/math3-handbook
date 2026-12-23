---
title: "Her halka için tek bir çember"
source: content/G13-schemes/12-functor-of-points/01-fop-opening.md
source_hash: "a94440d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir halkadaki çözümler

Bir $A$ halkası için şu küme verilsin:
$$ C(A) = \{ (x, y) \in A^2 : x^2 + y^2 = 1 \} . $$ {#eq:fop-circle}
$C(\mathbb{R})$ kümesi birim çemberdir ve $C(\mathbb{Z})$'nin yalnızca dört elemanı vardır: $(\pm 1, 0)$ ve $(0, \pm 1)$. @fig:fop-opening içindeki $C(\mathbb{F}_{13})$ ve $C(\mathbb{Z}/8)$ kümeleri sonludur. Bir $\varphi : A \to B$ homomorfizması bir $C(A) \to C(B)$, $(x, y) \mapsto (\varphi(x), \varphi(y))$ dönüşümü verir, çünkü $\varphi$ toplamlara ve çarpımlara uyar. Demek ki $C(A)$ kümeleri birbirinden kopuk değildir. Örneğin $\mathbb{Z} \to \mathbb{F}_{13}$ indirgemesi dört tam sayı noktasını on iki noktanın dördüne gönderir.

Gerçek çember üzerinde açıları toplayabiliriz. Kosinüs ve sinüs için toplama formülleri, açısı $s$ olan $(x, y)$ noktası ile açısı $t$ olan $(u, v)$ noktasının toplamının şu olduğunu söyler:
$$ (x, y) \cdot (u, v) = (xu - yv,\ xv + yu) . $$ {#eq:fop-circle-law}
Bu formülün açılara ihtiyacı yoktur. Her halkada şu özdeşlik vardır:
$$ (xu - yv)^2 + (xv + yu)^2 = (x^2 + y^2)(u^2 + v^2) , $$ {#eq:fop-two-squares}
bunu çarpımları açarak görürsünüz. Demek ki @eq:fop-circle-law, her $A$ için $C(A)$ üzerinde bir işlemdir. Bu işlem, $A[t]/(t^2 + 1)$ halkasında $x + yt$ ve $u + vt$ elemanlarının çarpımıdır. Dolayısıyla birleşmeli ve değişmelidir. Etkisiz eleman $(1, 0)$'dır ve @eq:fop-circle-law gereğince
$$ (x, y) \cdot (x, -y) = (x^2 + y^2,\ 0) = (1, 0) . $$
Demek ki her $C(A)$ bir değişmeli gruptur ve her $C(A) \to C(B)$ dönüşümü bir grup homomorfizmasıdır.

::: example ex:fop-circle-13 (İki sonlu halka üzerinde çember)
1. $\mathbb{F}_{13}$'te $5^2 = -1$'dir. Demek ki $x^2 + y^2 = (x + 5y)(x - 5y)$'dir ve çemberin her noktası için $u = x + 5y$, tersi $x - 5y$ olan bir tersinir elemandır. $x = (u + u^{-1})/2$ ve $y = (u - u^{-1})/10$ ile $x$ ve $y$'yi geri buluruz. $(x, y) \mapsto x + 5y$ dönüşümü çarpımlara uyar, çünkü $5$, $t$'nin rolünü oynar. Demek ki
$$ C(\mathbb{F}_{13}) \to \mathbb{F}_{13}^\times , $$
bir grup izomorfizmasıdır ve $C(\mathbb{F}_{13})$, $12$ elemanlı devirli bir gruptur. $\mathbb{F}_{13}^\times$ grubunu $2$ sayısı üretir. Bu sayı $(11, 6)$ noktasına aittir ve bu noktanın kuvvetleri on iki noktanın hepsini dolaşır.
2. $\mathbb{Z}/8$'de kareler $0, 1, 4$'tür. İki karenin $1$'e eşit olan toplamları yalnızca $1 + 0$ ve $0 + 1$'dir. Tek sayıların karesi $1$, $0$ ve $4$'ün karesi ise $0$'dır. Demek ki $C(\mathbb{Z}/8)$, $4 \cdot 2 + 2 \cdot 4 = 16$ noktadan oluşur. $C(\mathbb{Z}/2) = \{ (1, 0), (0, 1) \}$'e indirgeme, bu iki noktanın her birine sekiz nokta gönderir.
:::

## Bütün ötekilerin geldiği çözüm

@ex:schm-solutions gereğince $C(A)$'nın noktaları, şu $B$ halkasıyla $X = \operatorname{Spec} B$ şemasının $A$ değerli noktalarıdır:
$$ B = \mathbb{Z}[x, y]/(x^2 + y^2 - 1) . $$
İki değişkenin $(x, y)$ ikilisinin kendisi de bir çözümdür: $C(B)$'nin bir elemanıdır. En genel çözüm odur. Her $A$ halkası ve her $(a, b) \in C(A)$ çözümü için, $(x, y)$'yi $(a, b)$'ye gönderen yalnız bir $B \to A$ homomorfizması vardır. F6'nın diliyle bu, $C$ funktörünün bir [[universal-element|evrensel elemanıdır]].

Bu, tek bir formülün neden bütün halkalarda işlediğini açıklar. @eq:fop-circle-law yasası, şu halkadaki $(x, y)$ ve $(u, v)$ evrensel çözümleri için bir kuraldır:
$$ B \otimes_{\mathbb{Z}} B = \mathbb{Z}[x, y, u, v]/(x^2 + y^2 - 1,\ u^2 + v^2 - 1) , $$
ve her halkadaki her çözüm ikilisi bu tek ikilinin bir görüntüsüdür. Polinomlar arasındaki bir özdeşliğin yalnızca bir kez, bu halkada kontrol edilmesi gerekir.

$X$ şeması, sonsuz sayıda noktası olan, her asal sayı üzerinde eğrileri ve kapalı noktaları bulunan bir uzaydır. $C$ funktörü ise halkalardan kümelere bir kuraldır. Bu bölümün ilk amacı, ikisinin aynı bilgiyi içerdiğini görmektir. İkinci amaç, bir kuraldan başlamaktır. Örneğin $P(A)$, $A^4$'ün uygun bir anlamda düzlem olan alt modüllerinin kümesi olsun. $A$ değerli noktaları $P(A)$ olan bir şema var mıdır? Hiçbir denklem verilmemiştir, dolayısıyla bir yönteme ihtiyacımız vardır.

::: check chk:fop-opening
1. $C(\mathbb{F}_3)$'ün elemanlarını listeleyin ve bunun devirli bir grup olduğunu gösterin. Onu hangi eleman üretir?
2. $C(\mathbb{F}_5)$'in kaç elemanı vardır?
3. $C(\mathbb{Z}/8)$'in hangi elemanları $C(\mathbb{Z}/4)$'te $(1, 0)$'a gider? Bunların bir alt grup oluşturduğunu kontrol edin.
4. $(x, y) \mapsto (x^2 - y^2, 2xy)$ formülü her $A$ halkası için bir $C(A) \to C(A)$ dönüşümüdür. Açılar üzerinde hangi dönüşümdür?
:::

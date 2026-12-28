---
title: Etkiler
source: content/A3-groups/04-group-actions/01-act-actions.md
source_hash: "401a2e31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küpün dönmeleri onun yüzlerini, köşelerini ve ayrıtlarını hareket ettirir. Bir karenin simetrileri onun köşelerini hareket ettirir. Tersinir bir matris $\mathbb{R}^n$ içindeki vektörleri hareket ettirir. Her durumda bir grubun elemanları bir kümenin noktalarını hareket ettirir ve art arda yapılan iki hareket, çarpımın hareketini verir. Buna etki denir.

## Bir kümeyi hareket ettiren gruplar

::: definition def:act-action (Etki)
$G$ bir grup, $X$ bir küme olsun. $(g, x) \mapsto g \cdot x$ biçiminde yazılan ve her $x \in X$ ile her $g, h \in G$ için aşağıdakileri sağlayan bir $G \times X \to X$ dönüşümüne $G$'nin $X$ üzerinde bir **etki**si (action) denir:

1. $e \cdot x = x$;
2. $g \cdot (h \cdot x) = (gh) \cdot x$.

Bu durumda $G$'nin $X$ üzerinde etki ettiğini söyleriz.
:::

::: lean def:act-action
:::

İkinci kural, önce $h$ ile sonra $g$ ile etki etmenin, $gh$ çarpımıyla etki etmeyle aynı olduğunu söyler. Çarpım, kitabın geri kalanındaki gibi sağdan sola okunur. Etki açık olduğunda $g \cdot x$ yerine $gx$ yazarız.

::: example ex:act-examples (Etkiler)
1. $S_n$, $\{1, 2, \dots, n\}$ kümesi üzerinde $\sigma \cdot i = \sigma(i)$ ile etki eder. Kurallar sağlanır, çünkü $\sigma(\tau(i)) = (\sigma\tau)(i)$. Aynı biçimde $S_X$ herhangi bir $X$ kümesi üzerinde etki eder.
2. $D_n$, düzgün bir $n$-genin $n$ köşesi üzerinde, ayrıca $n$ kenarı üzerinde ve düzlem üzerinde etki eder.
3. $\mathrm{GL}_n(\mathbb{R})$, $\mathbb{R}^n$ üzerinde $A \cdot \mathbf{v} = A\mathbf{v}$ ile etki eder. İkinci kural $A(B\mathbf{v}) = (AB)\mathbf{v}$ olur, bu da matris çarpımının birleşme özelliğidir.
4. Bir $G$ grubu kendi üzerinde soldan çarpmayla, $g \cdot x = gx$ ile etki eder. İkinci kural birleşme özelliğidir.
5. Bir $G$ grubu kendi üzerinde eşlemeyle, $g \cdot x = gxg^{-1}$ ile etki eder. Burada $e \cdot x = x$ ve $g \cdot (h \cdot x) = g(hxh^{-1})g^{-1} = (gh)x(gh)^{-1}$ olur.
6. $H$, $G$'nin bir alt grubu olsun. O zaman $G$, $H$'nin sol yan kümelerinin kümesi üzerinde $g \cdot aH = gaH$ ile etki eder. Kural iyi tanımlıdır: $aH = bH$ ise bir $h \in H$ için $b = ah$ olur, dolayısıyla $gbH = gahH = gaH$.
7. Bir küpün 24 dönmesi onun 6 yüzü, 8 köşesi, 12 ayrıtı ve 4 uzun köşegeni üzerinde etki eder. Uzun köşegenler, iki karşıt köşeden geçen doğrulardır.
8. Her grup her küme üzerinde $g \cdot x = x$ ile etki eder. Bu, aşikâr etkidir.
:::

::: pitfall pit:act-right-multiplication (Sağdan çarpma)
$g \cdot x = xg$ kuralı, $G$ değişmeli olmadıkça $G$'nin kendi üzerinde bir etkisi değildir. Bu kural $g \cdot (h \cdot x) = xhg$ verir, oysa $(gh) \cdot x = xgh$ olur. $g \cdot x = xg^{-1}$ kuralı ise bir etkidir, çünkü $xh^{-1}g^{-1} = x(gh)^{-1}$.
:::

## Bir etki bir homomorfizmadır

$g$'yi sabitleyin ve $X$ üzerindeki $x \mapsto g \cdot x$ dönüşümüne bakın. $g^{-1}$ ile etki etmek onu geri alır, çünkü $g^{-1} \cdot (g \cdot x) = e \cdot x = x$. Yani $G$'nin her elemanı $X$'in bir permütasyonunu, yani $S_X$ simetrik grubunun bir elemanını verir (@def:grp-symmetric-group).

::: proposition prop:act-action-hom (Etkiler ve homomorfizmalar)
$G$, $X$ üzerinde etki etsin. Her $g \in G$ için $\sigma_g : X \to X$, $\sigma_g(x) = g \cdot x$ dönüşümü olsun. O zaman:

1. her $\sigma_g$ birebir örtendir ve tersi $\sigma_{g^{-1}}$'dir;
2. $g \mapsto \sigma_g$ dönüşümü bir $G \to S_X$ homomorfizmasıdır.

Tersine, bir $\rho : G \to S_X$ homomorfizması, $g \cdot x = \rho(g)(x)$ ile bir etki verir.
:::

::: proof
1. $\sigma_{g^{-1}}(\sigma_g(x)) = g^{-1} \cdot (g \cdot x) = (g^{-1}g) \cdot x = x$ ve aynı biçimde $\sigma_g(\sigma_{g^{-1}}(x)) = x$.
2. $\sigma_{gh}(x) = (gh) \cdot x = g \cdot (h \cdot x) = \sigma_g(\sigma_h(x))$, dolayısıyla $\sigma_{gh} = \sigma_g \sigma_h$.

Karşıtı için, @prop:hom-basic gereğince $\rho(e)$, $S_X$'in birim elemanıdır ve $\rho(gh) = \rho(g)\rho(h)$ bir etkinin ikinci kuralıdır.
:::

::: lean prop:act-action-hom
:::

Yani, noktalar numaralandırıldığında, $G$'nin $n$ noktalı bir küme üzerindeki bir etkisi, bir $G \to S_n$ homomorfizmasıyla aynı şeydir. Bu homomorfizmanın çekirdeği, her noktayı sabit bırakan elemanların kümesidir.

::: definition def:act-faithful (Sadık etki)
$G$'nin $X$ üzerindeki bir etkisinin çekirdeği, her $x \in X$ için $g \cdot x = x$ olan $g \in G$ elemanlarının kümesidir. Çekirdek $\{e\}$ ise, yani $G$'nin farklı elemanları $X$'i farklı biçimlerde hareket ettiriyorsa, etkiye **sadık** (faithful) denir.
:::

::: lean def:act-faithful
:::

Çekirdek, $G \to S_X$ homomorfizmasının çekirdeğidir, dolayısıyla $G$'nin bir normal alt grubudur (@prop:hom-kernel-normal). Birinci izomorfizma teoremi (@thm:hom-first-isomorphism) gereğince, $G$'nin çekirdeğe bölümü $S_X$'in bir alt grubuna izomorftur. Sadık bir etki, $G$'nin kendisini $X$'in bir permütasyon grubuna izomorf yapar.

::: example ex:act-kernels (Etkilerin çekirdekleri)
1. $D_n$'nin $n$-genin köşeleri üzerindeki etkisi sadıktır: her köşeyi sabit bırakan bir simetri birim elemandır.
2. $\mathrm{GL}_n(\mathbb{R})$'nin $\mathbb{R}^n$ üzerindeki etkisi sadıktır: her $j$ için $A\mathbf{e}_j = \mathbf{e}_j$ olması $A = I$ demektir.
3. $G$'nin kendi üzerindeki eşleme etkisinin çekirdeği, her $x$ için $gxg^{-1} = x$ olan $g$ elemanlarının kümesidir, yani $Z(G)$ merkezidir. Etki ancak ve ancak $Z(G) = \{e\}$ ise sadıktır, $S_3$'te olduğu gibi.
4. $\mathrm{GL}_2(\mathbb{R})$ ayrıca $\mathbb{R}^2$'nin orijinden geçen doğrularının kümesi üzerinde de etki eder. Çekirdek, $c \neq 0$ olmak üzere $cI$ matrislerinin kümesidir, çünkü her doğruyu koruyan bir matrisin her sıfırdan farklı vektörü bir özvektördür.
:::

::: check chk:act-actions
1. $g \cdot x = g^{-1}x$ kuralı, $G$'nin kendi üzerinde bir etkisini tanımlar mı?
2. $\mathbb{Z}$ grubu $\mathbb{R}$ üzerinde $k \cdot x = x + k$ ile etki ediyor. İki kuralı kontrol edin ve çekirdeği bulun.
3. Bir karenin köşeleri üzerindeki etkinin $D_4 \to S_4$ homomorfizmasını $r$ ve $s$ elemanları için yazın.
4. $D_4$'ün karenin iki köşegeni üzerindeki etkisinin çekirdeğini bulun.
:::

---
title: "Dört örnek"
source: content/F6-category-theory/08-monads/01-mnd-examples.md
source_hash: "0d6117f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım dört $T \colon \mathsf{Set} \to \mathsf{Set}$ funktörünü betimler. Her biri, her $X$ kümesi için bir $\eta_X \colon X \to T(X)$ fonksiyonu ve bir $\mu_X \colon T(T(X)) \to T(X)$ fonksiyonuyla birlikte gelir. Her biri için üç eşitliği iki elemanlı bir küme üzerinde kontrol ederiz. @sec:mnd-definition kısmı bu eşitlikleri bir tanıma çevirir.

## Listeler

Bir $X$ kümesi için $X^\ast$, $X$'in elemanlarından oluşan sonlu $[x_1, \dots, x_n]$ listelerinin kümesi olsun; $n = 0$ için boş liste $[\,]$ elde edilir. Bir $f \colon X \to Y$ fonksiyonu, $f$'yi her elemana uygulayan $f^\ast \colon X^\ast \to Y^\ast$ fonksiyonunu verir. Bu bir funktördür: liste funktörü $T(X) = X^\ast$. $\eta_X$ fonksiyonu $x$'i, uzunluğu bir olan $[x]$ listesine gönderir. $\mu_X \colon (X^\ast)^\ast \to X^\ast$ fonksiyonu bir liste listesini düzleştirir: birinci listenin elemanlarını, sonra ikincisininkileri yazar ve böyle devam eder. Bölümün açılışındaki @fig:mnd-list, $\mu_X$'i bir liste listesi üzerinde gösterir.

$X = \{a, b\}$ ve $w = [a, b]$ olsun. Üç eşitlik geçerlidir.

1. $\mu_X(\eta_{X^\ast}(w)) = \mu_X([[a, b]]) = [a, b]$. Bütün listeyi sarmak ve sonra düzleştirmek hiçbir şeyi değiştirmez.
2. $\mu_X(\eta_X^\ast(w)) = \mu_X([[a], [b]]) = [a, b]$. Her elemanı sarmak ve sonra düzleştirmek hiçbir şeyi değiştirmez.
3. Liste listelerinden oluşan bir listede önce iç düzeyi mi yoksa önce dış düzeyi mi düzleştirdiğimiz önemli değildir. $[[[a], [b]], [[a, b]]]$ için birinci yol $[[a, b], [a, b]]$, ikinci yol $[[a], [b], [a, b]]$ verir. İkisi de $[a, b, a, b]$ listesine düzleşir.

$\eta$ ve $\mu$ doğaldır. Elemanları $f$ ile yeniden adlandırıp sonra sarmak, sarıp sonra yeniden adlandırmakla aynıdır. Aynısı düzleştirme için de geçerlidir.

## Eksik olabilen değerler

Bir $X$ kümesi için $X + 1 = X \sqcup \{\ast\}$, yani yeni bir noktayla birlikte $X$ kümesi olsun. Bir $f \colon X \to Y$ fonksiyonu, $X$ üzerinde $f$ ile uyuşan ve $\ast$'ı $\ast$'a gönderen $f + 1$ fonksiyonunu verir. $T(X) = X + 1$ funktörüne belki funktörü deriz, çünkü $T(X)$'in bir elemanı ya $X$'in bir elemanıdır ya da hiçbir şeydir. $\eta_X \colon X \to X + 1$ fonksiyonu içerme fonksiyonudur. $T(T(X)) = X \sqcup \{\ast\} \sqcup \{\ast'\}$ kümesinin iki yeni noktası vardır: içteki $\ast$ ve dıştaki $\ast'$. $\mu_X$ fonksiyonu $X$'in noktalarını yerinde bırakır ve hem $\ast$'ı hem $\ast'$'ı $\ast$'a gönderir.

$X = \{a, b\}$ için $T(X) = \{a, b, \ast\}$ kümesinin $3$, $T(T(X))$ kümesinin $4$ elemanı vardır. $\mu_X \circ \eta_{T(X)}$ fonksiyonu $a$, $b$ ve $\ast$'ı kendilerine gönderir, $\mu_X \circ T(\eta_X)$ de öyle. $5$ elemanlı $T(T(T(X)))$ kümesinde hem $\mu_X \circ T(\mu_X)$ hem $\mu_X \circ \mu_{T(X)}$, $a$ ile $b$'yi yerinde bırakır ve $3$ yeni noktayı $\ast$'a gönderir.

## Alt kümeler

$\mathcal{P}(X)$ [[power-set|kuvvet kümesi]], $X$'in bütün alt kümelerinin kümesidir. Bir $f$ fonksiyonu, $\mathcal{P}(f)(A) = f(A)$ görüntü fonksiyonunu verir. $\eta_X$ fonksiyonu $x$'i $\{x\}$'e gönderir. $\mathcal{P}(\mathcal{P}(X))$'in bir elemanı, alt kümelerden oluşan bir $\mathcal{A}$ kümesidir ve $\mu_X(\mathcal{A}) = \bigcup \mathcal{A}$ bunların birleşimidir. $X = \{a, b\}$ için $\mathcal{P}(X)$ kümesinin $4$, $\mathcal{P}(\mathcal{P}(X))$ kümesinin $16$ elemanı vardır. @fig:mnd-power-set içindeki resim, birleşim fonksiyonunu bu $16$ küme üzerinde gösterir.

::: figure fig:mnd-power-set {fig=f6-mnd-power-set width=0.95}
$X = \{a, b\}$ üzerinde kuvvet kümesi monadının çarpması, $\mathcal{P}(\mathcal{P}(X))$'ten $\mathcal{P}(X)$'e giden birleşim fonksiyonudur. $X$'in alt kümelerinden oluşan $16$ kümenin her biri kendi birleşiminin üstünde durur. $\varnothing$, $\{a\}$, $\{b\}$ ve $X$ üzerindeki liflerin sırasıyla $2$, $2$, $2$ ve $10$ üyesi vardır. Alt kümelerden oluşan bir kümenin birleşimi, küme $X$'i içerdiğinde $X$ olur ve bu $8$ küme verir; küme $\{a\}$ ile $\{b\}$'yi içerip $X$'i içermediğinde de $X$ olur ve bu $2$ küme daha verir. Program, alt kümelerden oluşan $16$ kümenin her birinin birleşimini alır ve lifleri sayar.
:::

Üç eşitlik geçerlidir. $\{A\}$'nın birleşimi $A$'dır, $x \in A$ için tek elemanlı $\{x\}$ kümelerinin birleşimi $A$'dır ve birleşimlerin birleşimi, işe karışan bütün kümelerin birleşimidir.

## Bir grubun etkileri

$G$, birimi $e$ olan bir grup olsun. $T(X) = G \times X$ ve $T(f)(g, x) = (g, f(x))$ olsun. $\eta_X(x) = (e, x)$ ve $\mu_X(h, (g, x)) = (hg, x)$ alalım. $G = \mathbb{Z}/2 = \{0, 1\}$ ve $X = \{a, b\}$ için $T(X)$ kümesinin $4$, $T(T(X))$ kümesinin $8$ elemanı vardır. Örneğin $\mu_X(1, (1, a)) = (0, a)$. Birim eşitlikleri $(e g, x) = (g, x) = (g e, x)$ olduğunu söyler. Üçüncü eşitlik $((kh)g, x) = (k(hg), x)$ olduğunu, yani $G$'nin birleşme yasasını söyler.

## Örneklerin ortak yanı

Her örnekte $T$ bir funktördür, $\eta$ ile $\mu$ de doğal dönüşümlerdir. Üç eşitlik şunlardır:
$$ \mu_X \circ \eta_{T(X)} = 1_{T(X)} , \qquad \mu_X \circ T(\eta_X) = 1_{T(X)} , \qquad \mu_X \circ T(\mu_X) = \mu_X \circ \mu_{T(X)} . $$
Bunlar, $\mu$ çarpım ve $\eta$ birim olmak üzere, bir monoidin yasalarına benzer. Etki monadı için bunlar $G$ grubunun yasalarıdır. Sonraki kısım bunları bir tanım yapar.

::: check chk:mnd-examples
1. Liste monadı için $[[b], [\,], [a, b], [a]]$ üzerinde $\mu_X$'in değerini ve $\eta_X^\ast([b, a])$ değerini hesaplayın.
2. $\{a, b\}$ üzerindeki kuvvet kümesi monadında, alt kümelerden oluşan ve birleşimi $\{a\}$ olan iki kümeyi yazın.
3. $G = \mathbb{Z}/3$ olan etki monadı için $\mu_X(2, (2, x))$ ve $\mu_X(\eta_{T(X)}(1, x))$ değerlerini hesaplayın.
:::

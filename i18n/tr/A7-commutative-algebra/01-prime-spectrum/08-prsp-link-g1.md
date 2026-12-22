---
title: "Bağlantı: topolojik uzaylar"
source: content/A7-commutative-algebra/01-prime-spectrum/08-prsp-link-g1.md
source_hash: "b38af075"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 1.3-1.6, topolojiler hakkında birkaç sözcüğü yerinde tanımladı. G1'i bilen bir okur, spektrumları o kitabın uzayları arasına yerleştirebilir. $T_0$'ın ötesinde spektrumlar, ayırma özelliklerinin çoğunda analizin metrik uzaylarına benzemez. Sonraki bölümler bu kısma bağlı değildir.

## Topolojik uzaylar arasında spektrumlar {#sec:prsp-link-g1-spaces link=G1}

G1 bir [[topological-space|topolojik uzayı]] açık kümeleriyle (@def:tsp-topology), kapalı kümeleri ise bunların tümleyenleri olarak (@def:tsp-closed) tanımlar. Kapalı kümeler için üç kuralımız, tümleyenler alındıktan sonra aynı aksiyomlardır ve kapanışımız @def:tsp-closure tanımındaki kapanıştır. @eq:prsp-basic-meet gereğince $D(f)$ kümeleri, @def:tsp-basis anlamında bir [[topology-basis|taban]] oluşturur. Bir halka homomorfizması, @prop:prsp-functorial gereğince spektrumlar arasında bir [[top-continuous-map|sürekli dönüşüm]] verir.

G1, her açık örtüsünün sonlu bir alt örtüsü olan bir uzaya, hiçbir ayırma aksiyomu istemeden, [[top-compact-space|kompakt]] der (@def:tcpt-compact). Bu anlamda @prop:prsp-quasi-compact, $\operatorname{Spec} A$'nın kompakt olduğunu söyler. Cebir kitapları çoğu kez kuazi kompakt der, çünkü Bourbaki kompakt sözcüğünü Hausdorff uzayları için saklar.

Ayırma aksiyomları, bir spektrumun bir metrik uzaydan ne kadar uzak olduğunu gösterir.

- $\operatorname{Spec} A$ bir [[t0-space|$T_0$ uzayıdır]] (@def:sax-t0). $\mathfrak{p} \ne \mathfrak{q}$ ise bunlardan biri ötekinin içinde değildir; diyelim ki $\mathfrak{p} \not\subseteq \mathfrak{q}$. O zaman $\mathfrak{q} \notin V(\mathfrak{p})$'dir, dolayısıyla $\operatorname{Spec} A \setminus V(\mathfrak{p})$ açık kümesi $\mathfrak{q}$'yu içerir, $\mathfrak{p}$'yi içermez.
- $\operatorname{Spec} A$, ancak ve ancak her nokta kapalıysa, yani her asal maksimalse, ya da eşdeğer olarak $\dim A \le 0$ ise bir [[t1-space|$T_1$ uzayıdır]] (@def:sax-t1). Dolayısıyla $\operatorname{Spec}\mathbb{Z}$ bir $T_1$ uzayı değildir.
- $\operatorname{Spec} A$, ancak ve ancak her asal maksimalse bir [[hausdorff-space|Hausdorff uzayıdır]] (@def:tcpt-hausdorff) [@atiyahmacdonald1969, Bölüm 3, Alıştırma 11]. Bir Hausdorff uzayında her indirgenemez alt küme tek bir noktadır, çünkü iki noktası olsaydı bunların ayrık açık komşulukları olurdu. Dolayısıyla indirgenemez ve sonsuz olan $\operatorname{Spec}\mathbb{Z}$, Hausdorff olmaktan uzaktır.

@prop:tcon-clopen gereğince $X$, ancak ve ancak hem açık hem kapalı olan kümeleri yalnızca $\emptyset$ ve $X$ ise bir [[top-connected-space|bağlantılı uzaydır]] (@def:tcon-connected). Bu, @prop:prsp-idempotents önermesindeki koşuldur. İndirgenemez bir uzay bağlantılıdır, çünkü boş olmayan iki ayrık kapalı kümeye bir ayrılış, $X$'ten farklı iki kapalı kümenin birleşimidir. Karşıtı doğru değildir: iki eksen, indirgenemez olmayan bir bağlantılı uzay oluşturur.

G1'de indirgenemez uzaylar için bir sözcük yoktur, çünkü indirgenemez bir Hausdorff uzayı bir noktadır. Sonsuz bir küme üzerindeki [[cofinite-topology|sonlu tümleyenler topolojisi]] indirgenemezdir ve $\operatorname{Spec}\mathbb{C}[x]$'in kapalı noktalarının topolojisidir. @exr:prsp-localization-image alıştırmasındaki $\mathbb{Z}_{(p)}$'nin spektrumu [[sierpinski-space|Sierpiński uzayıdır]].

Hangi uzaylar spektrumdur? Bir spektrum kuazi kompakttır ve bir $T_0$ uzayıdır. Kuazi kompakt açık kümeleri bir taban oluşturur ve sonlu kesişimler altında kapalıdır; her indirgenemez kapalı kümenin de bir jenerik noktası vardır. Hochster bu özellikleri olan bir uzaya spektral uzay dedi. 1969'da bu özelliklerin yeterli olduğunu ispatladı [@hochster1969]: bir topolojik uzay, ancak ve ancak bir spektral uzay ise bir $A$ halkası için $\operatorname{Spec} A$'ya homeomorftur. Bunu ispatsız ifade ediyoruz. @exr:prsp-hochster kolay yönü ister. Dolayısıyla her sonlu $T_0$ uzayı, spektral olduğundan, bir spektrumdur.

---
title: Teoremlerin sınırları ve yolun devamı
source: content/F2-logic/11-incompleteness/07-inc-road.md
source_hash: "2d97c4d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eksiklik teoremleri çoğu zaman desteklemedikleri biçimlerde anılır. Bu kısım önce teoremlerin neyi söylemediğini listeler. Sonra bir sonuç daha çıkarır: ispatlanabilirliğin karar verilemezliği. Son olarak F5 Hesaplanabilirlik cildinin neyi ispatladığını listeler.

## Teoremlerin söylemedikleri

@thm:inc-first içindeki her hipotez gereklidir. @fig:inc-map bu cildin teorilerini yerleştirir.

1. Her aritmetik teorisinin eksik olduğu doğru değildir. Presburger aritmetiği tamdır ve karar verilebilirdir (@thm:pa-presburger-complete). Dilinde çarpma yoktur, bu yüzden $\mathsf{Q}$'yu içermez ve @thm:inc-first ona uygulanmaz.
2. $\operatorname{Th}(\mathfrak{N})$ teorisi $\mathsf{Q}$'yu içerir ve tamdır (@prop:dfn-th-complete). Bu yüzden aksiyomlar kümesi karar verilebilir değildir ve hiçbir program onu listelemez (@exr:inc-th-not-listable). Eksiklik, aritmetiğin değil, bir programın denetleyebildiği teorilerin bir özelliğidir.
3. $G_T$ cümlesi mutlak anlamda “doğru ama ispatlanamaz” değildir. $\mathfrak{N}$ içinde doğrudur ve $T$ içinde ispatlanamaz. $T \cup \{G_T\}$ teorisi onu ispatlar ve bu teorinin karar vermediği kendi $G_{T \cup \{G_T\}}$ cümlesi vardır.
4. İkinci teorem, $\mathsf{PA}$'nın tutarlılığının şüpheli olduğunu söylemez. $\mathsf{PA}$'nın $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlamadığını söyler. Daha güçlü teoriler onu ispatlar. Küme teorisi $\mathfrak{N}$'nin $\mathsf{PA}$'nın bir modeli olduğunu ispatlar, bu yüzden sağlamlıkla $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar. F13 İspat Teorisi, $\mathrm{Con}_{\mathsf{PA}}$'yı, tek bir ilke, yani $\varepsilon_0$ ordinali boyunca tümevarım eklenmiş zayıf bir teoride ispatlar.
5. Teoremler bir programın denetleyebildiği bir teori ister, ama bir liste yeter. Bir program $T$'nin $\alpha_0, \alpha_1, \dots$ aksiyomlarını listeliyorsa, $\alpha_n$ yerine $\alpha_n$'nin $n + 1$ kopyasının tümel evetlemesini koyun. Yeni aksiyomlar kümesinin teoremleri aynıdır ve küme karar verilebilirdir: kopyaları sayın, sonra listeyi o indise kadar çalıştırın.

::: figure fig:inc-map {fig=f2-inc-map width=0.95}
Aritmetik teorileri. Presburger aritmetiği $\mathsf{Pr}$ tamdır, karar verilebilirdir ve $\mathsf{Q}$'yu içermez. $\mathsf{Q} \subseteq \mathsf{PA} \subseteq \mathsf{PA} \cup \{\mathrm{Con}_{\mathsf{PA}}\}$ teorilerinin aksiyomlar kümeleri karar verilebilirdir ve bu teoriler tam değildir. $\operatorname{Th}(\mathfrak{N})$ teorisi hepsini içerir ve tamdır, ama hiçbir program onu listelemez.
:::

## İspatlanabilirlik karar verilebilir değildir

Tarski teoreminin köşegen yöntemi, $\mathsf{Q}$ içinde temsil edilen her küme için işe yarar. $T$'nin teoremleri kümesiyle bu yöntem sıradaki sonucu verir. Buradaki $T$ teorisinin aksiyomlar kümesinin karar verilebilir olması gerekmez.

::: corollary cor:inc-church (İspatlanabilirliğin karar verilemezliği)
1. $T$, $\mathcal{L}_A$ dilinde $\mathsf{Q}$'yu içeren tutarlı bir teori olsun. O zaman hiçbir program, her $\sigma$ cümlesi için $T \vdash \sigma$ olup olmadığına karar vermez.
2. Hiçbir program, $\mathcal{L}_A$'nın her $\sigma$ cümlesi için $\sigma$'nın geçerli olup olmadığına karar vermez.
:::

::: proof
1. Bir programın $T \vdash \sigma$ olup olmadığına karar verdiğini varsayın. O zaman bir program, $T$'nin teoremlerinin Gödel numaraları kümesi $D$'ye üyeliğe karar verir: sayıyı @alg:inc-decode ile çözün, bir cümle olduğunu sınayın ve ilk programı çalıştırın. @prop:inc-representability içindeki madde 2 gereğince bir $\theta(y)$ formülü $D$'yi $\mathsf{Q}$ içinde temsil eder. Köşegen lemması $\neg \theta(y)$'ye uygulanınca $\mathsf{Q} \vdash \sigma \leftrightarrow \neg \theta(\overline{\ulcorner \sigma \urcorner})$ olan bir $\sigma$ verir. $T \vdash \sigma$ ise $\ulcorner \sigma \urcorner \in D$ olur, yani $\mathsf{Q} \vdash \theta(\overline{\ulcorner \sigma \urcorner})$, yani $\mathsf{Q} \vdash \neg \sigma$ ve $T$ tutarsızdır. $T \nvdash \sigma$ ise $\mathsf{Q} \vdash \neg \theta(\overline{\ulcorner \sigma \urcorner})$, yani $\mathsf{Q} \vdash \sigma$ ve $T \vdash \sigma$ olur. İki durum da imkânsızdır.
2. $\kappa$, $\mathsf{Q}$'nun sekiz aksiyomunun tümel evetlemesi olsun. Bir $\sigma$ cümlesi, ${\to}\mathrm{I}$ ve ${\to}\mathrm{E}$ nedeniyle ancak ve ancak $\vdash \kappa \to \sigma$ ise $\mathsf{Q}$'nun teoremidir. Sağlamlık ve tamlık teoremi (@thm:henk-completeness) nedeniyle bu da ancak ve ancak $\kappa \to \sigma$ geçerli ise olur. Yani geçerliliğe karar veren bir program $\mathsf{Q}$ içinde ispatlanabilirliğe de karar verir. $\mathfrak{N} \models \mathsf{Q}$ olduğundan $\mathsf{Q}$ tutarlıdır ve madde 1 uygulanır.
:::

Madde 2, Church teoreminin (@thm:henk-church) $\mathcal{L}_A$ dili için biçimidir [@church1936; @turing1937]. @prop:henk-listable ile birlikte, $\mathcal{L}_A$'nın geçerli olmayan cümlelerini hiçbir programın listelemediğini gösterir. Madde 1 ayrıca @cor:inc-rosser sonucunun ikinci bir ispatını verir. Aksiyomlar kümesi listelenebilir olan tam bir teori karar verilebilirdir (@rem:dfn-complete-decidable) ve madde 1 gereğince $\mathsf{Q}$'yu içeren tutarlı bir $T$ karar verilebilir değildir. Yani böyle bir $T$ tam değildir. Bu ispat, $T$'nin karar vermediği bir cümleyi adıyla göstermez.

## F5'in ispatladıkları

Bu bölümün iki sonucu ispatsız verilmiştir: temsil edilebilirlik teoremi (@prop:inc-representability) ve türetilebilirlik koşulları (@prop:inc-derivability-conditions). İkisi de program kavramının kesin bir tanımını ister. F5 Hesaplanabilirlik bu tanımı verir ve @fig:inc-road parçaların nasıl birleştiğini gösterir.

::: figure fig:inc-road {fig=f2-inc-road width=0.95}
Bu bölümün sonuçları. Kesikli kenarlı kutular burada ispatsız verilir. Bunlar, F5'in ispatladığı temsil edilebilirlik ile F5'in birincisini ispatladığı türetilebilirlik koşullarıdır. Öbür kutular bu bölümde, bunlardan, @sec:inc-numbering içindeki kodlamadan ve @sec:inc-beta içindeki $\beta$ fonksiyonundan ispatlanır.
:::

F5 hesaplanabilir fonksiyonları makinelerle ve özyinelemeyle birkaç biçimde tanımlar ve tanımların uyuştuğunu ispatlar. Bir kümenin ancak ve ancak hem kendisi hem de tümleyeni listelenebilir ise karar verilebilir olduğunu ispatlar. Duran programların kümesinin listelenebilir ama karar verilebilir olmadığını da ispatlar. @prop:inc-representability önermesini @sec:inc-beta içindeki $\beta$ fonksiyonuyla ispatlar.

Türetilebilirlik koşullarından D1'i F5 ispatlar. D2 ve D3'ün arkasındaki fikirleri açıklar ve bunların ispatları için literatüre gönderme yapar [@hilbertbernays1939; @smith2013]. F13 İspat Teorisi'nin Bölüm 1'i, üç koşulun hepsini $\mathsf{PA}$'dan daha zayıf bir teori olan ilkel özyinelemeli aritmetik için ispatlar.

F8 Model Teorisi, $\neg G_{\mathsf{PA}}$'nın doğru olduğu ve $\mathrm{Prov}_{\mathsf{PA}}$ yüklemi için tanığın standart olmayan bir sayı olduğu, $\mathsf{PA}$'nın standart olmayan modellerine döner. F13 İspat Teorisi, $\mathsf{PA}$'nın gücünü ölçer ve yukarıda anlatıldığı gibi $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar.

::: check chk:inc-road
1. Presburger aritmetiğinin aksiyomlar kümesi karar verilebilirdir ve teori tutarlıdır. @thm:inc-first içindeki hangi hipotez ona uymaz?
2. $\mathfrak{M}$, $\mathsf{PA} \cup \{\neg G_{\mathsf{PA}}\}$ teorisinin bir modeli olsun. $\mathfrak{M} \models \mathrm{Prf}_{\mathsf{PA}}[c, \ulcorner G_{\mathsf{PA}} \urcorner]$ olan bir $c$ elemanının neden bir sayı teriminin değeri olmadığını açıklayın.
3. @cor:inc-church içindeki madde 1 neden karar verilebilir bir aksiyomlar kümesi istemezken @thm:inc-first ister?
:::

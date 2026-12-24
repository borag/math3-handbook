---
title: Zincirleme ve Dudley eşitsizliği
source: content/P8-high-dimensional-probability/10-chaining/index.md
source_hash: "06e4dec2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Brown hareketinin $[0, 1]$ aralığındaki bir ızgara üzerinde aldığı $N$ değer için birleşim sınırı $N$ ile büyür; oysa bütün bu değerler, maksimumu sonlu olan sürekli bir yoldan gelir. @fig:chn-opening aradaki farkı gösteriyor.

::: figure fig:chn-opening {fig=p8-chn-opening width=1.0 panels=2}
(a) Brown hareketinin $[0, 1]$ üzerindeki bir yolu ve maksimumu (nokta). (b) $\frac1N, \frac2N, \ldots, 1$ ızgarası üzerindeki maksimumun ortalaması (noktalar), limiti $\sqrt{2/\pi}$ (kesikli) ve Kısım 1.8'deki $\sqrt{2 \log N}$ sınırı (düz). $N$ ekseni logaritmiktir.
:::

Birleşim sınırı, komşuların neredeyse eşit olduğunu kullanmaz. Zincirlemede her nokta, gittikçe incelen ağlardan geçen kısa adımlı bir zincirle kaba bir ağın bir noktasına bağlanır. Sonuç, bir sürecin supremumu için, indis kümesinin örtme sayılarıyla verilen bir sınırdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- alt Gauss artışlı bir süreç için bir uzaklık ve sürecin bir versiyonunu bulmak;
- bir supremumun ortalamasını ve kuyruğunu entropi integraliyle sınırlamak;
- bir sürecin yollarının sürekli olduğunu göstermek ve bu yolların salınımını sınırlamak;
- bir örneklemin hatasını bütün Lipschitz fonksiyonları için birlikte ve bir VC sınıfı için logaritmasız sınırlamak;
- entropi integralinin fazla büyük olabileceğini bir örnekle göstermek;
- sonlu bir nokta kümesinin entropi toplamını hesaplamak.

## Ön koşullar

Bölüm 1: @thm:sgv-equivalence, @prop:sgv-sum, @prop:sgv-maximum, @prop:sgv-gaussian-maximum. Bölüm 6: @def:rmn-covering, @prop:rmn-packing, @prop:rmn-volume. Bölüm 8: @def:gcp-canonical-metric, @thm:gcp-sudakov, @lem:gcp-maurey. Bölüm 9: @thm:vcu-symmetrization, @thm:vcu-covering. P1: @lem:lln-hoeffding-lemma, @thm:borel-cantelli-first. P3: @def:brown-brownian, @prop:brown-maximum. N3: @thm:cmpl-extension. N6: @thm:mct-monotone, @prop:lsp-riesz-subsequence.

Bu bölümde $T$, üzerinde bir $d$ uzaklığı bulunan boş olmayan bir indis kümesidir ve $\Delta(T)$ onun çapıdır. Bölüm 8'deki gibi, iki farklı nokta için $d(s, t) = 0$ olmasına izin veririz. $N(T, d, \varepsilon)$ bir örtme sayısıdır; parantezsiz $N$ ise bir örneklemin ya da bir ızgaranın büyüklüğüdür. Yalnızca $\varepsilon$ üzerinden alınan bir integralde $\sqrt{\log N(T, d, \varepsilon)}$ yerine $\sqrt{\log N}$ yazarız. Örtme sayısı $\infty$ ise $\sqrt{\log N(T, d, \varepsilon)}$ fonksiyonu da $\infty$ olur. $C$ ve $c$ harfleri pozitif evrensel sabitlerdir.

Programlar `examples/P8/chaining/` klasöründedir.

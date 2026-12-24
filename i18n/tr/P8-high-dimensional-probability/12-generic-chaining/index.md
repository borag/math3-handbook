---
title: Jenerik zincirleme ve baskın ölçü teoremi
source: content/P8-high-dimensional-probability/12-generic-chaining/index.md
source_hash: "220ed1b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\ell^2$ uzayının koordinat eksenleri üzerinde $t_k = e_k/\sqrt{1 + \log k}$, $k \ge 1$, noktalarını alın. $X_k = \langle g, t_k \rangle$ Gauss sürecinin supremumu sonludur: beklenen değeri en çok $2.1$'dir. Dudley eşitsizliği ise $\infty$ sınırını verir. Kaybedilen nedir ve bunu onarabilir miyiz? @fig:gnc-opening, Kısım 12.1'in cevabını gösteriyor. Her bir noktanın maliyeti sınırlıdır, ama düzeyler en büyük maliyetlerine farklı noktalarda ulaşır ve Dudley sınırı bu en büyük maliyetleri toplar.

::: figure fig:gnc-opening {fig=p8-gnc-opening width=1.0 panels=2}
Büyük bir $n$ için ilk $n$ nokta $t_k$, $\log_2 \log_2 k$ değerine göre. (a) $t_k$'nin uzunluğu $a_k$. Düşey kesikli doğrular $k = 2^{2^m}$ değerlerindedir ve $m$ sayısı, $m$ düzeyinde ulaşılan noktaların yanında durur. (b) $t_k$ noktası için @eq:gnc-one-point toplamı (düz çizgi), $5.8$ sayısı (kesikli çizgi) ve @eq:gnc-sup-inside ifadesinin kısmi toplamları (noktalar).
:::

Bu bölüm her noktaya kendi zincirini verir. Ortaya çıkan sayı $\gamma_2(T, d)$'dir ve yalnızca $T$ kümesinin uzaklıklarına bağlıdır. Ana teorem, bu sayının, evrensel sabitler farkıyla, bir Gauss sürecinin supremumunun beklenen değeri olduğunu söyler.

Teorem, Gauss olmayan süreçleri de sınırlar. Bunu sınırlı bir küme üzerinde bir rastgele matris için kullanırız ve örneklem kovaryansı için Bölüm 11'in açık bıraktığı sınırı ispatlarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- entropi integralinin neden fazla büyük olabileceğini açıklamak;
- bir alt Gauss sürecini kendi seçtiğiniz bir kabul edilebilir diziyle sınırlamak;
- baskın ölçü teoremini büyüme koşulu ve bir bölüntüler dizisi ile ispatlamak;
- bir alt Gauss sürecini bir Gauss süreciyle karşılaştırmak;
- bir kümedeki bütün $x$'ler için $\lvert Ax \rvert$ uzunluklarını aynı anda denetim altında tutmak;
- rastgele işaretlerin toplamları ve rastgele alt kümeler için bilinenleri ifade etmek.

## Ön koşullar

Bölüm 1: @prop:sgv-norm, @thm:sgv-equivalence, @prop:sgv-sum, @prop:sgv-maximum, @lem:sgv-product, @eq:sgv-bernstein-weights. Bölüm 2: @thm:rvd-norm, @def:rvd-isotropic. Bölüm 3: @thm:cms-gauss. Bölüm 6: @def:rmn-covering, @prop:rmn-volume. Bölüm 8: @def:gcp-canonical-metric, @thm:gcp-sudakov-fernique, @thm:gcp-sudakov, @thm:gcp-chevet, @prop:gcp-width, @prop:gcp-width-table. Bölüm 10: @def:chn-process, @prop:chn-separable, @thm:chn-dudley, @prop:chn-gap. P1: @thm:borel-cantelli-first.

$c$ ve $C$ harfleri pozitif evrensel sabitlerin yerine geçer ve değerleri satırdan satıra değişebilir. $T$ üzerindeki bir $d$ uzaklığı, bir sürecin kanonik metriğinde olduğu gibi, iki farklı nokta için $0$ olabilir. $\log_2$ dışında bütün logaritmalar doğaldır. Programlar `examples/P8/generic/` içindedir.

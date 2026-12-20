---
title: Kümülatif hiyerarşi ve yansıma ilkesi
source: content/F3-set-theory/10-cumulative-hierarchy/index.md
source_hash: "cf426c36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Boş kümeyle başlayın. Elinizdeki kümenin bütün alt kümelerini alın ve bunu sonlu ötesi sayıda yineleyin. Her limit adımında şimdiye kadar kurulan her şeyi toplayın. Elde ettiğiniz kümeler, kümülatif hiyerarşinin $V_\alpha$ aşamalarını oluşturur ve @fig:cum-opening bunları V harfi olarak çizer. Bu bölüm, temel aksiyomu altında her kümenin bir aşamada göründüğünü gösterir. Böylece aşamalar, kümeler evreninin tamamının bir haritasını verir.

::: figure fig:cum-opening {fig=f3-cum-opening width=0.75}
$V$ evreni, V harfi olarak. Ordinaller ekseni boyunca yukarı çıkar ve $V_\alpha$ aşaması, $\alpha$ düzeyinin altında kalan kısımdır. Aşamalar $\alpha$ ile birlikte büyür ve her küme bir aşamadadır.
:::

Kısım 10.1 aşamaları tanımlar ve küçük indisler için büyüklüklerini bulur; $V_\omega$, Bölüm 1'deki kalıtsal sonlu kümelerin kümesidir. Kısım 10.2, bir kümenin ilk göründüğü aşama olan rank kavramını tanımlar ve Kısım 10.3 temel aksiyomunu $\in$ üzerinde bir tümevarım ve özyineleme ilkesine dönüştürür. Kısım 10.4, Bölüm 2'deki sayı sistemlerini hiyerarşide yerleştirir. Kısım 10.5, $\kappa$ bir erişilemez kardinal olduğunda $V_\kappa$'nın ZFC'nin bir modeli olduğunu gösterir; dolayısıyla ZFC, böyle kardinallerin var olduğunu ispatlayamaz. Kısım 10.6 yansıma ilkesini ispatlar: $V$ içinde doğru olan her formül bir aşamada doğrudur. Kısım 10.7 Mathlib adlarını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük $n$ için $V_n$ aşamalarını, büyüklükleri ve Ackermann kodlarıyla birlikte, @alg:cum-stage ile hesaplamak;
- her aşamanın geçişken olduğunu ve temel aksiyomunun her kümeyi bir aşamaya yerleştirdiğini ispatlamak;
- bir kümenin rankını ve geçişken kapanışını elle ve @alg:cum-rank ile @alg:cum-transitive-closure ile hesaplamak;
- bütün kümeler hakkındaki önermeleri $\in$-tümevarımıyla ispatlamak ve fonksiyonları $\in$-özyinelemesiyle tanımlamak;
- $\omega$, $\mathbb{R}$ ve $\mathcal{P}(\mathbb{R})$ kümelerinin aşamasını bulmak ve $V_{\omega + \omega}$'nın Zermelo aksiyomlarının bir modeli, ama değiştirme aksiyomunun bir modeli olmadığını göstermek;
- erişilemez bir $\kappa$ için $V_\kappa$'nın ZFC'nin bir modeli olduğunu ispatlamak ve ZFC'nin $\kappa$'nın var olduğunu neden ispatlamadığını açıklamak;
- yansıma ilkesini ifade edip ispatlamak ve ZFC'nin sonlu bir aksiyom kümesi olmadığını çıkarmak;
- `ZFSet.vonNeumann`, `ZFSet.rank`, `ZFSet.inductionOn` ve `Cardinal.IsInaccessible` Mathlib adlarını okumak.

## Ön koşullar

Bölüm 1'in aksiyomlarına, özellikle temel aksiyomuna (@def:zfc-foundation, @def:zfc-replacement) ve Ackermann kodlarıyla birlikte kalıtsal sonlu kümelere (@def:zfc-hereditarily-finite, @thm:zfc-ackermann) ihtiyacınız var. Bölüm 2'den geçişken kümeleri ve ikilileri bilmeniz gerekir (@def:zrel-transitive, @def:zrel-kuratowski-pair). Bölüm 3'ten ordinalleri (@def:wo-ordinal, @def:wo-limit), Bölüm 4'ten iyi temelli bağıntılar üzerinde özyinelemeyi (@thm:tfr-recursion, @thm:tfr-recursion-wf, @prop:tfr-epsilon-well-founded) bilmeniz gerekir. Bölüm 6 ve 8'den bet sayılarını, düzenli kardinalleri ve güçlü limitleri bilmeniz gerekir (@def:crd-beth, @def:cof-regular, @def:cof-strong-limit). Kısım 10.5, Gödel'in ikinci eksiklik teoremini F2'den alarak ifade eder (@thm:inc-second).

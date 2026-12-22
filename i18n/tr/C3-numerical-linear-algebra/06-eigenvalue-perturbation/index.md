---
title: Özdeğerler için pertürbasyon teorisi
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/index.md
source_hash: "c18a24e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:ept-opening içindeki resim, 16 mertebeli bir Jordan bloğunun köşesine $10^{-16}$ büyüklüğünde tek bir eleman eklendikten sonraki özdeğerlerini gösterir. 0 özdeğeri, yarıçapı 0.1 olan çember üzerinde 16 özdeğere ayrılmıştır.

::: figure fig:ept-opening {fig=c3-ept-opening width=0.9}
16 mertebeli $J$ Jordan bloğunun 0 özdeğeri (siyah) ve $J + E$ matrisinin 16 özdeğeri (vurgulu). Burada $E$ matrisinin tek elemanı $(16, 1)$ köşesindeki $10^{-16}$'dır. Özdeğerler $\lvert z \rvert = 0.1$ çemberi (kesikli) üzerindedir. Hesaplanan değerlerin modülü 12 basamağa kadar 0.1'dir.
:::

Hesaplanan bir özdeğer, yakın bir matrisin kesin özdeğeridir. Bu yüzden doğruluğu, pertürbasyon teorisinin bir sorusudur. $A + E$ matrisinin özdeğerleri, $A$ matrisinin özdeğerlerinden en çok ne kadar uzakta olabilir?

Normal bir matris için cevap en çok $\lVert E \rVert_2$'dir. Diğer matrislerde cevap, matrisin normallikten ne kadar uzak olduğuna bağlıdır. Bunu özdeğerlerin koşul sayılarıyla, normallikten sapmayla ve sözde spektrumlarla ölçeriz. Hermitsel matrisler için özdeğerlerde ve değişmez alt uzaylarda keskin sınırlar elde edilir.

Programlar `examples/C3/pspec/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- basit bir özdeğerin sol ve sağ özvektörlerini ve koşul sayısını hesaplamak;
- $A + E$ matrisinin özdeğerlerini Bauer-Fike teoremiyle ve Henrici'nin normallikten sapma ölçüsüyle sınırlamak;
- pertürbe edilmiş bir Hermitsel matrisin özdeğerlerini Weyl, Hoffman-Wielandt ve Kato-Temple sınırlarıyla sınırlamak;
- iki alt uzay arasındaki kanonik açıları bulmak ve bir değişmez alt uzayın dönmesini sin teta teoremiyle sınırlamak;
- sözde spektrumları üç denk biçimde tanımlamak ve bir ızgara üzerinde hesaplamak;
- değerler alanını hesaplamak, $\lVert A^k \rVert$ ve $\lVert e^{tA} \rVert$ ifadelerinin geçici büyümesini bundan ve sözde spektrumlardan okumak.

## Ön koşullar

A2'den [[eigenvalue|özdeğerler]] ve [[eigenvector|özvektörler]], [[schur-form|Schur biçimi]] (@thm:spec-schur), [[normal-operator|normal]] ve [[self-adjoint-operator|Hermitsel]] matrisler, Gershgorin teoremi (@thm:man-gershgorin), Bauer-Fike teoremi (@prop:man-bauer-fike) ile Courant-Fischer ve Weyl teoremleri (@thm:man-courant-fischer, @cor:man-weyl) gerekir. C1'den [[eigenvalue-condition-number|özdeğerin koşul sayısı]] (@def:evc-eigenvalue-condition, @prop:evc-condition-first-order) ve pertürbe edilmiş Jordan bloğu (@prop:evc-jordan-perturbation) gerekir. A1'den ve Bölüm 5'ten [[singular-value|tekil değerler]] ile [[spectral-norm|spektral norm]] gerekir.

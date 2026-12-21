---
title: "Kolmogorov karmaşıklığı"
source: content/F5-computability/12-kolmogorov-complexity/index.md
source_hash: "268fa098"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı dizgilerin kısa betimlemeleri vardır, bazılarının yoktur. Uzunluğu $64$ olan $0101 \cdots 01$ dizgisi “$01$ otuz iki kez” diye betimlenir, ama $64$ yazı tura atışından oluşan bir dizginin kendisinden çok daha kısa bir betimlemesi hemen hemen hiçbir zaman olmaz. Bu bölümde bir dizgiyi, onu yazdıran en kısa programın uzunluğuyla ölçeriz.

::: figure fig:kolm-opening {fig=f5-kolm-opening width=1.0}
Uzunluğu $64$ olan üç dizgi: bir örüntü, $\pi$'nin ilk $64$ ikili basamağı ve yazı tura atışları yerine SHA-256'dan alınan $64$ bit. Sağda, her biri için @sec:kolm-descriptions kısmındaki küçük $D$ dilinde en kısa programın uzunluğu var. $D$ yalnızca örüntüyü bulur, bu yüzden $\pi$'nin maliyeti atışlarınkiyle aynıdır.
:::

Bu ölçü makineye yalnızca bir sabit farkıyla bağlıdır ve dizgilerin çoğu sıkıştırılamaz. Berry paradoksu ölçünün hesaplanabilir olmadığını gösterir ve Chaitin'in eksiklik teoremini verir. Go paketi `examples/F5/kolm` dizinindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $C(x)$ değerini tanımlamak ve değişmezlik teoremini ispatlamak;
- programları sayarak dizgilerin çoğunun sıkıştırılamaza yakın olduğunu göstermek;
- $C$'nin hesaplanabilir olmadığını ama yukarıdan hesaplanabilir olduğunu ispatlamak;
- Chaitin'in eksiklik teoremini ispatlamak;
- $K(x)$ ve $\Omega$ değerlerini tanımlamak ve $\Omega$'nın bitlerinden durma sorusuna karar vermek;
- sıkıştırılamaz dizgilerle alt sınırları ispatlamak.

## Ön koşullar

Turing makineleri ve Pal (@def:turm-machine, @prop:turm-palindromes), evrensel fonksiyon (@thm:halt-universal), dönüşümlü yürütme (@alg:halt-dovetail), h.s. kümeler (@thm:cenum-equivalent-forms) ve $\Sigma_1$-tamlık (@thm:ginc-sigma-one-complete). D12'deki Kraft eşitsizliği (@prop:grd-kraft) @sec:kolm-prefix kısmında hatırlatılır.

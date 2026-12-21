---
title: Karmaşık çarpıma ilk bakış
source: content/T4-elliptic-curves/10-complex-multiplication/index.md
source_hash: "3a073d22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}[i]$ kare kafesi, çeyrek dönme olan $i$ ile çarpma altında kendi üzerine gider. $\omega = (-1 + \sqrt{-3})/2$ olmak üzere $\mathbb{Z}[\omega]$ üçgen kafesi, bir tur dönmenin üçte biri olan $\omega$ ile çarpma altında kendi üzerine gider (@fig:cmul-opening). Tipik bir kafesin böyle bir simetrisi yoktur.

::: figure fig:cmul-opening {fig=t4-cmul-opening width=0.95}
Solda: $|z| \le 2.3$ diskindeki $\mathbb{Z}[i]$ kafesinin 21 noktası ve $2 + i$ noktasını $-1 + 2i$ noktasına götüren $z \mapsto iz$ çeyrek dönmesi. Sağda: aynı diskteki $\mathbb{Z}[\omega]$ kafesinin 19 noktası ve $2$ noktasını $2\omega$ noktasına götüren, $120$ derecelik $z \mapsto \omega z$ dönmesi.
:::

Bölüm 8 gereğince bu iki kafes, $\mathbb{C}$ üzerinde $y^2 = x^3 - x$ ve $y^2 = x^3 + 1$ eğrileridir ve bu dönmeler $\mathbb{Z}$ dışında kalan endomorfizmalardır. Böyle fazladan endomorfizmaları olan eğriler, karmaşık çarpımlı eğrilerdir. Bunların kafesleri, $\tau$ bir ikinci derece denklemin kökü olmak üzere $\mathbb{Z} + \mathbb{Z}\tau$ biçimindedir ve endomorfizma halkaları sanal kuadratik cisimlerdeki düzenlerdir.

İkili kuadratik formlarla tanımlanan Gauss sınıf sayısı $h(D)$, verilen bir düzene sahip kafeslerin sayısını verir. $j(\tau)$ değerleri derecesi $h(D)$ olan cebirsel tam sayılardır ve tam 13 düzen için rasyoneldir. Bunlardan biri, $e^{\pi\sqrt{163}}$ sayısının bir tam sayıya uzaklığının neden $10^{-12}$'den küçük olduğunu açıklar. $\mathbb{F}_p$ üzerinde karmaşık çarpım, $y^2 = x^3 - x$ eğrisinin noktalarının sayısı için Gauss formülünü ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kafesin endomorfizma halkasını bulmak ve $\mathbb{C}$ üzerindeki bir eğrinin karmaşık çarpıma sahip olup olmadığına karar vermek;
- sanal kuadratik bir cisimdeki bir düzenin diskriminantını ve kondüktörünü hesaplamak;
- pozitif tanımlı bir ikili kuadratik formu indirgemek, bir diskriminantın indirgenmiş formlarını listelemek ve sınıf sayısını bulmak;
- sanal kuadratik $\tau$ için $j(\tau)$ değerini $q$-serisiyle ve küçük bir diskriminantın Hilbert sınıf polinomunu hesaplamak;
- $y^2 = x^3 - x$ ve $y^2 = x^3 + 1$ eğrilerinin $\mathbb{F}_p$ üzerindeki noktalarını, $p$ sayısının bir çarpanlara ayrılışından saymak.

## Ön koşullar

Bölüm 2'den [[j-invariant-weierstrass|j-değişmezi]] (@def:glaw-j-invariant) ve @thm:glaw-j-classifies gerekir. Bölüm 6'dan [[frobenius-endomorphism|Frobenius endomorfizması]] (@def:ecff-frobenius), onun [[trace-of-frobenius|izi]] (@def:ecff-trace), Hasse sınırı (@thm:ecff-hasse) ve [[supersingular-curve|süpertekil eğriler]] (@def:ecff-supersingular) gerekir. Bölüm 8'den [[homothetic-lattices|homotetik kafesler]] (@def:ctor-homothetic), @thm:ctor-j-agree ve simitler arasındaki dönüşümler (@thm:ctor-maps) gerekir. Bölüm 9'dan [[curve-endomorphism-ring|endomorfizma halkası]] (@def:isog-endomorphism-ring) ve onun sınıflandırması (@thm:isog-endomorphism-classification) gerekir.

N5, Bölüm 13'ten [[modular-group|modüler grup]] (@def:ell-modular-group), onun temel bölgesi (@prop:ell-fundamental-domain) ve [[j-invariant|modüler j-değişmezi]] (@def:ell-j-invariant) gerekir. A4'ten [[quadratic-integer-ring|kuadratik tam sayılar halkaları]] (@def:idom-quadratic-ring) ve [[ideal|idealler]] (@def:rng-ideal) gerekir. T1'den [[gaussian-integer|Gauss tam sayıları]] (@def:sqs-gaussian-integer) ve iki kare toplamlarının sayısı (@prop:sqs-r2) gerekir. A1'den [[quadratic-form|kuadratik formlar]] gerekir.

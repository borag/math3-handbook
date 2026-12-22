---
title: "z dönüşümü"
source: content/C6-signal-processing/05-z-transform/index.md
source_hash: "235fc6d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir avluda bir ses kaydediyorsunuz. Bir duvar sesi geri gönderir, dolayısıyla mikrofon her kelimeyi iki kez duyar: bir kez sizden, saniyenin dörtte biri kadar sonra da duvardan, $0.6$ katı büyüklükte. Bir program yankıyı kayıttan kaldırabilir mi? Sesi bilmez. Yalnızca gecikmeyi ve $0.6$ çarpanını bilir.

::: figure fig:ztrf-echo {fig=c6-ztrf-echo width=1}
Bir yankı ve ters filtresi. (a) Kısa bir $x$ sesi (kesikli) ve $y[n] = x[n] + 0.6\, x[n-40]$ kaydı (düz çizgi). (b) Ters filtrenin sıfırdan farklı katsayıları, $40k$ zamanlarındaki $(-0.6)^k$. (c) Tersin ilk terimlerinin $y$'ye uygulanması. $0$ ve $40$'taki katsayılarla, büyüklüğü $0.36$ olan ikinci bir yankı kalır (kesikli). Bütün katsayılarla $x$ sesi geri gelir (düz çizgi).
:::

Kaldırabilir ve programın tek bir satırı vardır. Bölüm 1'in frekans yanıtı bir filtreyi yalnızca birim çember üzerinde görür. Bu bölüm $z$ değişkeninin çemberden ayrılmasına izin verir. Yanıt, karmaşık düzlemin bir parçası üzerinde bir fonksiyon olur ve bir özyineleme için iki polinomun oranıdır. Sıfırları ve kutupları size özyinelemenin kararlı olup olmadığını, hangi frekansları giderdiğini, ne kadar geç yanıt verdiğini ve katsayılarını ne kadar yuvarlayabileceğinizi söyler.

Programlar `examples/C6/ztransform/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sinyalin z dönüşümünü ve yakınsama bölgesini bulmak ve sinyali geri elde etmek;
- bir özyinelemenin darbe yanıtını, kutuplarının kuvvetlerinin bir toplamı olarak yazmak;
- bir özyinelemenin kararlı olup olmadığına, bir kök hesaplamadan, katsayılardan karar vermek;
- bir çentik filtre, bir tüm geçiren filtre ve bir alçak geçiren Butterworth filtresi tasarlamak;
- bir güç spektrumunu çarpanlarına ayırmak ve kazancı verilen ve enerjisi en erken olan filtreyi bulmak;
- bir özyinelemenin, katsayılarının yuvarlanmasına dayanan bir biçimini seçmek.

## Ön koşullar

Bölüm 1'den kararlılık (@thm:ltis-stability) ve frekans yanıtı (@def:ltis-frequency-response) gerekir. N5'ten bir [[annulus|dairesel halka]] üzerindeki [[laurent-series|Laurent serisi]] (@thm:laur-laurent), basit kesirler (@cor:laur-partial-fractions), rezidü teoremi (@thm:res-residue-theorem), Rouché teoremi (@thm:argp-rouche) ve [[mobius-transformation|Möbius dönüşümleri]] gelir. C1'in Bölüm 11'i [[linear-difference-equation|doğrusal fark denklemi]]ni inceler (@thm:lmm-difference-equation). Kısım 5.8, [[chebyshev-polynomial|Chebyshev polinomları]]nı (@def:bap-chebyshev-t) ve [[condition-number|koşul sayısı]]nı kullanır.

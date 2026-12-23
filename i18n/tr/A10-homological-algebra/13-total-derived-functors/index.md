---
title: "Türetilmiş kategoriler arasında türetilmiş funktörler"
source: content/A10-homological-algebra/13-total-derived-functors/index.md
source_hash: "244ed08b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:tdrf-opening içindeki matris cebirlerinin modülleri, hatta global boyutları bile farklıdır. Türetilmiş kategorileri aynı olabilir mi?

::: figure fig:tdrf-opening {fig=a10-tdrf-opening width=0.95}
İki cebir ve ayrışmaz modülleri. Solda: altı ayrışmaz modülüyle, iki oktan oluşan bir sıra. Sağda: okların bileşkesinin $0$ olduğu bağıntısıyla aynı sıra. Üç köşenin hepsinde yaşayan modül kaybolmuştur.
:::

Bu soruyu türetilmiş kategoriler arasındaki bir funktör yanıtlar. Böyle funktörler $R^iF(A)$ gruplarından fazlasını yapar: bileşkeleri alınabilir, eşlenikleri vardır ve bazıları, modüllerin hiçbir denkliğinin bulunmadığı yerde denkliktir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbf{R}F$'nin evrensel özelliğini ifade etmek ve $\mathbf{R}F(A)$'yı tek bir iyi çözülümden hesaplamak;
- $\mathbf{R}(GF)$'nin ne zaman $\mathbf{R}G \circ \mathbf{R}F$ olduğuna karar vermek ve bundan bir spektral dizi elde etmek;
- $\mathbf{R}\operatorname{Hom}$ ve türetilmiş tensör çarpımı ile hesap yapmak ve bunların eşlenikliğini işaretiyle kullanmak;
- mükemmel bir kompleksin dualini almak ve halkayı değiştirmek;
- Leray dizisini tek bir izomorfizma olarak yazmak;
- bir eğme modülünü test etmek ve modüllerin, onun denkliği altındaki görüntülerini bulmak;
- türetilmiş bir kategorinin neyi unuttuğunu açıklamak.

## Ön koşullar

Bölüm 12'yi bilmeniz gerekir: çatıları, K-injektif ve K-projektif kompleksleri ve mükemmel kompleksleri. Bölüm 11'den üçgenlenmiş funktörleri, eşleniklerini ve Verdier bölümünü kullanırız. Kısım 13.3 tam çiftleri (@thm:spsq-derived-couple), Kısım 13.6 ise çemberin kohomolojisini (@prop:drvf-circle) kullanır.

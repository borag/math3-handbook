---
title: "Üstel dönüşüm"
source: content/G12-lie-groups/02-exponential-map/index.md
source_hash: "95090103"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir odada üç ekseni sabitleyin. Bir kutuyu $y$ ekseni çevresinde $90^\circ$, sonra $x$ ekseni çevresinde $90^\circ$ döndürün. Tek bir dönme aynı sonucu verir: $(1, 1, 1)$ yönündeki eksen çevresinde $120^\circ$'lik bir dönme (@fig:gexp-opening). Lie cebirinde iki dönme vektörünün toplamının uzunluğu $127.28^\circ$, yönü $(1, 1, 0)$'dır. Demek ki üstel dönüşüm toplamları çarpımlara çevirmez. Bu bölüm çarpımın vektörünü bulur. Bu vektör bir serinin toplamıdır ve serinin her terimi parantezlerden oluşur.

::: figure fig:gexp-opening {fig=g12-gexp-opening width=1.0}
(a) $90^\circ$'lik iki dönmenin $\mathbf{a}$ ve $\mathbf{b}$ dönme vektörleri, bunların toplamı ve çarpımın vektörü. (b) Çarpım $\mathbf{e}_1$'i $\mathbf{e}_2$'ye, $\mathbf{e}_2$'yi $\mathbf{e}_3$'e ve $\mathbf{e}_3$'ü $\mathbf{e}_1$'e gönderir, dolayısıyla $(1, 1, 1)$ çevresinde $120^\circ$'lik dönmedir.
:::

Kısım 2.1 iki dönmeyi hesaplar. Kısım 2.2, bütün parantezlerin sıfır olduğu değişmeli grupları ele alır. Kısım 2.3, $\exp$'in her noktadaki türevini bulur. Kısım 2.4 bunu integralleyip Baker, Campbell ve Hausdorff'un formülünü bir integral olarak ve Dynkin serisi olarak ispatlar.

Kısım 2.5, formülü kullanarak her Lie grubuna analitik koordinatlar verir. Kısım 2.6, Lie gruplarının sürekli bir homomorfizmasının pürüzsüz olduğunu ispatlar. Kısım 2.7, bir Lie grubunun küçük alt grupları olmadığını gösterir ve Gleason ile Yamabe'nin yerel kompakt gruplar hakkındaki teoremini ifade eder. Kısım 2.8 seriyi derece derece hesaplar ve iki ayırma yönteminin hatasını ölçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{R}^n$'nin ayrık alt gruplarını ve bağlantılı değişmeli Lie gruplarını bulmak;
- $\exp X(t)$'nin türevini almak ve $\exp$'in yerel difeomorfizma olmadığı noktaları bulmak;
- $\log(\exp X \exp Y)$'nin ilk terimlerini bir yakınsaklık koşuluyla, nilpotent bir Lie cebiri için de sonlu toplamı yazmak;
- birinci ve ikinci tür koordinatları kullanmak;
- yalnızca sürekli ya da Borel ölçülebilir olduğu bilinen bir homomorfizmanın pürüzsüz olduğunu ispatlamak;
- Hilbert'in beşinci probleminin ne sorduğunu ve cevabın ne söylediğini açıklamak;
- seriyi ve $\exp$'in türevini, hata için bir sınırla, bir programla hesaplamak.

## Ön koşullar

Bölüm 1: $\operatorname{Ad}$ ve $\operatorname{ad}$ dönüşümleri (@def:gliea-adjoint, @thm:gliea-ad), yarı direkt çarpımlar (@def:gliea-semidirect) ve Heisenberg grubu (@eq:gliea-heisenberg). G4, Bölüm 12: tek parametreli alt gruplar, $0$'ın yakınında üstel dönüşüm ve dönme grupları. A1'den [[matrix-exponential|matris üsteli]] ve özdeğerler. A2'den normal matrisler için spektral teorem. N1'den kuvvet serileri. Borel ölçülebilir homomorfizmalar hakkındaki alıştırma, N6'dan $\mathbb{R}$ üzerindeki [[lebesgue-measure|Lebesgue ölçüsünü]] kullanır.

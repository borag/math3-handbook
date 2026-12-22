---
title: "Simetri ve Noether teoremi"
source: content/C8-classical-mechanics/05-symmetry-noether/index.md
source_hash: "985e72b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir nokta, bütün alanı $z$ ekseni boyunca kaydırdığınızda değişmeyen bir kuvvet alanında hareket ediyor. O zaman $mz'$, yani momentumun $z$ kısmı, her harekette değerini korur. Alan $z$ ekseni etrafındaki dönmeler altında değişmiyorsa bu eksene göre açısal momentum sabittir. @fig:symn-opening ikisini de gösterir.

::: figure fig:symn-opening {fig=c8-symn-opening width=1.0}
(a) Potansiyel enerjisi yalnızca $x$'e bağlı olan, düzey çizgileriyle çizilmiş bir alan. $z$ boyunca kaydırmalar altında değişmez ve $mz'$ hareketin her noktasında aynıdır. (b) Orijin etrafındaki dönmeler altında değişmeyen bir alan. Burada $M$ açısal momentumu sabittir. Noktalar başlangıçlardır.
:::

Bölüm 1 böyle yasaları teker teker, her birini kendi hesabıyla ispatladı. Bu bölümde hepsi için tek bir teorem vardır. Emmy Noether onu 1918'de yayımladı. Konfigürasyon uzayının dönüşümlerinden oluşan tek parametreli bir grup Lagranjiyeni koruyorsa, $TQ$ üzerindeki belli bir fonksiyon her hareket boyunca sabittir. Teorem onun için bir formül verir. Daha büyük bir grup için sabitler tek bir dönüşümde, momentum dönüşümünde birleşir.

Bir hareket sabiti, bir hesabın kontrolünden fazlasıdır. Bir serbestlik derecesini kaldırır. Küresel sarkacın iki koordinatı vardır ve simetrisini kullandıktan sonra bu, bir doğru üzerinde bir problemdir. Bölüm yöntemin sınırlarını da gösterir. Denklemlerin bazı simetrileri sabitlerin yerine ölçekleme yasaları verir. Uzayın hiçbir simetrisi de Runge-Lenz vektörünü vermez.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Lagranjiyenin döngüsel koordinatlarını bulmak ve birini döngüsel yapan koordinatlar seçmek;
- $Q$'nun bir dönüşümünü $TQ$'ya yükseltmek ve onun Lagranjiyen bir sistemin simetrisi olup olmadığına karar vermek;
- Noether teoremini ifade edip ispatlamak ve verilen bir simetrinin integralini hesaplamak;
- bir grup etkisinin momentum dönüşümünü hesaplamak ve bunun dönmeler grubu için neden açısal momentum olduğunu açıklamak;
- $N$ noktanın on integralini sıralamak ve her birini hangi varsayımın verdiğini söylemek;
- enerjiyi zaman kaydırmalarının integrali olarak görmek;
- bir sistemi, bir döngüsel koordinatla, Routh fonksiyonunu kullanarak indirgemek;
- periyotların bir yörüngenin büyüklüğüyle nasıl ölçeklendiğini bulmak ve virial teoremini kullanmak.

## Ön koşullar

G4'ten [[tangent-bundle|teğet demet]] (@def:tgt-tangent-bundle), zincir kuralı (@thm:tgt-chain-rule), akışlar (@thm:vff-integral-curves) ve Bölüm 12 gerekir: [[smooth-group-action|pürüzsüz etkiler]] (@def:lgp-smooth-action), tek parametreli alt gruplar (@def:lgp-one-parameter-subgroup), üstel dönüşüm (@thm:lgp-exponential) ve $SO(3)$'ün cebiri (@prop:lgp-so3-cross). N4'ten [[first-integral|ilk integraller]] (@def:exu-first-integral) ve Runge-Kutta yöntemi (@alg:foe-rk4) gerekir. Bu ciltten, Bölüm 1'in momentumu, açısal momentumu ve Kepler problemi, ayrıca Bölüm 2 gerekir: Lagranjiyen sistemler (@def:lagm-lagrangian-system), enerji fonksiyonu (@def:lagm-energy-function) ve dönen çerçeveler (@prop:lagm-rotating-frame). Bu bölümü Bölüm 3'ten önce ya da sonra okuyabilirsiniz.

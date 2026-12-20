---
title: "Global düzlem eğrileri: dönme indeksi, izoperimetrik eşitsizlik ve dört tepe noktası teoremi"
source: content/G3-curves-and-surfaces/02-global-plane-curves/index.md
source_hash: "ead557b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:gpc-opening içindeki üç kapalı eğri bir elips, bir sekiz şekli ve iç halkalı bir limaçondur. Her birinin çevresinde bir kez dolaşın ve teğetin doğrultusunu izleyin. Elipste teğet bir kez döner, sekiz şeklinde önce sola sonra aynı miktarda sağa döner, limaçonda ise iki kez döner. Dönme sayısı eğrinin dönme indeksidir. Bu bir tam sayıdır, eğri regüler kapalı eğriler üzerinden deforme edilirken değişmez ve basit bir kapalı eğri için $\pm 1$'dir.

::: figure fig:gpc-opening {fig=g3-gpc-opening width=1.0}
Bir elips, bir sekiz şekli ve $r = \frac12 + \cos t$ limaçonu. Her birinde birkaç noktada birim teğet gösterilmiştir. Her eğrinin altında aynı teğetler tek bir noktadan başlar, uzunlukları eğri boyunca büyür ve açık renkli bir sarmal bütün teğetlerin uçlarını birleştirir. Teğet elipste bir kez, sekiz şeklinde toplamda hiç, limaçonda ise iki kez döner.
:::

Bölüm 1 bir eğriye tek bir noktanın yakınında baktı. Bu bölüm kapalı bir düzlem eğrisine bir bütün olarak bakar. Bir düzlem eğrisinin işaretli eğriliği vardır ve bunun kapalı eğri üzerindeki integrali teğetin dönme sayısını verir. Bununla Hopf'un dönen teğetler teoremini ve eğriliğin işaretine dayanan bir dışbükeylik ölçütünü ispatlarız. Sonra uzay eğrilerinin toplam eğriliği için Fenchel sınırı, izoperimetrik eşitsizlik ve dört tepe noktası teoremi gelir. Son kısım, örneklenmiş noktalardan dönme indekslerini ve izoperimetrik oranları hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir düzlem eğrisinin işaretli eğriliğini herhangi bir parametrede hesaplamak ve bir eğriyi işaretli eğriliğinden yeniden kurmak;
- bir eğri boyunca sürekli bir birim vektör alanının sürekli bir açı fonksiyonu olduğunu ispatlamak;
- bir kapalı eğrinin dönme indeksini tanımlamak ve hesaplamak, ayrıca bunun bir tam sayı olduğunu ispatlamak;
- dönen teğetler teoremini kesen dönüşümüyle, köşeli eğriler için de ispatlamak;
- basit bir kapalı eğrinin ancak ve ancak işaretli eğriliği işaret değiştirmiyorsa dışbükey olduğunu ve kapalı bir uzay eğrisinin toplam eğriliğinin en az $2\pi$ olduğunu ispatlamak;
- $L^2 \ge 4\pi A$ izoperimetrik eşitsizliğini ispatlamak ve eşitlik durumundaki eğrileri bulmak;
- ovaller için dört tepe noktası teoremini ispatlamak;
- örneklenmiş noktalardan dönme indekslerini, alanları ve izoperimetrik oranları hesaplamak ve hesabın ne zaman başarısız olduğunu söylemek.

## Ön koşullar

Bölüm 1'den bir eğrinin [[curvature|eğriliğini]] ve herhangi bir parametredeki formülünü (@eq:scv-kappa-tau-any), rijit hareketleri (@def:scv-rigid-motion) ve bir eğrinin eğriliğinden yeniden kurulmasını bilmeniz gerekir. N2'den [[regular-curve|regüler eğrileri]], [[arc-length|yay uzunluğunu]] ve [[unit-speed|birim hızlı]] eğrileri, bir düzlem eğrisinin işaretli eğriliğini (@eq:cur-signed-curvature) bilmeniz gerekir. Ayrıca [[closed-curve|kapalı eğrileri]] ve [[simple-closed-curve|basit kapalı eğrileri]], [[winding-number|dolanım sayısını]] (@thm:winding-integer), [[jordan-curve-theorem|Jordan eğri teoremini]] (@thm:jordan-curve), [[greens-theorem|Green teoremini]] ve alanın eğrisel integral olarak ifadesini (@prop:area-line-integral), ayrıca [[convex-set|dışbükey kümeleri]] bilmeniz gerekir. N1'den ara değer teoremini (@thm:intermediate-value) ve [[uniform-continuity|düzgün sürekliliği]] bilmeniz gerekir. A1'den [[orthogonal-matrix|ortogonal matrisleri]] bilmeniz gerekir.

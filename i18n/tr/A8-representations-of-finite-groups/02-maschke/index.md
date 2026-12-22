---
title: "Maschke teoremi"
source: content/A8-representations-of-finite-groups/02-maschke/index.md
source_hash: "9a60127a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^2$'nin $s(x, y) = (y, x)$ yer değiştirme dönüşümü $y = x$ köşegen doğrusunu korur, $y = -x$ doğrusunu da korur. Demek ki düzlem, bu dönüşümün koruduğu iki doğruya ayrılır. @sec:rgal-small kısmındaki, $\mathbb{F}_2$ üzerindeki $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ kayması ise $e_1$'in gerdiği doğruyu korur, öteki iki doğruyu yerinden oynatır (@fig:msk-opening). İkisi de mertebesi $2$ olan $C_2$ grubunun bir düzlem üzerindeki temsilidir. Neden birincisi iki doğruya ayrılırken ikincisi ayrılmaz?

::: figure fig:msk-opening {fig=a8-msk-opening width=0.95}
Solda: $A$ kaymasının $\mathbb{F}_2^2$'nin dört noktası üzerindeki etkisi. $\{00, 10\}$ doğrusunu korur, $\{00, 01\}$ ve $\{00, 11\}$ doğrularının yerlerini değiştirir; dolayısıyla değişmez doğrunun değişmez tümleyeni yoktur. Sağda: $\mathbb{R}^2$'nin $s$ yer değiştirme dönüşümü $y = x$ ve $y = -x$ doğrularını korur. $\bar{\pi}v$ noktası, $v$ ile $sv$'nin orta noktasıdır ve köşegenin üzerindedir.
:::

Bu bölüm Maschke teoremiyle yanıt verir. $k$'nin karakteristiği $|G|$'yi bölmüyorsa her alt temsilin değişmez bir tümleyeni vardır ve her temsil indirgenemez temsillerin direkt toplamıdır. İspat, alt temsil üzerine herhangi bir izdüşüm alır ve onun grup üzerinden ortalamasını alır. Aynı ortalama, grubun sabit bıraktığı vektörleri verir. $\mathbb{C}$ üzerinde ise grubun koruduğu bir iç çarpım verir, böylece her temsil üniter olur. Sonra bir temsili izotipik bileşenlerine ayıracağız, düzenli temsilin her indirgenemez temsili derecesi kadar kez içerdiğini göstereceğiz ve yanıtların cisimle nasıl değiştiğini göreceğiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- değişmez bir tümleyen bulmak için bir izdüşümün sonlu bir grup üzerinden ortalamasını almak ve karakteristik $|G|$'yi böldüğünde bunun neden işe yaramadığını söylemek;
- Maschke teoremini ve karşıtını ispatlamak ve $k[G]$'nin yarı basit bir halka olduğunu sonuç olarak çıkarmak;
- $\dim V^G$'yi, ortalama alma elemanıyla, izlerden hesaplamak;
- değişmez bir iç çarpım kurmak, bir temsili üniter yapmak ve her $\rho(g)$'nin $\mathbb{C}$ üzerinde köşegenleştirilebilir olduğunu ispatlamak;
- izotipik bileşenleri bulmak ve katlılıkları, örgüleyen dönüşümlerin uzaylarının boyutları olarak bulmak;
- $\mathbb{C}[G]$'nin her indirgenemez $W$ temsilini tam olarak $\dim W$ kez içerdiğini göstermek ve $C_n$ ile $S_3$'ün Fourier dönüşümünü yazmak;
- $k[S_3]$'ün hangi cisimler için yarı basit olduğunu söylemek.

## Ön koşullar

Bölüm 1'den [[subrepresentation|alt temsiller]], [[intertwining-map|örgüleyen dönüşümler]], [[invariant-vectors|değişmez vektörler]] ve [[regular-representation|düzenli temsil]], temsiller ile modüller arasındaki sözlükle birlikte gerekir. A6'dan [[semisimple-module|yarı basit modüller]], [[isotypic-component|izotipik bileşenler]] ve [[schur-lemma|Schur lemması]] (Bölüm 10) ile grup cebirleri için [[artin-wedderburn-theorem|Artin-Wedderburn teoremi]] (Bölüm 11) gerekir. A2'den [[hermitian-inner-product|Hermitsel iç çarpımlar]], [[unitary-operator|üniter matrisler]] ve [[discrete-fourier-transform|ayrık Fourier dönüşümü]] (Bölüm 8) ile [[minimal-polynomial|minimal polinom]] (Bölüm 5) gerekir. A3'ten [[burnside-lemma|Burnside lemması]] (Bölüm 4), A4'ten de [[idempotent-element|idempotent elemanlar]] ve [[module-of-operator|bir operatörün modülü]] gerekir.

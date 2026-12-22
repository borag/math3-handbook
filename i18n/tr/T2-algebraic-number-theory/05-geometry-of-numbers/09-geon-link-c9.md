---
title: "Bağlantı: iyi ve kötü tabanlar"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/09-geon-link-c9.md
source_hash: "6828d536"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım C9 Kriptografi'nin okurları içindir. Sonraki bölümler ona bağlı değildir. Minkowski teoremi bir kafesin kısa bir vektörü olduğunu söyler, ama onun nasıl bulunacağını söylemez. Küçük boyutlarda bu kolaydır, büyük boyutlarda ise bir şifre buna dayanabilir.

## Çok boyutta kısa vektörler {#sec:geon-link-lattices link=C9}

$\Lambda$, $\mathbb{R}^n$'de eş hacmi $V$ olan bir kafes olsun. $\lvert x_i \rvert \leq V^{1/n}$ küpünün hacmi $2^nV$'dir, dolayısıyla @cor:geon-compact gereğince $\Lambda$'nın bir $v \neq 0$ vektörünü içerir. Uzunluğu en çok şudur:
$$ \lvert v \rvert \leq \sqrt n \, V^{1/n} . $$ {#eq:geon-short-vector}
İspat hacimleri sayar ve hiçbir adımı $v$'yi hesaplamaz.

Taban verilmişse $v$'ye giden yol tabana bağlıdır. @fig:geon-bases içindeki kafesin, dik açılı bir $(2, 1)$, $(-1, 2)$ tabanı vardır ve orada en kısa vektörler hemen okunabilir. $(3, 4)$, $(4, 7)$ tabanı onları gizler. Her iki taban da aynı kafesi verir, ama biri iyi, öteki kötüdür. Bir $v_1, \dots, v_n$ tabanı için şu sayı
$$ \frac{\lvert v_1 \rvert \cdots \lvert v_n \rvert}{\operatorname{covol}(\Lambda)} \geq 1 $$
bunu ölçer. Ancak ve ancak vektörler birbirine dik ise $1$'dir. Bu örnekteki iki taban için $1$ ve $\sqrt{65} = 8.06\ldots$'dır.

Düzlemde @alg:geon-short algoritmasının adımları her tabanı, oranı en çok $\frac2{\sqrt3}$ olan iyi bir tabana dönüştürür (@exr:geon-good-basis). Bu, iki boyutta Öklid algoritmasıdır ve hızlıdır. Büyük $n$ için hangi vektörün hangisinden çıkarılacağını söyleyen basit tek bir kural artık yoktur. Bilinen yöntemler ya $n$ ile üstel olarak büyüyen bir süre gerektirir ya da uzunluğu, en kısasınınkinin $n$ ile büyüyen bir katı olabilen bir vektör bulur [@miccianciogoldwasser2002].

Kriptografi iki tür taban arasındaki farkı kullanır. Bir kafesi iyi bir tabandan kuran kişi kısa vektörler bilir. Yalnızca kötü bir tabanı gören kişi onları aramak zorundadır. Birkaç yüz olan $n$ için bu aramanın hızlı bir yöntemi bilinmemektedir, bir kuantum bilgisayarı için de bilinmemektedir [@peikert2016]. Sistemlerin güvenliği bu deneyime dayanan bir inançtır, bir teorem değildir.

C9 buradan devam eder. Dual kafesi, birçok kullanım için yeterince iyi olan bir taban için LLL algoritmasını ve şifrelerin dayandığı zor problemleri tanıtır. Bu sistemlerin bazıları $\mathbb{Z}[\zeta_m]$ halkasındaki idealleri kullanır ve o zaman kafesler @thm:geon-covolume teoremindekilerdir.

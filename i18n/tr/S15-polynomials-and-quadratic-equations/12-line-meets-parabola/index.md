---
title: "Bir doğru bir parabolle kesişir: ikinci dereceden denklem içeren sistemler"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/index.md
source_hash: "896a3f84"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir top, 2 m yükseklikte bir elden çıkıyor. Top $y = 2 + x - 0.1x^2$ yolunu izliyor. Burada $x$ yer boyunca uzaklık, $y$ yükseklik ve ikisi de metre cinsinden. Düz bir rampa atıcının ayağından başlıyor ve $y = 0.4x + 0.4$ doğrusu boyunca yükseliyor. Top rampaya nerede çarpar?

Çarpma noktasında top ile rampa, aynı $x$ için aynı yüksekliktedir. Bu yüzden her iki denklemi birlikte sağlayan $x$ ve $y$ sayılarını bulmalıyız:
$$ 2 + x - 0.1x^2 = 0.4x + 0.4. $$
$-10$ ile çarpın ve bütün terimleri bir tarafa toplayın: $x^2 - 6x - 16 = 0$, yani $(x - 8)(x + 2) = 0$. Kökler $8$ ve $-2$'dir. Rampa $x = 0$'da başlıyor, bu yüzden $-2$ kökü rampanın bir noktası değildir. Top rampaya $x = 8$'de, $0.4 \cdot 8 + 0.4 = 3.6$ m yükseklikte çarpar (@fig:sys-opening).

::: figure fig:sys-opening {fig=s15-sys-opening width=0.8}
Topun $y = 2 + x - 0.1x^2$ yolu ve $x \ge 0$ için $y = 0.4x + 0.4$ rampası. İkisi $(8, 3.6)$ noktasında kesişir. Kesikli parçalar iki grafiği de sola doğru sürdürür. Orada ikinci kez, $(-2, -0.4)$ noktasında kesişirler ama bu nokta rampanın üzerinde değildir.
:::

S14'te iki birinci dereceden denklemden oluşan sistemleri çözdünüz. Her denklem bir doğruydu ve çözüm, doğruların kesiştiği noktaydı. Bu bölümde iki denklemden biri ikinci derecedendir. S14'teki yerine koyma yöntemi yine işe yarar ve ikinci dereceden bir denklem verir. Bu denklemin diskriminantı, doğru ile parabolün kaç ortak noktası olduğunu söyler. Tek bir ortak nokta olduğunda doğru parabole değer: bu doğru bir teğettir. Bölüm 11'deki Vieta formülleriyle $x + y = 5$, $xy = 6$ gibi sistemleri de çözeriz.

::: note {for=teachers}
Kısım 1, biri birinci dereceden, biri ikinci dereceden iki denklemli sistemleri yerine koyma yöntemiyle çözer. Kısım 2, bir doğru ile bir parabolün ortak noktalarını diskriminantla sayar. Kısım 3, bir parabolün teğetini, eksene paralel olmayan ve parabolle tek bir ortak noktası olan doğru olarak tanımlar ve eğimini çift katlı kökten bulur. Kısım 4, simetrik sistemleri toplam ve çarpımla çözer. Kısım 5, iki parabolün kesişimini bulur. Bölüm, ciltteki bütün araçları kullanır, bu yüzden aynı zamanda bir tekrardır. Sık yapılan hatalar şunlardır: $x$'i bulup $y$'yi unutmak, $y$'yi yanlış denklemden hesaplamak ve simetrik bir sistemin ikinci çözümü $(y, x)$'i kaybetmek. Teğet, N1'deki türevi hazırlar; burada onu yalnızca cebirle buluruz.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. biri birinci dereceden, biri ikinci dereceden iki denklemli bir sistemi yerine koyma yöntemiyle çözmek ve çözümleri her iki denklemde kontrol etmek;
2. bir doğrunun bir parabolle iki noktada mı, tek bir noktada mı kesiştiğini yoksa hiç kesişmediğini diskriminantla söylemek;
3. bir parabolün verilen bir noktadaki teğetini ve verilen bir noktadan geçen teğetleri bulmak;
4. $x + y$ ve $xy$ cinsinden simetrik sistemleri Vieta formülleriyle çözmek;
5. iki parabolün ve bir doğru ile $x^2 + y^2 = r^2$ çemberinin ortak noktalarını bulmak.

## Başlamadan önce

S14'ten, $m$ eğimli $y = mx + n$ doğrularını ve iki birinci dereceden denklemli bir sistem için yerine koyma yöntemini bilmeniz gerekir (S14, Bölüm 3 ve 7). Bölüm 6'dan sıfır çarpım özelliğini (@thm:zp-zero-product) ve ikinci dereceden bir denklemin en çok iki kökü olduğunu (@prop:zp-at-most-two) bilmeniz gerekir. Bölüm 8'den diskriminantı ve kök sayısını (@thm:qf-discriminant) ve çift katlı kökü (@def:qf-double-root) bilmeniz gerekir. Bölüm 9'dan parabolü (@def:par-parabola) bilmeniz gerekir. Bölüm 11'den toplamı ve çarpımı verilen sayıları (@prop:vieta-converse) bilmeniz gerekir.

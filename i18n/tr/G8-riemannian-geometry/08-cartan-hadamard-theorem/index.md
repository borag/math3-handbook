---
title: "Cartan-Hadamard teoremi"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/index.md
source_hash: "539d8cc8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir eyerin ortasından başlayın ve her yönde $2$ uzunluğu kadar dümdüz yürüyün. Bu yürüyüşlerin uçları, uzunluğu $15.76$ olan kapalı bir eğri oluşturur. Düzlemde aynı yürüyüşler, uzunluğu $4\pi \approx 12.57$ olan bir çember üzerinde biter. @fig:chad-opening ikisini de gösterir. Eğrilik tensörünün işareti $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$'dir, dolayısıyla kürelerde $K > 0$ ve eyerlerde $K < 0$'dır.

::: figure fig:chad-opening {fig=g8-chad-opening width=1.0}
(a) $z = \frac{1}{2}(x^2 - y^2)$ yüzeyi, orijinden çıkan $2$ uzunluğundaki $16$ jeodezikle ve böyle bütün uçların kapalı eğrisiyle. (b) Düzlemde aynı yönler. (a)'daki eğri (b)'deki çemberden uzundur, çünkü $K < 0$ jeodezikleri birbirinden uzaklaştırır.
:::

Bir küre üzerinde bir noktadan çıkan jeodezikler yeniden buluşur ve bu, manifoldun büyüklüğünü ve biçimini sınırlar. Her yerde $K \le 0$ ise, bir noktadan çıkan jeodezikler eğrilik yüzünden hiçbir zaman bir araya gelmez. İkisi buluşuyorsa nedeni yalnızca topoloji olabilir. Cartan ve Hadamard teoremi bunu kesinleştirir: $\exp_p \colon T_pM \to M$ üstel dönüşümü bir örtüdür. Demek ki evrensel örtü, manifold olarak $\mathbb{R}^n$'dir ve topolojinin tamamı temel gruptadır.

Kısım 8.1 ve 8.2 teoremi ispatlar. Kısım 8.3 ve 8.4, $K \le 0$ olan basit bağlantılı manifoldları ele alır: uzaklıkları dışbükeydir ve üçgenleri düzlemdeki üçgenlerden incedir. Bu, kompakt grupların sabit noktalarını (8.5) ve izometrilerin eksenlerini (8.6) verir. Kısım 8.7 grup hakkında bir sonuç çıkarır: $M$ kompakt ve $K < 0$ ise $\pi_1(M)$'nin elemanları yalnızca aynı devirli gruptaysa değişmelidir. Kısım 8.8 sonsuzdaki noktaları ekler, Kısım 8.9 ise üçgenleri ve merkezleri hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $K \le 0$ ise $\exp_p$'nin bir örtü dönüşümü olduğunu ispatlamak;
- verilen bir manifoldun $K \le 0$ olan bir metriği olmadığını ya da $K < 0$ olan bir metriği olmadığını göstermek;
- iki jeodeziğin uzaklığının zamanın dışbükey bir fonksiyonu olduğunu ispatlamak;
- bir üçgeni düzlemdeki bir üçgenle karşılaştırmak ve ikisinin ne zaman eşit olduğunu söylemek;
- kompakt bir izometri grubunun bir sabit noktasını bulmak;
- bir izometrinin eksenini ve iki eksen arasındaki düz şeritleri bulmak;
- bir manifoldun sonsuzdaki noktalarını ışınlarla betimlemek;
- $\mathbb{H}^2$'de üçgenleri çözmek ve sonlu bir kümenin merkezini hata için bir sınırla hesaplamak.

## Ön koşullar

Bu kitabın Bölüm 5'i: $K \le 0$ için Jacobi alanları, $\exp_p$'nin türevi ve hacim yoğunluğu. Bölüm 6: Hopf ve Rinow teoremi, örtü olarak yerel izometriler, [[geodesic-ray|ışınlar]] ve en kısa kapalı jeodezikler. Bölüm 2 ve 4: bir çarpımın koneksiyonu ve eğriliği. Bölüm 3: birinci varyasyon. Bölüm 1: $\mathbb{H}^n$'nin modelleri. G3'ten: bir hiperbolik üçgenin alanı. G5'ten: örtüler, güverte dönüşümleri ve kürelerin ve kapalı manifoldların homolojisi.

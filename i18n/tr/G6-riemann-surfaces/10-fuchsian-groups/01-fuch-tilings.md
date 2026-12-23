---
title: "Diskin döşemeleri"
source: content/G6-riemann-surfaces/10-fuchsian-groups/01-fuch-tilings.md
source_hash: "5beb4b2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 9.6 gereğince cinsi $g \geq 2$ olan her kompakt Riemann yüzeyi, $\mathbb{D}$'nin bir $\Gamma$ otomorfizmalar grubu için $\mathbb{D}/\Gamma$'dır. İspat bir tane bile grup üretmez. Bu kısım grupları resimlerde arar. Diskin tek bir çokgenin kopyalarıyla döşenmesi bir yüzey verir: bir kopyayı tutun ve kenarlarını yapıştırın.

## Bir çokgenin alanı

Diski ve yarı düzlemi @prop:unfm-hyperbolic-metric içindeki metriklerle kullanıyoruz. *Sonsuzdaki noktalar*, birim çemberin noktaları ya da $H$ için $\mathbb{R} \cup \{ \infty \}$'un noktalarıdır. Bir küme, herhangi iki noktası arasındaki jeodezik parçasını içeriyorsa *dışbükeydir*. $n$ köşeli bir *jeodezik çokgen*, sırayla $n$ köşede buluşan $n$ jeodezik kenarla sınırlanan kapalı dışbükey bir kümedir. Bir köşe sonsuzdaki bir nokta olabilir ve o zaman açısı $0$'dır, çünkü iki kenar da orada sınıra diktir. Düz bir kenarın içinde, açısı $\pi$ olan bir köşeye de izin veririz. Bir *jeodezik üçgenin*, aynı jeodezik üzerinde olmayan üç köşesi vardır.

::: proposition prop:fuch-triangle-area (Bir üçgenin alanı) {lean="none: Mathlib has the hyperbolic distance on the upper half-plane but no hyperbolic area and no geodesic triangles"}
Açıları $\alpha$, $\beta$, $\gamma$ olan bir jeodezik üçgenin alanı $\pi - \alpha - \beta - \gamma$'dır. Açısı $0$ olan, sonsuzdaki köşelere izin verilir.
:::

::: proof
Önce bir köşe sonsuzda olsun. $H$'nin bir otomorfizmasıyla onu $\infty$'a taşırız. O zaman öteki iki köşe, merkezi $\mathbb{R}$ üzerinde olan bir yarım çember üzerindedir ve $z \mapsto \lambda z + b$'den sonra bu, birim çemberdir. Üçgen bu çemberin yukarısında, $e^{i(\pi - \alpha)}$ ve $e^{i \beta}$'dan geçen düşey doğruların arasındadır (@fig:fuch-octagon (a)). $e^{i\beta}$'ya giden yarıçap $\mathbb{R}$ ile $\beta$ açısı yapar, dolayısıyla çember düşey doğruyla $\beta$ açısı yapar; $\alpha$ için de aynı biçimde. @prop:unfm-area gereğince alan şudur:
$$ \int_{- \cos \alpha}^{\cos \beta} \int_{\sqrt{1 - x^2}}^\infty \frac{dy \, dx}{y^2} = \int_{- \cos \alpha}^{\cos \beta} \frac{dx}{\sqrt{1 - x^2}} = (\pi - \alpha) - \beta . $$
Şimdi $A$, $B$, $C$, $H$'de olsun. $A$'dan $B$'den geçerek giden kenarı sonsuzdaki $E$ noktasına kadar uzatın ve $\delta$, $BEC$ üçgeninin $C$'deki açısı olsun. O zaman $AEC$'nin açıları $\alpha$, $0$, $\gamma + \delta$'dır, $BEC$'nin açıları ise $\pi - \beta$, $0$, $\delta$'dır. $ABC$ üçgeni bunların farkıdır ve alanı şudur:
$$ (\pi - \alpha - \gamma - \delta) - (\pi - (\pi - \beta) - \delta) = \pi - \alpha - \beta - \gamma . $$
:::

::: corollary cor:fuch-polygon-area (Bir çokgenin alanı) {lean="none: the proof uses the area of a hyperbolic triangle, and Mathlib has no hyperbolic area"}
$n \geq 3$ köşeli ve açıları $\alpha_1, \dots, \alpha_n$ olan bir jeodezik çokgenin alanı $(n - 2) \pi - (\alpha_1 + \dots + \alpha_n)$'dir.
:::

::: proof
Açısı $\pi$ olan bir köşe iki terime de $\pi$ ekler, dolayısıyla onu dışarıda bırakabiliriz. O zaman bir köşeden çizilen köşegenler, dışbükey çokgeni, açıları toplamda çokgenin açılarını veren $n - 2$ üçgene böler.
:::

Düzlemde açıların toplamı her zaman $(n - 2)\pi$'dir ve alan hakkında hiçbir şey söylemez. Burada daha büyük çokgenlerin açıları daha küçüktür.

## Cins 2 için bir sekizgen

Cinsi $2$ olan $M_2$ yüzeyi, kenarları $a b a^{-1} b^{-1} c d c^{-1} d^{-1}$ kelimesiyle yapıştırılmış bir sekizgendir ve sekiz köşenin hepsi tek bir nokta olur (@prop:svk-surfaces). Düz bir sekizgen için bu nokta tekildir. Açıların toplamı $6 \pi$'dir, ama bir yüzeyin bir noktasının çevresinde $2 \pi$'lik yer vardır. Diskte açıları seçebiliriz.

::: example ex:fuch-octagon (Açıları π/4 olan düzgün sekizgen)
Bir $c > 1$ için merkezleri $c \, e^{i k \pi/4}$, $0 \leq k \leq 7$, ve yarıçapı $s = \sqrt{c^2 - 1}$ olan sekiz çemberi alın. Birim çembere diktirler, dolayısıyla jeodeziktirler. Komşu çemberler kesişiyorsa $\mathbb{D}$'nin sekizinin de dışında kalan noktaları düzgün bir sekizgen oluşturur. $v$, iki komşunun $\mathbb{D}$'deki ortak noktası olsun. $v$'ye giden yarıçaplar $\pi - \alpha$ açısı yapar; burada $\alpha$ sekizgenin açısıdır. $v$ ile iki merkezin oluşturduğu üçgenin yarısı şunu verir:
$$ c \sin \frac{\pi}{8} = s \cos \frac{\alpha}{2} . $$
$\alpha = \frac{\pi}{4}$ için $c^2 \sin^2 \frac{\pi}{8} = (c^2 - 1) \cos^2 \frac{\pi}{8}$ buluruz, dolayısıyla $c^2 = \cos^2 \frac{\pi}{8} / \cos \frac{\pi}{4} = \frac{1 + \sqrt{2}}{2}$ ve $c = 1.0987$, $s = 0.4551$'dir. Alan $6 \pi - 8 \cdot \frac{\pi}{4} = 4 \pi = 2 \pi (2 \cdot 2 - 2)$'dir.
:::

::: figure fig:fuch-octagon {fig=g6-fuch-octagon width=1.0}
(a) Bir köşesi $\infty$'da olan ve açıları $\alpha$ ve $\beta$ olan bir üçgen. (b) Açıları $\frac{\pi}{4}$ olan düzgün sekizgen. Aynı harfli kenarlar, oklar birbirine uyacak biçimde yapıştırılır. (c) Sonuç, cinsi $2$ olan bir yüzeydir ve kenarlar, ortak bir noktadan geçen dört ilmek olur.
:::

Sekiz açının toplamı artık $2 \pi$'dir. Aynı harfli iki kenar için $\mathbb{D}$'nin, birinci kenarı okların söylediği gibi ikincisine taşıyan ve sekizgeni onun öteki tarafına koyan yalnız bir otomorfizması vardır. $g_a, g_b, g_c, g_d$ dört otomorfizması bir $\Gamma$ grubu üretir ve sekizgenin $\Gamma$ altındaki görüntülerinin, @fig:fuch-opening içindeki gibi, diski üst üste binmeden doldurmasını bekleriz. Her köşede sekiz sekizgen buluşur. Kısım 10.4 bunu ve $\mathbb{D}/\Gamma$'nın cinsi $2$ olan bir Riemann yüzeyi olduğunu ispatlar. @fig:fuch-octagon (b) yapıştırmayı gösterir.

## Yedigenlerle bir döşeme

Açıları $\frac{2 \pi}{3}$ ise bir köşeye üç yedigen sığar. Böyle bir düzgün yedigen, örnekteki hesap gereğince, $\frac{\pi}{8}$ yerine $\frac{\pi}{7}$ ve $\alpha = \frac{2 \pi}{3}$ ile vardır. Alanı $5 \pi - 7 \cdot \frac{2 \pi}{3} = \frac{\pi}{3}$'tür. @fig:fuch-klein içindeki, bu yedigenlerle yapılan döşemenin adı $\{ 7, 3 \}$'tür. Yirmi dört tanesinin alanı şudur:
$$ 24 \cdot \frac{\pi}{3} = 8 \pi = 2 \pi (2 \cdot 3 - 2) , $$
bu, cinsi $3$ olan bir yüzey için doğru değerdir. Klein kuartiğinin cinsi $3$'tür ve $24$ yedigenden yapıştırılmıştır [@klein1879; @levy1999]. Kısım 10.5 bunlardan cinsi $3$ olan bir yüzey kurar.

::: figure fig:fuch-klein {fig=g6-fuch-klein width=0.75}
Diskin $\{ 7, 3 \}$ döşemesi. Boyalı parça $24$ yedigenden oluşur: ortadaki bir yedigen, ona komşu $7$ yedigen, bir sonraki halkadaki $21$ yedigenden $14$'ü ve ondan sonraki halkadaki $2$ yedigen. Döşemenin her yedigeni, yüzeyin grubuyla boyalı yedigenlerden tam olarak birine taşınabilir.
:::

Demek ki hangi otomorfizma gruplarının döşemelere ait olduğunu, verilen bir grup için bir karonun nasıl bulunacağını ve hangi çokgenlerin karo olduğunu soruyoruz. Bundan sonraki üç kısım bu soruları yanıtlar.

::: check chk:fuch-tilings
1. $H$'de köşeleri $0$, $1$ ve $\infty$ olan üçgenin alanını bulun.
2. $4g$ kenarlı düzgün bir çokgen, cinsi $g \geq 2$ olan ve yalnız bir köşesi bulunan bir yüzeye yapıştırılacaktır. Açıları ve alanı nedir?
3. Neden dört açısı da dik olan bir jeodezik dörtgen yoktur?
:::

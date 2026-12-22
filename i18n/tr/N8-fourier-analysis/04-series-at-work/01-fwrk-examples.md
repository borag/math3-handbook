---
title: "Üç soru"
source: content/N8-fourier-analysis/04-series-at-work/01-fwrk-examples.md
source_hash: "8351094a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölüm, Bölüm 1 ve 2'yi üç eski soruya ve ünlü bir fonksiyona uygular. Her sorunun, şimdi ifade edilen ve sonra ispatlanan kısa bir cevabı vardır.

## Verilen uzunluktaki eğriler

Uzunluğu $L$ olan kapalı bir eğri, alanı $A$ olan bir bölgeyi çevreler. Hangi eğri $A$'yı en büyük yapar? Bir eğriyi $c$ ile ölçeklemek $L$'yi $c$ ile, $A$'yı $c^2$ ile çarpar, dolayısıyla $4\pi A/L^2$ oranı büyüklüğe bağlı değildir. Yarıçapı $r$ olan bir çember için bu oran $4\pi \cdot \pi r^2/(2\pi r)^2 = 1$'dir. Düzgün $n$-gen için $\frac{\pi}{n} \cot \frac{\pi}{n}$'dir; bu, kare için $0.78540$, altıgen için $0.90690$ ve $n = 12$ için $0.97705$'tir. Değerler büyüyerek $1$'e yaklaşır ama onun altında kalır.

Cevap çemberdir: kendisini kesmeyen her kapalı eğri için $4\pi A \le L^2$ olur ve eşitlik yalnızca çember için sağlanır. Buna izoperimetrik eşitsizlik denir. Kısım 4.3 bunu $C^1$ sınıfından eğriler için, Fourier katsayılarının iki toplamını terim terim karşılaştırarak ispatlar.

## Karekök ikinin katları

$n\sqrt2$ sayıları $n = 1, \dots, 5$ için $1.41421$, $2.82843$, $4.24264$, $5.65685$ ve $7.07107$'dir. Yalnızca kesir kısımlarını tutun: $0.41421$, $0.82843$, $0.24264$, $0.65685$, $0.07107$. Bunlar görünür bir düzen olmadan $[0, 1)$ içinde oradan oraya sıçrar. İlk $N$ tanesinden kaçının $[0, \frac12)$ içine düştüğünü sayın. $N = 100$, $1000$ ve $10\,000$ için bulunan sayılar $51$, $501$ ve $5002$'dir; her seferinde yarıya yakındır. @fig:fwrk-weyl içindeki resim kesir kısımlarını genişliği $0.1$ olan on aralığa ayırır.

::: figure fig:fwrk-weyl {fig=n8-fwrk-weyl panels=3 width=1.0}
$n = 1, \dots, N$ için $n\sqrt2$'nin kesir kısımları, genişliği $0.1$ olan on aralıkta; her aralıktaki terim sayısı $N/10$'a bölünmüştür. (a)~$N = 100$: terim sayıları $9$ ile $11$ arasındadır. (b)~$N = 1000$: $99$ ile $101$ arasındadır. (c)~$N = 10\,000$: $998$ ile $1002$ arasındadır.
:::

Bu özelliği taşıyan, yani her aralığın terimlerden hak ettiği payı aldığı bir diziye $1$ modülünde düzgün dağılımlı denir. Kısım 4.4 bunu $e^{2\pi i k x_n}$'lerin ortalamalarıyla test eder; $x_n = n\alpha$ için bunlar geometrik toplamlardır. Aynı test, $2^n$ kuvvetlerinin $\%30.1$'inin neden $1$ rakamıyla başladığını da açıklar.

## Bir halkada ısı

Bölüm 1, ince bir halkanın @eq:fser-heat denklemine, yani $u_t = u_{\theta\theta}$'ya uyan $u(\theta, t)$ sıcaklığıyla başladı. Her $e^{in\theta}$ dalgası kendi $e^{-n^2 t}$ hızıyla söner. Demek ki $f$ olarak başlayan sıcaklık şu olmalıdır:
$$ u(\theta, t) = \sum_{n \in \mathbb{Z}} \hat f(n) e^{-n^2 t} e^{in\theta} . $$ {#eq:fwrk-heat-series}
Bölüm 2'deki gibi $(0, \pi)$ üzerinde $1$'e, $(-\pi, 0)$ üzerinde $-1$'e eşit olan $w$ kare dalgasıyla başlayın. Serisinin terimleri, tek sayı olan $k$'ler için $\frac{4}{\pi k} \sin k\theta$'dır. $k = 1$ dalgası $e^{-t}$ gibi, bir sonraki $e^{-9t}$ gibi söner, dolayısıyla kısa bir süre sonra halkada neredeyse tek bir sinüs dalgası kalır.

## Plan

Kısım 4.2 Wirtinger eşitsizliğini Parseval özdeşliğiyle ispatlar, Kısım 4.3 ondan izoperimetrik eşitsizliği çıkarır. Kısım 4.4, Weyl ölçütünü Fejér teoremiyle ispatlar ve uygular. Kısım 4.5 ve 4.6 ısı denklemini ve çekirdeğini inceler. Kısım 4.7, N3'teki Weierstrass fonksiyonuna döner ve de la Vallée Poussin çekirdeğiyle, bu fonksiyonlardan bazılarının hiçbir noktada türevi olmadığını gösterir. Kısım 4.8, Kısım 4.4'ü Weyl teoreminin N10'da ergodik teoriyle verilen ispatıyla karşılaştırır.

::: check chk:fwrk-examples
1. Eşkenar üçgen, yani $n = 3$ için $\frac{\pi}{n} \cot \frac{\pi}{n}$'yi hesaplayın ve kenardan hesaplanan $4\pi A/L^2$ ile karşılaştırarak kontrol edin.
2. Yukarıda listelenen beş kesir kısmından hangileri $[0, \frac12)$ içindedir?
3. $f(\theta) = \cos\theta$ iken sıcaklığı @eq:fwrk-heat-series ile bulun.
:::

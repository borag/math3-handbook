---
title: "Bir filtre ne yapmalıdır"
source: content/C6-signal-processing/04-filters/01-fltr-opening.md
source_hash: "43b87390"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Görüşmenin kaydında bir saniyede 8000 örnek vardır. $f$ Hz'lik bir tonun frekansı $\omega = \frac{2\pi f}{8000}$'dir, dolayısıyla ses $0.075\pi$'den $0.85\pi$'ye kadar olan aralığı doldurur. Uğultu $0.0125\pi$ ve $0.025\pi$'dedir.

$h = (1, -1)$ fark filtresinin kazancı $0 \le \omega \le \pi$ için $\lvert 1 - e^{-i\omega} \rvert = 2 \sin \frac{\omega}{2}$'dir. Bu; 50 Hz'de $0.039$, 300 Hz'de $0.235$ ve 3400 Hz'de $1.945$'tir. Uğultu zayıftır, ama sesin alçak tonları da öyledir.

Sonlu sayıda katsayısı olan hiçbir filtrenin kazancı bir aralıkta $1$ ve bir sonrakinde $0$ değildir: kazancı süreklidir. Bu yüzden daha azını isteriz.

::: definition def:fltr-specification (Bir alçak geçiren filtrenin belirtimi)
$0 < \omega_p < \omega_s < \pi$ ve $\delta_p, \delta_s > 0$ olsun. Darbe yanıtı gerçek bir $h \in \ell^1$ olan bir filtre, şu geçerliyse bu belirtimi karşılar:
$$ \big\lvert \lvert \hat h(\omega) \rvert - 1 \big\rvert \le \delta_p \ \text{ şunlar için: } 0 \le \omega \le \omega_p , \qquad \lvert \hat h(\omega) \rvert \le \delta_s \ \text{ şunlar için: } \omega_s \le \omega \le \pi . $$ {#eq:fltr-specification}
$[0, \omega_p]$ aralığına **geçirme bandı** (passband), $[\omega_s, \pi]$'ye [durdurma bandı]{.idx}, $(\omega_p, \omega_s)$'ye [geçiş bandı]{.idx} denir. Alçak frekansları geçiren ve yüksek olanları durduran bir filtreye **alçak geçiren filtre** (low-pass filter) denir.
:::

::: lean def:fltr-specification
:::

Gerçek $h$ için kazanç çift fonksiyondur, dolayısıyla $[0, \pi]$ aralığı her şeyi söyler. Geçiş bandında hiçbir şey istemeyiz (@fig:fltr-specification).

Bir [yüksek geçiren filtre]{.idx}nin geçirme bandı $\pi$ ucunda, durdurma bandı $0$'dadır. Bir [bant geçiren filtre]{.idx}nin iki durdurma bandı arasında bir geçirme bandı vardır. Telefon için filtre, durdurma bandı $[0, 0.025\pi]$ ve geçirme bandı $[0.075\pi, \pi]$ olan bir yüksek geçiren filtredir. Geçiş bandının genişliği $0.05\pi$'dir.

Durdurma bandındaki hatalar genellikle desibel cinsinden verilir. Bir filtrenin [zayıflama]{.idx}sı, olabilecek en küçük $\delta_s$ için $-20 \log_{10} \delta_s$'dir. 40 dB'lik bir zayıflama, $100$'lük bir çarpandır.

Bir tasarım iki bandı aynı biçimde ele aldığında, $\delta$ iki hatanın büyüğü olmak üzere, $-20 \log_{10} \delta$'ya zayıflama deriz.

::: example ex:fltr-average (Tek bir belirtime karşı üç ortalama)
Geçirme bandı $\omega_p = 0.1\pi$'de bitsin ve durdurma bandı $\omega_s = 0.6\pi$'de başlasın. Üç komşunun ortalamasının kazancı $\frac13 \lvert 1 + 2 \cos \omega \rvert$'dir. Geçirme bandında en büyük hatası $\frac23 (1 - \cos 0.1\pi) = 0.033$'tür. Durdurma bandında kazanç $0.6\pi$'de $0.127$, $\frac{2\pi}{3}$'te $0$ ve $\pi$'de $\frac13$'tür. Demek ki $\delta_s = \frac13$'tür; bu, yalnızca $9.5$ dB'lik bir zayıflamadır.

$\frac14, \frac12, \frac14$ ağırlıklarının kazancı $\cos^2 \frac{\omega}{2}$'dir. Hata geçirme bandında $0.024$, durdurma bandında ise, başlangıcı olan $0.6\pi$'de, $0.345$'tir. Şimdi önce üçlü ortalamayı, sonra bu ağırlıkları uygulayın. Kazançlar çarpılır ve beş katsayı, $\frac{1}{12} (1, 3, 4, 3, 1)$, $\delta_p = 0.056$ ve $\delta_s = 0.044$ verir; bu, $27$ dB'dir.
:::

Verilen bir katsayı sayısı için hatalar ne kadar küçük olabilir? Hiç hatası olmayan filtreyle başlıyoruz.

::: check chk:fltr-opening
1. Bir kayıtta bir saniyede 44 100 örnek vardır. 1000 Hz'lik bir tona hangi $\omega$ frekansı karşılık gelir?
2. 200 Hz'lik bir ton, telefon filtresinin geçiş bandındadır. Belirtim onun hakkında ne söyler?
3. Bir filtre $\delta_s = 0.01$ olan bir belirtimi karşılıyor. Onu iki kez uyguluyorsunuz. Hangi zayıflamayı elde edersiniz ve $\delta_p$'ye ne olur?
:::

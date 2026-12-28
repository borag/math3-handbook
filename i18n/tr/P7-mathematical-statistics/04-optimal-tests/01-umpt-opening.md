---
title: İki makine ve arızaları
source: content/P7-mathematical-statistics/04-optimal-tests/01-umpt-opening.md
source_hash: "d82a1ae7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aynı türden iki makine aynı süre boyunca çalışıyor. Birincisi $10$, ikincisi $22$ kez arızalanıyor. Birinci makine daha mı iyi, yoksa bu rastlantı mı?

$X$ ve $Y$ arıza sayıları, ortalamaları $\lambda_1$ ve $\lambda_2$ olan bağımsız [[poisson-distribution|Poisson]] değişkenleri olsun. Toplam $X + Y = 32$'dir. @ex:smod-two-poisson gereğince toplam $n$ verildiğinde $X$'in dağılımı, $n$ denemeli ve $p = \frac{\lambda_1}{\lambda_1 + \lambda_2}$ olasılıklı binom dağılımıdır. Makineler eşit derecede iyiyse, ortak ortalama ne olursa olsun $p = \frac12$'dir. Demek ki @fig:umpt-two-machines içindeki dolu sütunların toplamını hesaplayabiliriz:
$$ P(X \le 10 \mid X + Y = 32) = \sum_{j = 0}^{10} \binom{32}{j} 2^{-32} = 0.0251 . $$ {#eq:umpt-opening-tail}
Bu, birinci makinenin daha iyi olduğu alternatifi karşısındaki p-değeridir. Makinelerin farklı olduğu alternatifi karşısında onu iki katına çıkarır ve $0.0501$ elde ederiz.

Bu hesap dört soruyu açık bırakır.

- $32$ toplamı deneyden önce sabitlenmiş gibi hesapladık. Başka bir test, örneğin $X - Y$ ile yapılan bir test, veriyi daha iyi kullanır mı?
- $11$ değerini eklediğimizde ret olasılığı $0.0251$'den $0.0551$'e sıçrar. Düzey $0.05$ olmak zorundaysa ne yaparız?
- İki yön karşısında bir kuyruğu iki katına çıkardık. Neden? @prop:hyt-no-two-sided-ump gereğince hiçbir test iki yön karşısında birden en iyi değildir. Daha zayıf bir anlamda en iyi olan bir test var mıdır?
- Soru “farklılar mı” değil de “neredeyse eşitler mi” ise ne olur?

Birinci sorunun cevabı, hiçbir şeyin kaybedilmediğidir. Yansız denen türden bütün testler arasında, toplam verilmişken yapılan test, kesim noktasında bir çekilişle, alternatifteki her $(\lambda_1, \lambda_2)$ çifti için en iyisidir. Bu, bölümün ana teoremi olan @thm:umpt-umpu-nuisance sonucudur. Teorem t testini ve iki oranın karşılaştırılmasını da kapsar.

## Bildiklerimiz

Ayrık $\Theta_0$ ve $\Theta_1$ parametre kümeleri için $H_0 : \theta \in \Theta_0$ hipotezini $H_1 : \theta \in \Theta_1$ karşısında test ediyoruz. Bir test, örnek uzaydan $[0, 1]$'e giden ölçülebilir bir $\phi$ fonksiyonudur: $x$ verisi için $H_0$'ı $\phi(x)$ olasılıkla reddederiz (@def:hyt-randomized). Testin [[power-function|güç fonksiyonu]] $\beta(\theta) = E_\theta \phi(X)$'tir. Bütün $\theta \in \Theta_0$ için $\beta(\theta) \le \alpha$ ise testin *düzeyi* $\alpha$'dır. Bir [[uniformly-most-powerful-test|düzgün en güçlü]] testin, kısaca bir UMP testin, bu düzeydeki bütün testler arasında her $\theta \in \Theta_1$ noktasında gücü en büyüktür.

P2, UMP testleri iki durumda buldu. İki dağılım arasında Neyman ve Pearson'ın testi, yoğunlukların oranının büyük olduğu yerde reddeder (@thm:hyt-neyman-pearson). [[monotone-likelihood-ratio|Monoton olabilirlik oranlı]] bir ailede tek yönlü test UMP'dir (@thm:hyt-karlin-rubin). İki durumda da bir testin tek bir koşulu sağlaması gerekir. Sıradaki kısım birkaç koşulu birden ele alır.

::: check chk:umpt-opening
1. Metindeki $0.0251$ ve $0.0551$ sayılarından, eşit derecede iyi makineler için $P(X = 11 \mid X + Y = 32)$ olasılığını hesaplayın.
2. İkinci makine birincinin iki katı süre çalıştı. Eşit derecede iyi makinelere hangi $p$ değeri karşılık gelir?
3. “Birinci makine daha mı iyi?” sorusunu iki p-değerinden hangisi cevaplar? Bu sorunun ne zaman seçilmesi gerekir?
:::

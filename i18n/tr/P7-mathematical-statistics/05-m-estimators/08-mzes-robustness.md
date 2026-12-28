---
title: Dayanıklılık
source: content/P7-mathematical-statistics/05-m-estimators/08-mzes-robustness.md
source_hash: "1d518f54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birkaç yanlış değer bir kestirimi ne kadar değiştirebilir? Bundan sonra $\theta$ tek bir gerçek sayıdır ve $k$, Huber kestiricisinin sabitidir.

## Bir değerin etkisi

$T$, dağılımlardan sayılara bir dönüşüm olsun. Örneğin $T(P)$, $P$'nin ortancasıdır. Kestirim $T(P_n)$'dir. $T$'nin $P$'deki **etki fonksiyonu** (influence function), var olduğu yerde, şu türevdir:
$$ \operatorname{IF}(x) = \lim_{t \downarrow 0} \frac{T((1 - t) P + t \delta_x) - T(P)}{t} , $$ {#eq:mzes-influence}
burada $\delta_x$, bütün kütlesi $x$'te olan dağılımdır. Mutlak değerinin en büyüğüne, yani $\sup_x \lvert \operatorname{IF}(x) \rvert$'e, **büyük hata duyarlılığı** (gross error sensitivity) denir. Bu eğriyi Frank Hampel ortaya koydu [@hampel1974].

$T(P)$, $P \psi_\theta$'nın bir $\theta_0$ sıfırı olsun. $(1 - t) P \psi_\theta + t \psi_\theta(x)$'in $\theta(t)$ sıfırını arıyoruz. $P \psi_\theta$ ve $\psi_\theta(x)$, $\theta_0$ yakınında $\theta$'ya göre sürekli türevlenebilirse ve $V \ne 0$ ise, kapalı fonksiyon teoremi (@thm:implicit-function), $-V \theta'(0) + \psi_{\theta_0}(x) = 0$ olan türevlenebilir bir $\theta(t)$ verir. Demek ki $\operatorname{IF}(x) = V^{-1} \psi_{\theta_0}(x)$'tir. Bu, @eq:mzes-linear içindeki fonksiyondur. Bu yüzden Kısım 5.4'teki kestiriciler için limit dağılımının varyansı $P \operatorname{IF}^2$'dir. Aşağıdaki tabloya göre bu, standart normal dağılımda ortanca ve Huber kestiricisi için de geçerlidir. Genel bir $T$ dönüşümü için etki fonksiyonu bir limit dağılımını ispatlamaz.

::: example ex:mzes-influence (Standart normal dağılımda beş etki fonksiyonu)
$z = 0.6745$, $N(0, 1)$'in üst çeyreği olsun. @fig:mzes-influence beş fonksiyonu gösterir.

| Kestirici | $\operatorname{IF}(x)$ | Duyarlılık |
| --- | --- | --- |
| ortalama | $x$ | $\infty$ |
| ortanca | $\operatorname{sgn}(x) / (2 \varphi_0(0))$ | $1.253$ |
| kırpılmış ortalama, $\alpha = \frac14$ | $2 \max(-z, \min(z, x))$ | $1.349$ |
| Huber, $k = 1.345$ | $\max(-k, \min(k, x)) / (2 \Phi(k) - 1)$ | $1.637$ |
| MAD | $\operatorname{sgn}(\lvert x \rvert - z) / (4 \varphi_0(z))$ | $0.787$ |

Ortanca ve $x > 0$ için yeni ortanca $(1 - t) \Phi(\theta) = \frac12$ denklemini çözer, dolayısıyla $\theta \approx \frac{t}{2 \varphi_0(0)}$'dır. Kırpılmış ortalamanın etkisi dışarıda $0$ değildir, sabit bir değerde kesilmiştir, çünkü uzak bir değer kesme yerini kaydırır.
:::

::: figure fig:mzes-influence {fig=p7-mzes-influence width=0.95 panels=2}
$N(0, 1)$'de etki fonksiyonları. (a) Merkezin dört kestiricisi: ortalama (bütün yüksekliklerden geçen ince doğru), ortanca (basamak), her iki yandan dörtte biri kırpılmış ortalama (kesikli) ve $k = 1.345$ ile Huber kestiricisi (kalın). (b) Ölçeğin bir kestiricisi olan MAD.
:::

## Yanlış verilerin payı

$n$ verinin $m$ tanesinin yerine keyfî sayılar koyun. $m$, kestirimin bu durumda tanımsız ya da mutlak değerce istediğimiz kadar büyük olabildiği en küçük sayı olsun. Kestirimin bu veriler için kırılma noktası $\frac mn$'dir. Hampel bu sayıyı dağılımlar için inceledi [@hampel1971]. Huber'in kestirimi burada, sabit bir $c > 0$ kesme değeri için ya da $c = 1.4826 \, k \operatorname{MAD}$ için, $\sum_i \max(-c, \min(c, x_i - \theta))$'nın bütün sıfırlarının oluşturduğu aralığın merkezidir. MAD $0$ ise ortancayı alırız.

::: proposition prop:mzes-breakdown (Kırılma noktaları) {lean="none: Mathlib has the median of a law, but no breakdown points"}
Her $n$ veri için kırılma noktaları şöyledir:

1. ortalama: $\frac1n$; ortanca: $\lceil \frac n2 \rceil / n$; @def:desc-trimmed-mean tanımındaki kırpılmış ortalama: $g = \lfloor \alpha n \rfloor$ olmak üzere $(g + 1)/n$;
2. $n \ge 2$ için MAD: $\lceil \frac n2 \rceil / n$. Veriler birbirinden farklıysa, MAD'yi $0$ yapabilen en küçük değiştirilmiş değer sayısı $\lfloor \frac n2 \rfloor$'dir;
3. Huber'in kestirimi, sabit bir kesme değeriyle ya da MAD ile: $\lceil \frac n2 \rceil / n$.
:::

::: proof
$a$, $\lvert x_i \rvert$'lerin en büyüğü olsun. Değiştirilmiş değerlere kötü, ötekilere iyi diyelim.

*Madde 1.* Bir kötü değer ortalamayı sınırsız olarak kaydırır. $g$ değer kötüyse, kırpmadan sonra kalan her değer iki iyi değerin arasındadır, dolayısıyla kırpılmış ortalama $[-a, a]$'dadır. $g + 1$ değer $t$'ye eşitse bunların en az biri kalır ve kırpılmış ortalama $t$ ile birlikte büyür. Aynı biçimde, $\frac n2$'den az değer kötüyse ortanca $[-a, a]$'dadır. $\lceil \frac n2 \rceil$ tane $t$ değeriyle ortanca, $t \ge a$ için en az $\frac12 (t - a)$'dır.

*Madde 2.* $\frac n2$'den az kötü değerle ortanca $[-a, a]$'dadır ve ona olan uzaklıkların yarıdan fazlası en çok $2a$'dır. Demek ki MAD en çok $2a$'dır. Şimdi $\lceil \frac n2 \rceil$ değer, büyük bir $t$ için $t, 2t, 3t, \ldots$ olsun. Çift sayı olan $n$ için ortanca en çok $\frac12 (t + a)$ ve en az $\frac12 (t - a)$'dır ve bütün uzaklıklar en az $\frac12 (t - a) - a$'dır. Tek sayı olan $n$ için ortanca $t$'dir ve biri dışında bütün uzaklıklar en az $t - a$'dır. İki durumda da MAD, $t$ ile birlikte büyür. MAD ancak ve ancak değerlerin $\frac n2$'den fazlası ortancaya eşitse $0$'dır. Birbirinden farklı verilerle bu, bir iyi değer ve onun $\lfloor \frac n2 \rfloor$ kopyasını gerektirir.

*Madde 3.* $m < \frac n2$ değer kötü olsun. 2. madde gereğince MAD en çok $2a$'dır, bu yüzden $c$ kesme değeri iki durumda da sınırlıdır. $\theta > a + c$ için toplamın iyi terimlerinin hepsi $-c$'dir ve toplam en çok $-(n - m) c + m c < 0$'dır. Öteki taraf aynıdır. Demek ki bütün sıfırlar $[-a - c, a + c]$'dedir. Kesme değeri $0$ ise ortanca $[-a, a]$'dadır.

Şimdi $\lceil \frac n2 \rceil$ değer $t > 3a$'ya eşit olsun. MAD $0$ ise kestirim, $t$ ile birlikte büyüyen ortancadır. Değilse $c > 0$ kesme değeri ve $\theta < \frac12 (t - a)$ olsun. Her iyi $x$'i bir $t$ değeriyle eşleyin. $t - \theta > \theta - x$ olduğundan, bir çiftin iki teriminin toplamı en az $0$'dır ve yalnızca $x - \theta \le -c$ ise $0$'dır. Demek ki bu $\theta$'lar için bütün veri üzerinden toplam en az $0$'dır ve $\theta < \frac12 (t - a)$ olan bir sıfır $\theta \ge x + c > -a$ koşulunu sağlar. Bu yüzden sıfırların aralığı $\frac12 (t - a)$'da ya da daha sonra biter ve $-a$'dan sonra başlar. Merkezi en az $\frac14 (t - 3a)$'dır ve bu, $t$ ile birlikte büyür.
:::

MAD için iki yön de önemlidir: $0$ olan bir ölçek, sonsuz bir ölçek kadar işe yaramazdır ve yuvarlanmış veride birçok değer eşittir.

## Merkez ve ölçek birlikte

Uygulamada ölçek de kestirilir. $\psi_1$ tek fonksiyon, $\psi_2$ çift fonksiyon olsun ve $\theta$ ile $\sigma$, $P_n \psi_1(\frac{x - \theta}{\sigma}) = 0$ ve $P_n \psi_2(\frac{x - \theta}{\sigma}) = 0$ denklemlerini çözsün. $\theta_0$ etrafında simetrik bir dağılım için $\psi_1 \psi_2$'nin ortalaması $0$'dır. Pürüzsüz fonksiyonlar için $V$'deki karışık türevler, $u \psi_1'(u)$ ve $\psi_2'(u)$ tek fonksiyonlarının ortalamalarıdır, dolayısıyla onlar da $0$'dır. Demek ki $V$ ve $S$ köşegendir ve ölçeğin hatası merkezin limit dağılımına girmez. @exr:mzes-huber-scale bunu, hatası $1/\sqrt n$ mertebesinde olan herhangi bir ölçekle, Huber kestiricisi için ispatlar. Çarpık dağılımlarda ölçek girebilir.

::: check chk:mzes-robustness
1. Hangi $n$ için ortancanın kırılma noktası tam olarak $\frac12$'dir?
2. Newcomb'un verilerinde $n = 66$'dır. $\alpha = 0.1$ ile kırpılmış ortalama kaç yanlış değere dayanabilir?
3. Bir sayım örnekleminin yarısı $0$'dır. MAD'ye ne olabilir?
:::

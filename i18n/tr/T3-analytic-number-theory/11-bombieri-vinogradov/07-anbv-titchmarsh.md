---
title: "p - 1 sayısının bölenleri"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/07-anbv-titchmarsh.md
source_hash: "ecd2870d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p - 1$'in ortalama kaç böleni vardır? Titchmarsh'ın 1930'daki sorusu buydu ve yanıt için genelleştirilmiş Riemann hipotezine gereksinimi vardı [@titchmarsh1930].

## Küçük bir durum ve bir tablo

$x = 20$ için $p - 1$ sayıları $1, 2, 4, 6, 10, 12, 16, 18$'dir. Bunların $1 + 2 + 3 + 4 + 4 + 6 + 5 + 6 = 31$ böleni vardır. $\tau(n)$'nin ortalaması $n \le 20$ için 3.3, $p - 1$ sayıları için 3.9'dur.

| $x$ | $\sum_{p \le x} \tau(p - 1)$ | Bölü $x$ |
| --- | --- | --- |
| $10^4$ | 19 069 | 1.9069 |
| $10^5$ | 191 593 | 1.9159 |
| $10^6$ | 1 926 814 | 1.9268 |

Asalların sayısı yaklaşık $\frac{x}{\log x}$'tir, dolayısıyla $\tau(p - 1)$'in ortalaması yaklaşık $1.9 \log x$'tir. Bütün tam sayılar için ise yaklaşık $\log x$'tir. $p > 2$ için $p - 1$ her zaman çift sayıdır ve asalların yarısı için 3'e bölünür. Genel olarak $d$, $p - 1$'i $\frac1d$ olasılıkla değil, $\frac{1}{\varphi(d)}$ olasılıkla böler. $\sum_{d \le y} \frac{1}{\varphi(d)}$ ve $\sum_{d \le y} \frac1d$ toplamlarının oranı limitte $C = 1.9436$'dır.

::: theorem thm:anbv-titchmarsh (Titchmarsh'ın bölen problemi)
$x \ge 10$ için şu geçerlidir:
$$ \sum_{p \le x} \tau(p - 1) = \frac{\zeta(2) \zeta(3)}{\zeta(6)} \, x + O\Big( \frac{x \log\log x}{\log x} \Big) . $$ {#eq:anbv-titchmarsh}
:::

Bu toplamı bulma problemine [[titchmarsh-divisor-problem|**Titchmarsh bölen problemi**]] (Titchmarsh divisor problem) denir.

## Hiperbol

Toplam, $dm + 1$'in bir $p \le x$ asalı olduğu $(d, m)$ pozitif tam sayı ikililerini sayar. Bunlar @fig:anbv-hyperbola içindeki resimde $dm = x - 1$ hiperbolünün altındadır. Şekil simetriktir, dolayısıyla $d < m$ olan ikilileri iki kez sayarız. Bunlar için $d < \sqrt x$'tir ve bu, neredeyse Bombieri-Vinogradov teoreminin aralığıdır.

::: figure fig:anbv-hyperbola {fig=t3-anbv-hyperbola width=0.75}
$p \le 200$ asalları için $dm = p - 1$ olan $(d, m)$ ikilileri; iki koordinat da en çok 60'tır. $d = m$ doğrusu kesiklidir. Gölgeli şerit, $d$'nin $\sqrt x$'e yakın olduğu ve Bombieri-Vinogradov teoreminin ulaşmadığı bir parçadır.
:::

::: proof
$L = \log x$ olsun. Sınırlı $x$ için ispatlanacak bir şey yoktur, dolayısıyla $x$ gereksindiğimiz kadar büyük olabilir.

*Adım 1: simetri.* Bir $p \le x$ asalı için $p - 1$'in bölenleri, $d^2 < p - 1$ olan $d$'ler, bu $d$'ler için $\frac{p - 1}{d}$ sayıları ve $p - 1$ bir kare ise $\sqrt{p - 1}$'dir. $d^2 < p - 1$ koşulu $p > d^2 + 1$ demektir. Buradan şu bulunur:
$$ \sum_{p \le x} \tau(p - 1) = 2 \sum_{d < \sqrt x} \big( \pi(x; d, 1) - \pi(\min(x, d^2 + 1); d, 1) \big) + O(\sqrt x) . $$ {#eq:anbv-symmetry}

*Adım 2: köşe.* $\pi(d^2 + 1; d, 1)$'in toplamını sınırlarız. $d \le x^{1/4}$ için $j \ge 1$ olan en çok $d$ tane $1 + jd \le d^2 + 1$ tam sayısı vardır ve bu $d$'ler en çok $\sqrt x$ verir. $x^{1/4} < d < \sqrt x$ için $(0, d^2 + 1]$ aralığında @thm:anls-brun-titchmarsh teoremini kullanırız. $\log \frac{d^2 + 1}{d} \ge \frac L4$ olduğundan bu sayı $O\big( \frac{d^2}{\varphi(d) L} \big)$'dir. $\frac{d^2}{\varphi(d)} \le \sqrt x \, \frac{d}{\varphi(d)}$ olduğundan $d$ üzerinden toplam, @lem:anbv-phi-sum içindeki birinci madde gereğince $O\big( \frac xL \big)$'dir. Demek ki köşe önemli değildir ve bize $2 \sum_{d < \sqrt x} \pi(x; d, 1)$ gerekir.

*Adım 3: erişilebilen modüller.* $D_0 = \sqrt x \, L^{-6}$ olsun. $A = 1$ ve $a = 1$ sınıfı ile alınan @cor:anbv-pi-form gereğince şu bulunur:
$$ \sum_{d \le D_0} \pi(x; d, 1) = \operatorname{li}(x) \sum_{d \le D_0} \frac{1}{\varphi(d)} + O\Big( \frac xL \Big) = \operatorname{li}(x) \big( C \log D_0 + O(1) \big) + O\Big( \frac xL \Big) . $$
Burada $\log D_0 = \frac L2 - 6 \log L$'dir. $\frac{1}{\log^2 t}$'nin integralini $\sqrt x$'te ikiye ayırırsak, bir kısmi integrasyon $\operatorname{li}(x) = \frac xL + O\big( \frac{x}{L^2} \big)$ verir. Demek ki toplam $\frac C2 x + O\big( \frac{x \log L}{L} \big)$'dir.

*Adım 4: boşluk.* $D_0 < d < \sqrt x$ için $\log \frac xd \ge \frac L2$'dir ve @thm:anls-brun-titchmarsh, $\pi(x; d, 1) = O\big( \frac{x}{\varphi(d) L} \big)$ verir. @lem:anbv-phi-sum içindeki ikinci madde gereğince şu bulunur:
$$ \sum_{D_0 < d < \sqrt x} \frac{1}{\varphi(d)} = C \log \frac{\sqrt x}{D_0} + O(1) = O(\log L) . $$ {#eq:anbv-gap}
Demek ki boşluğun katkısı $O\big( \frac{x \log L}{L} \big)$'dir. Parçaları toplar ve 2 ile çarparız.
:::

Boşlukta doğru büyüklükte bir üst sınır yeter, çünkü boşluk $\log d$ ölçeğinde kısadır.

@fig:anbv-titchmarsh, hata teriminin bekletmesi gibi, yavaş bir yaklaşma gösteriyor: $\frac{\log\log x}{\log x}$, $x = 10^6$ için hâlâ 0.19'dur. İspata yalnızca $a = 1$ sınıfı gerekir. Sabit tutulan tek bir sınıf için $\sqrt x$'in ötesine geçilebilir ve o zaman hata çok daha küçük olur (@sec:anbv-level).

::: figure fig:anbv-titchmarsh {fig=t3-anbv-titchmarsh width=0.85}
Düz: logaritmik bir eksende $10^2$'den $10^6$'ya kadar $x$ için $\frac1x \sum_{p \le x} \tau(p - 1)$. Kesikli: $1.9436$ limiti.
:::

::: check chk:anbv-titchmarsh
1. $p = 13$ için $(d, m)$ ikililerini yazın. @eq:anbv-symmetry, 2 çarpanından önce bunlardan hangilerini sayar?
2. Boşlukta $\pi(x; d, 1)$ için $\frac xd$ neden yeterince iyi bir sınır değildir?
3. İspat $\sum_{p \le x} \tau(p + 1)$ için ne verir?
:::

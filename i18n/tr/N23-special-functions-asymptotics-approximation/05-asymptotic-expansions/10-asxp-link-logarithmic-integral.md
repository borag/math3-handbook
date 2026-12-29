---
title: "Bağlantı: logaritmik integral"
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/10-asxp-link-logarithmic-integral.md
source_hash: "f70051be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, T1'deki logaritmik integrali bu bölümün $S$ fonksiyonuyla yazar. Onun ıraksak açılımının büyüklüğünü açıklar.

## Logaritmik integral {#sec:asxp-link-li link=T1}

Asal sayı teoremi (@rem:cheb-pnt), $x$'e kadar olan asalların sayısı $\pi(x)$'in $\frac{x}{\ln x}$'e asimptotik olduğunu söyler. Bu sayı $\operatorname{li}(x) = \int_2^x \frac{dt}{\ln t}$'ye de asimptotiktir, çünkü iki fonksiyonun oranı 1'e yakınsar. Ama ikisi aynı derecede iyi değildir ve nedenini bir asimptotik açılım söyler. T3, @prop:anpt-li-expansion içinde kısmi integrasyonla şunu ispatlar:
$$ \operatorname{li}(x) \sim \frac{x}{\ln x} \sum_{n=0}^{\infty} \frac{n!}{(\ln x)^n} \qquad (x \to \infty) . $$ {#eq:asxp-li}

Bu yine Euler serisidir, ama şimdi terimleri pozitiftir. $x > 1$ ve $L = \ln x$ olsun. İntegrali 2 yerine 0'dan başlatırız ve $t = 1$'de bir esas değer alırız: $(1 - \varepsilon, 1 + \varepsilon)$ aralığını dışarıda bırakır ve $\varepsilon \to 0$ yaparız. Bu, $\int_0^2 \frac{dt}{\ln t} = 1.0451637801$ sabitini ekler. $t = x e^{-s}$ ile şunu elde ederiz:
$$ \operatorname{li}(x) + 1.0451637801 = \int_0^\infty \frac{x e^{-s}}{L - s} \, ds = \frac xL \int_0^\infty \frac{e^{-s}}{1 - s/L} \, ds , $$
Bunlar da esas değerlerdir. Bu, $S$'nin integralinin kesim üzerindeki $-\frac1L$ noktasındaki hâlidir. Esas değer, @fig:asxp-jump içindeki iki yol üzerindeki integrallerin ortalamasıdır, çünkü kutbun çevresindeki iki küçük yarım çember birbirini götürür. Demek ki
$$ \operatorname{li}(x) + 1.0451637801 = \frac xL \cdot \frac{S_+(-\frac1L) + S_-(-\frac1L)}{2} . $$ {#eq:asxp-li-integral}
$-\frac1L$ noktası Stokes doğrusunun üzerindedir. Bütün terimlerin işareti aynıdır ve fonksiyon iki limitin ortalamasıdır. $\delta = \frac\pi2$ ile @prop:asxp-euler-jump iki limiti de kapsar ve @eq:asxp-li açılımını bir kez daha verir.

Nerede dururuz? Atlanan ilk terim olan $n! \, L^{-n}$, $n = \lfloor L \rfloor$ için en küçüktür. @prop:asxp-euler-error önermesinin ispatı gereğince o zaman en çok $e \sqrt L \, e^{-L}$'dir. $\frac xL = \frac{e^L}{L}$ çarpanıyla en çok $\frac{e}{\sqrt L}$ olur. Demek ki $x$ büyük olduğunda $\operatorname{li}(x)$ için olan toplamın terimleri 1'in altında bir büyüklüğe iner, sonra yeniden büyür.

$x = 10^6$ için $L = 13.8155$ ve $\operatorname{li}(x) = 78\,626.504$'tür.

| Terim sayısı | Toplam | Toplam eksi $\operatorname{li}(10^6)$ |
| --- | --- | --- |
| $1$ | $72\,382.4$ | $-6244.1$ |
| $2$ | $77\,621.6$ | $-1004.9$ |
| $3$ | $78\,380.1$ | $-246.4$ |
| $6$ | $78\,609.7$ | $-16.8$ |
| $13$ | $78\,627.2$ | $0.7$ |
| $14$ | $78\,627.9$ | $1.4$ |

En küçük terim 14. terimdir. Seriye ait olan değer $\operatorname{li}(x) + 1.045 = 78\,627.549$'dur. 13 ve 14 terimli toplamlar onun iki yanındadır ve iki hata da $0.4$'ten küçüktür. Asalların gerçek sayısı $\pi(10^6) = 78\,498$'dir. Demek ki burada $\frac{x}{\ln x}$ gerçek sayıdan 6116 küçük, $\operatorname{li}(x)$ ise yalnızca 129 büyüktür. Açılımın ilk terimi $\frac{1!}{L} + \frac{2!}{L^2} + \cdots$ toplamının tamamını kaybeder ve $\frac1L$ yavaş azalır. $x = 10^{12}$'de bile ikinci terim birincinin $\%3.6$'sıdır.

::: check chk:asxp-link-li
1. $x = 10^{12}$'de @eq:asxp-li açılımının en küçük terimini hangi $n$ verir ve $\frac{e}{\sqrt L}$'den bu terim için hangi sınır çıkar?
2. @eq:asxp-li serisinin bir toplamı $\int_0^x$ ile $\int_2^x$ arasında neden karar veremez?
:::

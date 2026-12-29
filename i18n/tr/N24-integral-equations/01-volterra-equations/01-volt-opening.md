---
title: Bozulan lambalar
source: content/N24-integral-equations/01-volterra-equations/01-volt-opening.md
source_hash: "56d5c1ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İlk ampul 0 anında başlasın. $s$ anında başlayan bir ampul $s + x$ anından önce $\int_0^x f(y) \, dy$ olasılığıyla bozulur ve farklı ampullerin ömürleri bağımsızdır. Burada
$$ f(t) = t e^{-t} , \qquad \int_0^\infty f(t) \, dt = 1 , \qquad \int_0^\infty t f(t) \, dt = 2 . $$
Ampul ne sıklıkla değiştirilir? $h(t)$, $t$ anındaki değiştirme hızı olsun. $t$'den $t + \Delta$'ya kadarki kısa bir sürede yaklaşık $h(t) \Delta$ olasılıkla bir değiştirme olur.

$t$ yakınında bir değiştirme iki yolla olabilir. İlk ampul $t$ yakınında bozulur; bunun hızı $f(t)$'dir. Ya da daha önceki bir $s$ anında başlamış bir ampul $t$ yakınında bozulur. Ampuller $h(s)$ hızıyla başlar ve böyle bir ampul $f(t - s)$ hızıyla bozulur. Demek ki
$$ h(t) = f(t) + \int_0^t f(t - s) h(s) \, ds . $$ {#eq:volt-lamps}

Bu akıl yürütme bir ispat değildir; @sec:volt-link-ode-renewal kısmı onu P4'ün yenileme süreciyle birleştirir. Ama problem artık bellidir: $f$ verilmiştir, $h$ bilinmeyendir.

İntegral, $h$'ye yalnızca $[0, t]$ üzerinde ihtiyaç duyar. Demek ki bir program $h(0) = f(0) = 0$ ile başlayıp her değeri ondan önceki değerlerden bulabilir (@alg:volt-trapezoid). $0.0025$ adımıyla şu tabloyu verir.

| $t$ | 0.5 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $f(t)$ | 0.3033 | 0.3679 | 0.2707 | 0.1494 | 0.0733 |
| $h(t)$ | 0.3161 | 0.4323 | 0.4908 | 0.4988 | 0.4998 |

Bu $f$ için bir formül de vardır. $h(t) = \frac12 (1 - e^{-2t})$ fonksiyonu, bir integral alarak kontrol edebileceğiniz gibi, @eq:volt-lamps denklemini çözer ve tablodaki değerleri alır.

Formül nedeni göstermez. Limit $\frac12$'dir ve ortalama ömür 2'dir. Uzun bir $L$ süresinde yaklaşık $L/2$ ampul bozulur, dolayısıyla *ortalama* hız $\frac12$'ye yakın olmalıdır. Bu, hızın kendisinin bir limiti olduğunu göstermez. Her ampul tam 2 birim yaşasaydı bütün değiştirmeler sonsuza dek $2, 4, 6, \dots$ anlarında olur, hiçbir hız var olmazdı. Ömür neredeyse sabitse $h$'de dalgalar bekleriz. Ömrün, ortalaması sonlu olan bir yoğunluğu varsa bu dalgalar, @thm:volt-renewal teoreminin kesinleştirdiği bir anlamda söner. Önce üç sorunun cevabına ihtiyacımız var.

1. Her zaman bir çözüm var mıdır ve çözüm yalnız bir tane midir? (@sec:volt-resolvent ve @sec:volt-weak)
2. Veriler büyükse ya da biraz yanlışsa çözüm ne kadar büyüktür? (@sec:volt-comparison)
3. Çözüm ne zaman bütün zamanlar için sınırlı kalır? (@sec:volt-convolution ve @sec:volt-paley-wiener)

::: check chk:volt-opening
1. Ömrün yoğunluğu $f(t) = \frac12 e^{-t/2}$ olsun. $h$'yi limitten tahmin edin ve @eq:volt-lamps denklemini kontrol edin.
2. $f \ge 0$ ve $h \ge 0$ ise $h \ge f$ olduğunu gösterin. Bunun neden böyle olması gerektiğini sözcüklerle söyleyin.
3. Tabloda $f$ ve $h$, küçük $t$ için neredeyse eşittir. Neden?
:::

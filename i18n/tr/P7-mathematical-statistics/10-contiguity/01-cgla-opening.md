---
title: Neredeyse hilesiz bir para
source: content/P7-mathematical-statistics/10-contiguity/01-cgla-opening.md
source_hash: "e483d70c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir parayı $n = 100$ kez atın. Hipotez, turanın olasılığının $p = \frac12$ olduğudur; alternatif $p > \frac12$'dir. $59$ ya da daha çok tura için hipotezi reddederiz. Bu testin büyüklüğü $0.0443$'tür. Para için $p = 0.6$ ise test bunu $0.6225$ olasılıkla bulur. $58$ tura için de $0.2551$ olasılıkla reddeden rastgeleleştirilmiş bir testin büyüklüğü $0.05$, gücü $0.6415$'tir.

Şimdi, her zaman büyüklüğü $0.05$ olan en iyi testle (@thm:hyt-neyman-pearson), daha çok atış yapın.

| $n$ | reddetme sınırı | $p = 0.6$'daki güç | $p = \frac12 + \frac{1}{\sqrt n}$'deki güç |
| --- | --- | --- | --- |
| $25$ | $18$ | $0.2591$ | $0.6571$ |
| $100$ | $59$ | $0.6415$ | $0.6415$ |
| $400$ | $217$ | $0.9916$ | $0.6400$ |
| $10\,000$ | $5083$ | $1.0000$ | $0.6388$ |

Üçüncü sütun $1$'e gider. Son sütunda alternatif hipoteze doğru ilerler ve güç neredeyse hiç değişmez. $S$ turaların sayısı olsun. $p = \frac12 + \frac{h}{\sqrt n}$ için $(S - \frac n2)/(\frac12 \sqrt n)$ sayısının ortalaması $2h$'dir ve varyansı $1$'e yakındır. Demek ki büyük $n$ için dağılımı neredeyse $N(2h, 1)$'dir. Test, bu sayı yaklaşık $z_{0.05} = 1.6449$'dan büyükse reddeder. $\Phi(-z_\alpha) = \alpha$ olan sayıyı $z_\alpha$ ile gösteririz. Bu şu limiti verir:
$$ \Phi(2h - z_\alpha) , \qquad \Phi(2 - 1.6449) = 0.6388 \ \text{ şunun için: } h = 1 . $$
@fig:cgla-coin içindeki eğriler, onları $h$'ye karşı çizersek üst üste gelir.

Para için, $n$ ile değişen bir $p$ olasılığına ilişkin bir merkezî limit teoremi kullandık. Bir rank istatistiği ya da bir en çok olabilirlik kestiricisi için hipotez altındaki limit dağılımını biliriz. Olabilirlik oranıyla olan ortak bir limit dağılımından, ilerleyen alternatif altındaki limiti buluruz. Bunun için üç şeye ihtiyacımız var:

1. bir dağılım dizisinden ötekine geçtiğimizde küçük olasılıkların küçük kalması için bir koşul (Kısım 10.2 ve 10.3);
2. yeni limit dağılımı için bir formül (Kısım 10.4);
3. her pürüzsüz modelde olabilirlik oranının logaritması için normal bir limit (Kısım 10.5 ve 10.6).

::: check chk:cgla-opening
1. $h = 0.5$ ve $\alpha = 0.05$ için $p = \frac12 + \frac{h}{\sqrt n}$'deki gücün limitini bulun.
2. Hangi $h$ için gücün limiti $\frac12$'dir?
3. $p = \frac12 + n^{-1/4}$'teki ve $p = \frac12 + \frac1n$'deki gücün limiti nedir?
:::

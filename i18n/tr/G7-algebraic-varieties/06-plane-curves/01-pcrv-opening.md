---
title: "Kesişmeler ve köşeler"
source: content/G7-algebraic-varieties/06-plane-curves/01-pcrv-opening.md
source_hash: "8b746748"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Daha yakından bakmak

$y^2 = x^3 + x^2$ eğrisini alın ve orijine gittikçe daha güçlü bir büyüteçle bakın. Resmin bir $(x, y)$ noktası, $t$ küçük olmak üzere, eğrinin $(tx, ty)$ noktasıdır. Demek ki resim şu eğriyi gösterir:
$$ (ty)^2 = (tx)^3 + (tx)^2 , \qquad \text{yani} \qquad y^2 = x^2 + t x^3 . $$
$t \to 0$ iken $tx^3$ terimi kaybolur. Geriye $y^2 = x^2$, yani kesişen iki doğru kalır. $\mathbb{R}$ üzerinde eğrinin bu doğrulara nasıl yaklaştığını görürüz (@fig:pcrv-lowest).

::: figure fig:pcrv-lowest {fig=g7-pcrv-lowest width=0.95}
$y^2 = x^3 + x^2$ eğrisinin orijin yakınında $1$, $4$ ve $16$ katına büyütülmüş hâli. Kesikli doğrular, en düşük dereceli kısım olan $y^2 - x^2$'nin sıfırlarıdır. Son resim hemen hemen yalnızca bu doğruları gösterir.
:::

Bunun için limit gerekmez: terimleri dereceye göre sıraladık ve en düşük derecelileri tuttuk. Bu, her cisim üzerinde yapılabilir ve tekil noktalardaki teğet doğruları böyle tanımlayacağız. Açılış resmindeki altı eğrinin en düşük dereceli kısımları şunlardır.

| Eğri | Orijindeki en düşük dereceli kısım | En düşük dereceli kısmın sıfırları |
| --- | --- | --- |
| $y^2 = x^3 + x^2$ | $y^2 - x^2$ | $y = x$ ve $y = -x$ doğruları |
| $y^2 = x^3 - x^2$ | $y^2 + x^2$ | $i^2 = -1$ olmak üzere $y = ix$ ve $y = -ix$ doğruları |
| $y^2 = x^3$ | $y^2$ | $y = 0$ doğrusu, iki kez |
| $y^2 - y^3 = x^4$ | $y^2$ | $y = 0$ doğrusu, iki kez |
| $(x^2 + y^2)^2 + 3x^2y = y^3$ | $3x^2y - y^3$ | $y = 0$ ve $y = \pm\sqrt{3}\,x$ doğruları |
| $y^3 = x^4$ | $y^3$ | $y = 0$ doğrusu, üç kez |

## Gerçek bir resim neyi gizler

Gerçek bir resim bizi üç yolla yanıltabilir.

- *Eksik dallar.* İkinci eğrinin yalıtılmış gerçek noktası $\mathbb{C}$ üzerinde bir kesişmedir, ama iki teğet doğrusu gerçek değildir.
- *Eksik köşeler.* $y^3 = x^4$'ün gerçek noktaları $y = x^{4/3}$'ün grafiğini oluşturur ve bunun $0$'da bir türevi vardır. Ama en düşük dereceli kısmın derecesi $3$'tür.
- *Eksik noktalar.* Gerçek bir resim eğrinin afin bir parçasını gösterir ve sonsuzdaki noktalar da tekil olabilir.

Bu yüzden cebirsel kapalı bir cisim üzerinde denklemlerle çalışırız. Bu bölümdeki resimler gerçektir ve neyi dışarıda bıraktıklarını söyleriz.

## İki soru

1. En düşük dereceli kısım koordinatlara bağlı mıdır? $\mathbb{P}^2$'deki bir eğrinin öncelikli bir afin parçası yoktur. Bu, @sec:pcrv-multiplicity kısmının konusudur.
2. İki tekil nokta ne zaman aynı görünür? Üçüncü ve dördüncü eğrinin en düşük dereceli kısmı aynıdır: $y^2$. @sec:pcrv-double kısmında sonraki terimlerden hangilerinin önemli olduğunu buluruz.

::: example ex:pcrv-hidden (Sonraki terimler)
$\operatorname{char} k \ne 2$ ve $f = y^2 - 2x^2y + x^4 + y^3$ olsun. En düşük dereceli kısım $y^2$'dir. $x$ ekseni üzerindeki sonraki terim, iki dalın birbirine değdiği $y^2 + x^4$'teki gibi, $x^4$ gibi görünür: $i^2 = -1$ olmak üzere $y^2 + x^4 = (y - ix^2)(y + ix^2)$. Ama $f = (y - x^2)^2 + y^3$'tür. $u = y - x^2$ ile $f = u^2 + (x^2 + u)^3 = u^2 + x^6 + \cdots$ elde ederiz. Demek ki iki dal $u = \pm ix^3$'e yakındır. İkisi de $y = x^2$ parabolünü izler ve birbirlerine $y^2 + x^4 = 0$'ın dallarından daha sıkı değerler.
:::

Demek ki bir terimi okumadan önce doğru koordinatları, burada $x$ ile $u$'yu, seçmeliyiz. Genel olarak $u$, $y$ eksi $x$'in bir kuvvet serisidir ve onu Hensel lemması bulacaktır.

::: check chk:pcrv-opening
1. $x^3 + y^3 - 3xy$'nin orijindeki, $x^2 + y^2 - 2$'nin ise $(1, 1)$ noktasındaki en düşük dereceli kısmını bulun. $k = \mathbb{C}$ olsun.
2. $y = x^2 + x^3$ eğrisini orijinde, yukarıdaki gibi, $1/t$ katına büyütün. Küçük $t$ için hangi doğruyu görürsünüz?
3. $x^2 + y^2 = 0$'ın gerçek resmi neden bir kesişmeyi gizler?
:::

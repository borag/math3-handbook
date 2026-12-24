---
title: Tanım olarak üçgenler
source: content/G17-geometric-group-theory/09-cat-zero-spaces/01-catz-opening.md
source_hash: "fa02f956"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $X$ jeodezik uzayındaki bir üçgen, üç noktadan ve bunlar arasındaki üç jeodezikten, yani kenarlarından oluşur. Köşeleri $p, x, y$ için geçerli olan üçgen eşitsizliği gereğince öyle $\bar p, \bar x, \bar y \in E^2$ noktaları vardır ki
$$ |\bar p - \bar x| = d(p, x) , \qquad |\bar p - \bar y| = d(p, y) , \qquad |\bar x - \bar y| = d(x, y) . $$
Bu noktalar karşılaştırma üçgenini oluşturur; bu üçgen, düzlemin bir hareketi farkıyla biriciktir. Bir kenar üzerindeki bir $z$ noktasının, diyelim ki $[x, y]$ kenarının $t$ oranındaki noktasının, $[\bar x, \bar y]$ kenarının $t$ oranında bir $\bar z$ karşılaştırma noktası vardır.

Düzlemde bir köşenin karşı kenardaki bir noktaya uzaklığı üç kenardan elde edilir. $\bar z = (1 - t)\bar x + t\bar y$ olsun. $u = \bar x - \bar p$ ve $v = \bar y - \bar p$ vektörleri $|(1 - t)u + tv|^2 = (1 - t)|u|^2 + t|v|^2 - t(1 - t)|u - v|^2$ eşitliğini sağlar; bu, çarpımlar açılınca görülür. Böylece şunu elde ederiz:
$$ |\bar p - \bar z|^2 = (1 - t)\, d(p, x)^2 + t\, d(p, y)^2 - t(1 - t)\, d(x, y)^2 . $$ {#eq:catz-stewart}

::: example ex:catz-medians (Üç kenarortay)
@eq:catz-stewart eşitliğinde $t = \frac12$ alın.

1. *Düzlem.* Kenarları $3, 4, 5$ olan bir üçgende $m$, $5$ uzunluğundaki kenarın orta noktası olsun. O zaman $|\bar p - \bar m|^2 = \frac{9 + 16}{2} - \frac{25}{4} = \frac{25}{4}$ olur, dolayısıyla kenarortayın uzunluğu $2.5$'tir.
2. *Ağaç.* Tripod, bir $o$ iç köşesi ve üç bacağı olan bir ağaçtır. Her bacağın uzunluğu $1$ olsun. $p, x, y$ uç noktalarının birbirine uzaklığı $2$'dir ve $[x, y]$ kenarının orta noktası $o$'dur. Dolayısıyla kenarortay $1$'dir. Düzlemde ise $\sqrt3 = 1.732$'dir.
3. *Küre.* Birim küre üzerinde $p$ kuzey kutbunun ve ekvator üzerinde boylamları $0$ ve $\frac\pi2$ olan $x, y$ noktalarının birbirine uzaklığı $\frac\pi2$'dir. Ekvatorun her noktasının $p$ noktasına uzaklığı $\frac\pi2 = 1.571$'dir. Düzlemde kenarortay $\frac{\sqrt3}{2} \cdot \frac\pi2 = 1.360$'tır.
:::

Demek ki bir ağaçtaki üçgenler düzlemdekilerden daha ince, bir küre üzerindekiler ise daha kalındır. G8'in bir teoremine göre, eğriliği en çok $0$ olan tam ve basit bağlantılı bir manifolddaki üçgenler düzlemdekilerden daha kalın değildir. Bir ağacın eğrilik tensörü yoktur, bu yüzden karşılaştırmayı tanım olarak alırız.

::: check chk:catz-opening
1. Bir tripodun bacakları $1, 1, 4$'tür. Uzun bacağın ucundan çizilen kenarortayı ve karşılaştırma üçgeninin kenarortayını hesaplayın.
2. Düzlemdeki hangi üçgenlerde $a$ kenarına ait kenarortay $\frac a2$'ye eşittir?
:::

---
title: Uzaktan bakınca aynı biçim
source: content/G17-geometric-group-theory/02-quasi-isometries/01-qiso-opening.md
source_hash: "555aa047"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç uzay çiftini karşılaştıralım ve yalnızca büyük uzaklıklara bakalım.

$\mathbb{Z}$ tam sayıları $\mathbb{R}$ doğrusunun içinde yer alır. Hiçbir $\mathbb{R} \to \mathbb{Z}$ dönüşümü bütün uzaklıkları korumaz, çünkü böyle bir dönüşüm birebir olamaz. Ama aşağı yuvarlayan dönüşüm her uzaklığı en çok $1$ değiştirir. $|x - y| = 1000$ ise böyle bir hatanın önemi yoktur.

$\mathbb{Z}^2$ grubu düzlemin içinde yer alır. $(1, 0)$ ve $(0, 1)$ üreteçleri için kelime metriği $|x| + |y|$ ile verilir, düzlemdeki uzaklık ise $\sqrt{x^2 + y^2}$ ile verilir. $(0, 0)$ noktasından $(n, n)$ noktasına bunlar $2n$ ve $\sqrt2 \, n$ olur. Fark $n$ ile birlikte büyür, ama çarpan hiçbir zaman $\sqrt2$'den büyük olmaz.

Üçüncü çiftte her iki uzay da ağaçtır. $T_k$, her köşesinin derecesi $k$ olan ağaç olsun. Bir köşeden $n \geq 1$ uzaklığında $T_3$ ağacının $3 \cdot 2^{n-1}$ köşesi, $T_4$ ağacının $4 \cdot 3^{n-1}$ köşesi vardır. $T_4$ içindeki büyük yuvarların çok daha fazla köşesi vardır, bu yüzden $T_4$'ten $T_3$'e giden hiçbir dönüşüm bütün uzaklıkları en çok bir sabit kadar değiştirmez. Ama Kısım 2.2, $T_3$'ten $T_4$'e giden, uzaklıkları en çok $2$ çarpanı ve en çok $1$ hata ile değiştiren ve $T_4$'ün her köşesine ulaşan bir dönüşüm bulur.

Bu yüzden hem bir çarpana hem de bir hataya izin veririz. Küçük uzaklıklarda hiçbir şey istemeyiz: dönüşümün sürekli ya da birebir olması gerekmez. Kısım 2.5, buna rağmen nelerin korunduğunu listeler.

::: check chk:qiso-opening
1. En yakın tam sayıya yuvarlayan $\mathbb{R} \to \mathbb{Z}$ dönüşümü bir uzaklığı en çok ne kadar değiştirebilir?
2. Bütün uzaklıkları, $|x| + |y|$ değerinden $\sqrt{x^2 + y^2}$ değerine, en çok bir sabit kadar değiştiren ve $(x, y) \mapsto (ax, by)$ biçiminde olan bir $\mathbb{Z}^2 \to \mathbb{R}^2$ dönüşümü var mıdır?
:::

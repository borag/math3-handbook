---
title: Scott teoremi
source: content/F9-forcing/10-measurable-cardinals/06-msbl-scott.md
source_hash: "f749ede9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gödel'in $\mathbf{L}$ sınıfı ZFC'yi ve GCH'yi sağlar ve en küçük iç modeldir. Kısım 3.5'te $\mathbf{V} = \mathbf{L}$ eşitliğini bir aksiyom olarak almamız gerekip gerekmediğini sorduk. 1961'de Dana Scott buna karşı güçlü bir gerekçe buldu [@scott1961]. Bütün iş zaten yapılmış durumdadır, bu yüzden ispat kısadır.

::: theorem thm:msbl-scott (Scott)
Ölçülebilir bir kardinal varsa $\mathbf{V} \ne \mathbf{L}$ olur.
:::

::: proof
Ölçülebilir bir kardinal olduğunu ve $\mathbf{V} = \mathbf{L}$ olduğunu varsayalım. $\kappa$ *en küçük* ölçülebilir kardinal olsun. $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre alalım ve $j : \mathbf{V} \to M$, @thm:msbl-embedding ile verilen gömme olsun.

$M$ sınıfı bir iç modeldir. @thm:cstr-minimal gereğince $\mathbf{L} \subseteq M$ olur. Böylece $\mathbf{V} = \mathbf{L} \subseteq M \subseteq \mathbf{V}$ ve $M = \mathbf{V}$ elde ederiz.

“$\kappa$ en küçük ölçülebilir kardinaldir” cümlesi $\mathbf{V}$ içinde doğrudur. Elemanterlik gereğince “$j(\kappa)$ en küçük ölçülebilir kardinaldir” cümlesi $M$ içinde doğrudur. Ama $M = \mathbf{V}$. O hâlde $j(\kappa)$ en küçük ölçülebilir kardinaldir ve $j(\kappa) = \kappa$ olur. Bu, $j(\kappa) > \kappa$ olmasıyla çelişir.
:::

@fig:msbl-scott, $M$'ye bakmanın iki yolunu ve bunların neden birbirine uymadığını gösteriyor. İspatı başka türlü bitirmek de mümkündür: $M = \mathbf{V}$, @prop:msbl-closure içindeki $U \notin M$ ile çelişir. Bu biçim en küçük kardinale gerek duymaz, ama o önermenin daha uzun olan ispatına gerek duyar.

::: figure fig:msbl-scott {fig=f9-msbl-scott width=0.8}
Çelişki. $\mathbf{V} = \mathbf{L}$ altında $\mathbf{V}$'den başka bir iç modele yer yoktur, bu yüzden $M = \mathbf{V}$ olur. O zaman $\kappa$ ve $j(\kappa)$'nın her ikisi de en küçük ölçülebilir kardinaldir ve $\kappa < j(\kappa)$ olur.
:::

İspat, elemanterliğin sonlu sayıda örneğini kullanır: $M$'nin, $\mathbf{L} \subseteq M$ ispatının gerek duyduğu sonlu sayıda ZF aksiyomunu sağlaması ve ölçülebilir kardinaller hakkındaki tek bir önerme.

## Teorem L hakkında ne söyler

Teorem $\mathbf{V}$ hakkındadır, ama $\mathbf{L}$ için hiçbir varsayım gerektirmeyen bir sonucu vardır.

::: corollary cor:msbl-l (L içinde ölçülebilir kardinal yoktur)
ZF, “ölçülebilir kardinal yoktur” cümlesinin $\mathbf{L}$ içinde doğru olduğunu ispatlar. Dolayısıyla ZFC tutarlıysa, ZFC ile “ölçülebilir kardinal yoktur” aksiyomu birlikte tutarlıdır.
:::

::: proof
ZFC'nin aksiyomları ve $\mathbf{V} = \mathbf{L}$ cümlesi $\mathbf{L}$ içinde doğrudur. Bu yüzden ZFC'nin $\mathbf{V} = \mathbf{L}$ varsayımından ispatladığı her şey $\mathbf{L}$ içinde doğrudur ve @thm:msbl-scott böyle bir sonuçtur. İkinci iddia @thm:absm-relative-consistency gereğince elde edilir.
:::

Şimdi $\kappa$'nın $\mathbf{V}$ içinde $U$ normal ultrafiltresiyle ölçülebilir olduğunu varsayalım. O zaman $\kappa$, $\mathbf{L}$'nin bir ordinalidir ve @prop:gchl-inaccessible gereğince $\mathbf{L}$ içinde erişilemezdir. Erişilemez olmak $\mathbf{L}$'ye iner, ölçülebilir olmak ise inmez. Kaybolan nedir? $U \cap \mathbf{L}$ kümesi, $\kappa$'nın $\mathbf{L}$ içindeki alt kümeleri için temel olmayan bir ultrafiltrenin özelliklerini taşır. Ama $\mathbf{L}$'nin bir elemanı değildir. Ölçülebilir bir kardinali olan bir iç model istiyorsak $U$'yu onun içine koymamız gerekir: $\kappa$, $\mathbf{L}[U]$ içinde ölçülebilirdir (@exr:msbl-l-of-u).

::: example ex:msbl-l-of-real (Küçük kümeler yardımcı olmaz)
$\kappa$ ölçülebilir olsun ve $a$ bir gerçek sayı ya da $V_\kappa$ içindeki başka herhangi bir küme olsun. O zaman $\mathbf{V} \ne \mathbf{L}[a]$ olur. Bunu görmek için $j : \mathbf{V} \to M$, $\kappa$ üzerindeki bir ultrafiltrenin gömmesi olsun. @lem:msbl-critical, madde 3 gereğince $a = j(a) \in M$ olur. @thm:cstr-l-of-a gereğince $a$'yı içeren her iç model $\mathbf{L}[a]$'yı kapsar. O hâlde $\mathbf{V} = \mathbf{L}[a]$ ise $M = \mathbf{V}$ olur ve bu, @prop:msbl-closure, madde 3 ile çelişir.
:::

Demek ki ölçülebilir bir kardinal $\mathbf{L}$'den çok uzaktadır. $\mathbf{L}$'den $\mathbf{V}$'ye tek bir gerçek sayı ya da $V_\kappa$ içindeki tek bir kümeyi ekleyerek ulaşamayız. Sonraki kısım, bu uzaklığın çok daha aşağıda, gerçek sayılar kümesinde görülebildiğini gösterir.

Scott teoremi $\mathbf{V} = \mathbf{L}$ eşitliğinin yanlış olduğunu söylemez. İki önermenin birbirini dışladığını ve bunlardan yalnız birini kabul edebileceğimizi söyler. Ölçülebilir kardinalleri kabul ederseniz $\mathbf{V} = \mathbf{L}$ eşitliğini reddedersiniz. $\mathbf{V} = \mathbf{L}$ eşitliğini kabul ederseniz Ulam'ın sorusunun cevabı hayırdır.

::: check chk:msbl-scott
1. İspat en küçük ölçülebilir kardinali alır. Herhangi bir ölçülebilir $\kappa$ aldığınızı varsayın. İspat hangi noktada başarısız olur?
2. $N$ bir iç model olsun. $\mathbf{V}$ içinde ölçülebilir bir kardinal olması ve $N$ içinde hiç olmaması mümkün müdür? Peki bunun tersi?
3. $\mathbf{V} = \mathbf{L}$ olduğunu varsayın. $\operatorname{Ult}(\mathbf{V}, U)$ ultrakuvvetlerinden hangileri iyi temellidir?
:::

---
title: "Bire ve beşe ayrılan altı sayı"
source: content/G12-lie-groups/06-representations-su2/01-sutw-opening.md
source_hash: "3265fac9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ üzerindeki bir kuadratik formu, gerçek simetrik bir $3 \times 3$ $S$ matrisiyle $Q(v) = v^{\mathsf{T}}Sv$ olarak yazın. Bir $R \in SO(3)$ dönmesi formu cisimle birlikte hareket ettirir: yeni form $v \mapsto Q(R^{-1}v)$'dir ve matrisi şudur:
$$ R S R^{\mathsf{T}} . $$ {#eq:sutw-turn-form}
Simetrik matrisler, boyutu $6$ olan bir uzay oluşturur. Bu uzay, her dönmenin koruduğu iki alt uzay içerir: $cI$ matrislerinin doğrusu ve izi $0$ olan simetrik matrislerin, boyutu $5$ olan $S_0$ uzayı. Her $S$, böyle iki matrisin, $\frac13(\operatorname{tr} S)I$ ile $S - \frac13(\operatorname{tr} S)I$'nın, toplamı olarak biricik biçimde yazılır.

::: proposition prop:sutw-five (Beş sayı ayrılmaz) {lean="none: the proof is long and is left to a later pass"}
$S_0$'ın bütün dönmelerin koruduğu alt uzayları yalnızca $0$ ve $S_0$'dır.
:::

::: proof
$W \ne 0$ böyle bir alt uzay olsun ve $S \ne 0$, $W$'de olsun. $S$'nin özvektörlerinden oluşan bir ortonormal taban vardır ve bunlardan birinin işaretini değiştirebiliriz. Demek ki $RSR^{\mathsf{T}} = \operatorname{diag}(a, b, c)$ $W$'de olacak biçimde bir $R$ dönmesi vardır. $a + b + c = 0$ ve $S \ne 0$ olduğundan üç sayının üçü birden eşit olamaz.

Bir koordinat ekseni çevresinde $90^\circ$ açılı bir dönme, köşegen bir matrisin iki elemanının yerlerini değiştirir. Demek ki $a \ne b$ olduğunu kabul edebiliriz. O zaman $W$, $\operatorname{diag}(a, b, c) - \operatorname{diag}(b, a, c) = (a - b)\operatorname{diag}(1, -1, 0)$'ı, yani $x^2 - y^2$ formunu içerir. $90^\circ$ açılı dönmeler $y^2 - z^2$'ye de götürür. $z$ ekseni çevresinde $45^\circ$ açılı dönme $x^2 - y^2$'yi $2xy$'ye ya da $-2xy$'ye götürür. Aynı biçimde $W$, $yz$ ve $zx$'i içerir. $x^2 - y^2$, $y^2 - z^2$, $xy$, $yz$, $zx$ formları doğrusal bağımsızdır, dolayısıyla $\dim W \ge 5$'tir.
:::

Bu ispat tek bir uzay için bir hünerdir. Dönmelerin etki ettiği bütün uzaylar için bir yöntem istiyoruz.

::: example ex:sutw-elastic (Esneklik yasası)
Esnek bir katıda küçük bir biçim değişiminin enerjisi, boyutu $6$ olan simetrik matrisler uzayı üzerinde bir kuadratik formdur. $6$ değişkenli bir kuadratik formun $6 \cdot 7/2 = 21$ katsayısı vardır. Demek ki bir kristal $21$ sayı gerektirebilir. Tercih edilen bir yönü olmayan bir malzemenin, bütün dönmelerin koruduğu bir yasası vardır. Bu yasa kaç sayı gerektirir? $21$ katsayı $SO(3)$ altında boyutları $1, 1, 5, 5, 9$ olan parçalara ayrılır (@exr:sutw-elastic-law). Dönmeler yalnızca boyutu $1$ olan parçaları sabit tutar. Demek ki iki sayı yeter.
:::

$1, 5, 9$ boyutları tek sayıdır. $SO(3)$'ün, tek sayı olan her boyutta yalnız bir indirgenemez karmaşık temsili olduğunu ve sonlu boyutlu başka indirgenemez temsili olmadığını göreceğiz.

::: check chk:sutw-opening
1. $3x^2 + 2xy$ formunu $x^2 + y^2 + z^2$'nin bir katına ve izi $0$ olan bir forma ayırın.
2. Hangi dönmeler $x^2 + y^2 - 2z^2$ formunu korur?
3. $S_0$ uzayı daha küçük bir grup, yani $z$ ekseni çevresindeki dönmeler altında ayrılır mı?
:::

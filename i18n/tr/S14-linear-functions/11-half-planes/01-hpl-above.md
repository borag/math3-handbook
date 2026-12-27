---
title: Bir doğrunun yukarısı ve aşağısı
source: content/S14-linear-functions/11-half-planes/01-hpl-above.md
source_hash: "96c1e6d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x + 1$ doğrusunu ve alt alta duran üç noktayı alın: $(2, 5)$, $(2, 3)$ ve $(2, 1)$. $x = 2$ iken doğruda $y = 3$ olur, yani ortadaki nokta doğrunun üzerindedir. $(2, 5)$ noktası doğrunun yukarısındadır ve $5 > 2 + 1$ olur. $(2, 1)$ noktası doğrunun altındadır ve $1 < 2 + 1$ olur. Demek ki $y > x + 1$ eşitsizliği doğrunun yukarısındaki noktaları seçiyor gibi görünüyor. Bu kısımda bunu ispatlayacağız.

## Yarı düzlemler

Bir doğru düzlemi iki parçaya ayırır. Her parça doğrunun bir yanındadır.

::: definition def:hpl-half-plane (Yarı düzlem ve sınır doğrusu) {lean="none: the school names for the set of points on one side of a line in the plane, with or without the line, and for that line"}
Düzlemde bir doğrunun bir yanındaki noktalar bir **yarı düzlem** oluşturur. Doğru, yarı düzlemin **sınır doğrusu**dur. Bir yarı düzlem sınır doğrusunu içeriyorsa kapalı, içermiyorsa açıktır.
:::

Düşey olmayan bir $y = mx + b$ doğrusu için $(x_0, y_0)$ noktası, doğrunun aynı birinci koordinatlı noktasının, yani $(x_0, mx_0 + b)$ noktasının yukarısındaysa doğrunun yukarısındadır. O noktanın altındaysa doğrunun altındadır. Doğrunun iki yarı düzlemi, yukarısındaki noktalar ve altındaki noktalardır.

::: theorem thm:hpl-above (y > mx + b eşitsizliğinin çözümleri)
$y > mx + b$ eşitsizliğinin çözümleri $y = mx + b$ doğrusunun yukarısındaki noktalardır. $y < mx + b$ eşitsizliğinin çözümleri doğrunun altındaki noktalardır. $y \geq mx + b$ ve $y \leq mx + b$ eşitsizliklerinin çözümleri, aynı yarı düzlemlerin doğruyla birlikte alınmış hâlidir.
:::

::: proof
Bir $(x_0, y_0)$ noktası alın. $(x_0, mx_0 + b)$ noktası doğrunun üzerindedir ve $(x_0, y_0)$ ile aynı düşey doğru üzerindedir. Bu yüzden $(x_0, y_0)$ noktası, ancak ve ancak $y_0 > mx_0 + b$ ise, yani $y > mx + b$ eşitsizliğinin bir çözümü ise doğrunun yukarısındadır. Aynı biçimde, ancak ve ancak $y_0 < mx_0 + b$ ise doğrunun altındadır ve ancak ve ancak $y_0 = mx_0 + b$ ise doğrunun üzerindedir. $y \geq mx + b$ eşitsizliği, $y > mx + b$ ya da $y = mx + b$ demektir. Bu yüzden çözümleri doğrunun yukarısındaki noktalar ile doğrunun üzerindeki noktalardır. Aynısı $\leq$ için de geçerlidir.
:::

O hâlde $<$ ya da $>$ içeren bir eşitsizliğin [[solution-set|çözüm kümesi]] açık bir yarı düzlemdir. Doğrunun noktalarının çözüm olmadığını göstermek için sınır doğrusunu kesikli çizeriz. $\leq$ ya da $\geq$ içeren bir eşitsizliğin çözüm kümesi kapalı bir yarı düzlemdir ve sınır doğrusunu kesiksiz çizeriz. @fig:hpl-two her iki türü de gösteriyor.

::: figure fig:hpl-two {fig=s14-hpl-two width=0.95}
Solda: $y > x + 1$ eşitsizliğinin çözümleri, yani kesikli $y = x + 1$ doğrusunun yukarısındaki açık yarı düzlem. Sağda: $y \leq -\frac{1}{2}x + 2$ eşitsizliğinin çözümleri, yani kesiksiz $y = -\frac{1}{2}x + 2$ doğrusunun altındaki kapalı yarı düzlem.
:::

::: example ex:hpl-points (Üç nokta ve y ≥ 2x − 1)
$(1, 1)$, $(3, 4)$ ve $(0, 0)$ noktalarından hangileri $y \geq 2x - 1$ eşitsizliğinin çözümüdür?

$(1, 1)$ için: $2 \times 1 - 1 = 1$ ve $1 \geq 1$ doğrudur. Nokta sınır doğrusunun üzerindedir ve bir çözümdür. $(3, 4)$ için: $2 \times 3 - 1 = 5$ ve $4 \geq 5$ yanlıştır. Nokta doğrunun altındadır. $(0, 0)$ için: $2 \times 0 - 1 = -1$ ve $0 \geq -1$ doğrudur. Nokta doğrunun yukarısındadır.
:::

::: example ex:hpl-quarters (Örnek olmayan bir durum: iki bölge)
$x \times y > 0$ eşitsizliğinin çözümleri, koordinatları aynı işaretli olan noktalardır. Bu noktalar, eksenler hariç, S10'daki birinci ve üçüncü [[quadrant|bölgeyi]] doldurur. Bu küme bir yarı düzlem değildir. $(1, 1)$ ve $(-1, -1)$ noktaları çözümdür ama ikisinin tam ortasında kalan $(0, 0)$ çözüm değildir. @sec:hpl-systems içinde, bir yarı düzlemin kendi iki noktasının tam ortasındaki noktayı her zaman içerdiğini ispatlayacağız. $x \times y > 0$ eşitsizliği doğrusal değildir, çünkü iki bilinmeyeni çarpar.
:::

## Bir yarı düzlemi çizmek

::: example ex:hpl-draw (y < −2x + 4 eşitsizliğinin çözümleri)
$y < -2x + 4$ eşitsizliğinin çözümlerini çizin.

Adım 1. $y = -2x + 4$ sınır doğrusunu çizin. Doğru $(0, 4)$ ve $(2, 0)$ noktalarından geçer.

Adım 2. Eşitsizlikte $<$ olduğu için doğruyu kesikli çizin.

Adım 3. @thm:hpl-above gereği $y < -2x + 4$ eşitsizliğinin çözümleri doğrunun altındadır. O tarafı boyayın.

Adım 4. Bir noktayla kontrol edin: $(0, 0)$ için $0 < 4$ bulunur ve bu doğrudur. $(0, 0)$ noktası da doğrunun altında, boyalı kısımdadır.
:::

::: pitfall pit:hpl-dashed (< ya da > içeren bir eşitsizlik için kesiksiz çizgi)
Minh, $y > x + 1$ eşitsizliğini kesiksiz bir doğruyla çiziyor. O zaman çizimine göre $(0, 1)$ noktası bir çözümdür. Oysa $1 > 0 + 1$ yanlıştır. $<$ ve $>$ için sınır doğrusu çözümlere ait değildir, bu yüzden onu kesikli çizin. $\leq$ ve $\geq$ için kesiksiz çizin.
:::

::: check chk:hpl-above
1. $(0, 0)$, $(1, 5)$ ve $(2, 3)$ noktalarından hangileri $y > 2x - 1$ eşitsizliğinin çözümüdür?
2. $y \leq 3$ eşitsizliğinin çözümlerini tarif edin.
3. $(0, 1)$ noktasından geçen ve eğimi 2 olan doğrunun yukarısındaki noktalar için, doğrunun kendi noktaları hariç, bir eşitsizlik yazın.
4. $y \geq x - 4$ için ve $y < 5x$ için sınır doğrusu kesiksiz midir, kesikli midir?
:::

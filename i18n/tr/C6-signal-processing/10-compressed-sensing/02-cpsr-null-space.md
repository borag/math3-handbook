---
title: "Sıfır uzayı özelliği"
source: content/C6-signal-processing/10-compressed-sensing/02-cpsr-null-space.md
source_hash: "b9ebed54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki vektörün verileri, ancak ve ancak farkları $A$'nın sıfır uzayındaysa aynıdır. Demek ki hangi yöntemin işleyebileceğine sıfır uzayı karar verir. @thm:sprs-basis-pursuit teoreminin ispatı onun bir özelliğini kullandı; şimdi bu özelliğe bir ad veriyoruz.

::: definition def:cpsr-null-space-property (Sıfır uzayı özelliği)
$Ah = 0$ olan her $h \ne 0$ vektörü şu koşulu sağlıyorsa $m \times N$ boyutlu bir $A$ matrisinin $k$ mertebeli **sıfır uzayı özelliği** (null space property) vardır:
$$ \lVert h_S \rVert_1 < \tfrac12 \lVert h \rVert_1 \quad \text{şu kümelerin her biri için: } S \text{, indislerinin sayısı en çok } k \text{.} $$ {#eq:cpsr-nsp}
:::

::: lean def:cpsr-null-space-property
:::

$h$'nin en büyük $k$ elemanının $S$ kümesine bakmak yeter. Demek ki özellik, sıfır uzayının sıfırdan farklı bir vektörünün 1-normunun yarısının hiçbir zaman $k$ elemanda bulunmadığını söyler. $\lVert h \rVert_1 = \lVert h_S \rVert_1 + \lVert h_{S^c} \rVert_1$ olduğundan $\lVert h_S \rVert_1 < \lVert h_{S^c} \rVert_1$ denk bir biçimdir.

::: theorem thm:cpsr-null-space (Geri kazanma ve sıfır uzayı)
$A$, $\mathbb{K}$ üzerinde bir $m \times N$ matris olsun. Aşağıdakiler denktir.

1. $A$'nın $k$ mertebeli sıfır uzayı özelliği vardır.
2. Her $k$-seyrek $x \in \mathbb{K}^N$ vektörü, $y = Ax$ için taban takibinin biricik çözümüdür.
:::

::: proof
1'den 2'ye. $x$, desteği $S$ olan $k$-seyrek bir vektör olsun ve $z \ne x$ ile $Az = Ax$ olsun. O zaman $h = z - x$, sıfır uzayının sıfırdan farklı bir vektörüdür. @eq:sprs-bp-step içindeki hesap her matris için geçerlidir ve şunu verir:
$$ \lVert z \rVert_1 \ge \lVert x \rVert_1 + \lVert h \rVert_1 - 2 \lVert h_S \rVert_1 > \lVert x \rVert_1 . $$

2'den 1'e. $h \ne 0$ ile $Ah = 0$ olsun ve $S$'nin en çok $k$ elemanı olsun. $h_S$ vektörü $k$-seyrektir ve $h_S + h_{S^c} = h$ olduğundan $A h_S = A(-h_{S^c})$'dir. Ayrıca iki tarafın farkı $h$ olduğundan $h_S \ne -h_{S^c}$'dir. 2'ye göre $h_S$, kendi verileri için taban takibinin biricik çözümüdür. Demek ki $\lVert h_S \rVert_1 < \lVert h_{S^c} \rVert_1$'dir.
:::

::: lean thm:cpsr-null-space
:::

Demek ki özellik, bütün $k$-seyrek vektörler için birden, kesin cevaptır. Yalnızca sıfır uzayına bağlıdır. $A$'nın satırlarını aynı uzayı geren başka satırlarla değiştirebiliriz ve taban takibi aynı vektörleri geri kazanır.

::: example ex:cpsr-null-space (İki satırlı iki matris)
Şu matrisleri alın:
$$ A = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{pmatrix} , \qquad B = \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & 1 \end{pmatrix} . $$
$A$'nın sıfır uzayı $h = (1, 1, -1)$'in katlarını içerir. Bir elemanın büyüklüğü $1$, 1-normunun yarısı ise $\frac32$'dir. Demek ki $A$'nın $1$ mertebeli sıfır uzayı özelliği vardır. $2 \ge \frac32$ olduğundan $2$ mertebeli özelliği yoktur. Örneğin $(1, 1, 0)$ ve $(0, 0, 1)$'in verileri aynıdır ve ikinci vektörün 1-normu daha küçüktür.

$B$'nin sıfır uzayı $h = (2, 1, -1)$'in katlarını içerir. Birinci elemanın büyüklüğü $2$'dir ve 1-normunun yarısı da $2$'dir. Demek ki kesin eşitsizlik bozulur ve $B$'nin $1$ mertebeli özelliği yoktur. $(2, 0, 0)$ vektörü kendi verileri için taban takibinin bir çözümüdür, ama $(0, -1, 1)$ başka bir çözümdür.
:::

Düzlemde özellik görülebilir. @fig:cpsr-null-space tek satırlı bir matrisi gösterir.

::: figure fig:cpsr-null-space {fig=c6-cpsr-null-space width=0.9}
Sıfır uzayını $(2, -1)$'in gerdiği $(1 \ \ 2)$ matrisi. Solda: $x = (0, 1)$'den geçen çözümler doğrusu $\lVert z \rVert_1 \le 1$ yuvarıyla yalnızca $x$'te karşılaşır. Sağda: $x = (2, 0)$'dan geçen doğru $\lVert z \rVert_1 \le 2$ yuvarının içine girer, dolayısıyla taban takibi başka bir çözüm, $(0, 1)$'i bulur.
:::

Çözümler doğrusu $x$'in yuvarına yalnızca $x$'te değdiğinde taban takibi $x$'i geri kazanır. $(1 \ \ 2)$ matrisi için bu, ikinci eksenin üzerindeki köşelerde doğrudur, birinci eksenin üzerindeki köşelerde bozulur.

@prop:sprs-dual-certificate içindeki gibi bir sertifika tek bir $x$ vektöründen söz eder. Sıfır uzayı özelliği bütün $k$-seyrek vektörlerden söz eder ve bu nedenle onu kontrol etmek zordur. Tanım, $N - m$ boyutlu bir uzaydaki her yönü ve $k$ indislik her kümeyi sorar. Özelliği gerektiren ve bir matris sınıfı için ispatlayabileceğimiz bir koşula ihtiyacımız var.

::: check chk:cpsr-null-space
1. Neden hiçbir $1 \times 2$ matrisin $1$ mertebeli sıfır uzayı özelliği olamaz?
2. $N > m$ için $k$ mertebeli sıfır uzayı özelliğinin $\operatorname{spark}(A) > 2k$'yi gerektirdiğini gösterin.
3. $A$'nın sıfır uzayını $(1, 1, 1, 1, 1)$ geriyor. $A$'nın hangi mertebeler için özelliği vardır?
:::

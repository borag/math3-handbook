---
title: Tek türlü varlık
source: content/F1-proofs/02-quantifiers/05-unique-existence.md
source_hash: "fb94a362"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2x + 1 = 7$ denkleminin $\mathbb{R}$ içinde bir çözümü vardır: $x = 3$. Daha fazlası da doğrudur: tek bir çözümü vardır. $x^2 = 4$ denkleminin de $\mathbb{R}$ içinde bir çözümü vardır ama iki tanedir. Matematik sık sık “tek bir” demek zorundadır, örneğin bir denklemin çözümünden ya da en büyük elemandan, yalnızca bir tane varmış gibi söz ederken. @sec:for-all-there-exists kısmındaki iki niceleyici bunu söyleyebilir.

::: definition def:unique-existence (Tek türlü varlık)
$P(x)$, bir $D$ tanım kümesi üzerinde bir yüklem olsun. “$P(x)$ olacak şekilde tek bir $x$ vardır” diye okunan $\exists! \, x \, P(x)$ önermesi şu anlama gelir:
$$ \exists x \, \bigl( P(x) \wedge \forall y \, (P(y) \Rightarrow y = x) \bigr) . $$
$P$'nin doğruluk kümesinde tek bir nesne varsa bu önerme doğrudur. Bu önermeye, $P(x)$ olacak şekilde bir $x$'in **tek türlü varlık** (unique existence) önermesi diyoruz.
:::

::: lean def:unique-existence
:::

Tanımın iki parçası vardır. Tanık $x$, $P$ özelliğine sahiptir ve $P$ özelliğine sahip her $y$, $x$'e eşittir. Yani özelliğe sahip bir nesne vardır ve ikincisi yoktur. @fig:quant-unique-point içindeki resim, bir doğruluk kümesi için ortaya çıkabilecek üç durumu gösterir: hiç nesne yok, tek bir nesne var ve birden fazla nesne var.

::: figure fig:quant-unique-point {fig=f1-unique-point width=1}
Sayı doğrusu üzerinde üç yüklem ve işaretlenmiş doğruluk kümeleri. (a) $x^2 = -1$: hiç nokta yok, bu yüzden $\exists$ ve $\exists!$ doğru değildir. (b) $2x + 1 = 7$: tek bir nokta var, bu yüzden $\exists!$ doğrudur. (c) $x^2 = 4$: iki nokta var, bu yüzden $\exists$ doğru, $\exists!$ yanlıştır.
:::

## Varlık ve teklik

$\exists! \, x \, P(x)$ önermesinin ispatı iki adımdan oluşur ve bunları ayrı yazmak en iyisidir.

1. Varlık: $P(a)$ olacak şekilde bir $a$ bulun.
2. Teklik: $P(b)$ ve $P(c)$ önermelerinin ikisinin de doğru olduğunu varsayın ve $b = c$ olduğunu ispatlayın.

İkinci adım, tanımın ikinci bir biçimini kullanır: $\exists! \, x \, P(x)$ ile aşağıdaki önerme aynı doğruluk değerine sahiptir:
$$ \exists x \, P(x) \; \wedge \; \forall b \, \forall c \, \bigl( P(b) \wedge P(c) \Rightarrow b = c \bigr) . $$
Birinci parça, özelliğe sahip en az bir nesne olduğunu söyler. İkinci parça, özelliğe sahip iki nesnenin her zaman aynı nesne olduğunu söyler, yani en çok bir nesne vardır. İki biçimin denk olduğunu @exr:quant-unique-forms alıştırmasında ispatlarsınız.

::: example ex:quant-unique-linear (Tek bir çözüm)
$\exists! \, x \in \mathbb{R}, \; 2x + 1 = 7$ önermesini ispatlayalım.

1. Varlık: $x = 3$ için $2 \cdot 3 + 1 = 7$ olur.
2. Teklik: $2b + 1 = 7$ ve $2c + 1 = 7$ olsun. O zaman $2b + 1 = 2c + 1$ olur, buradan $2b = 2c$ ve $b = c$ bulunur.

Demek ki denklemin tek bir gerçek çözümü vardır.
:::

::: example ex:quant-unique-domain (Tanım kümesi yine belirleyicidir)
$\exists! \, x \in \mathbb{R}, \; x^2 = 4$ önermesi yanlıştır, çünkü 2 ve $-2$ iki farklı çözümdür. $\exists! \, x \in \mathbb{N}, \; x^2 = 4$ önermesi doğrudur. Varlık: $2^2 = 4$. Teklik: $b, c \ge 0$ olmak üzere $b^2 = 4$ ve $c^2 = 4$ ise $(b - c)(b + c) = b^2 - c^2 = 0$ olur. Yani $b = c$ veya $b + c = 0$ olur. İkinci durumda ikisi de negatif olmadığı için $b = c = 0$ olur.
:::

## “Tek bir” değil

$\exists! \, x \, P(x)$ önermesinin değillemesi, ikinci biçimden ve bu bölümün kurallarından çıkar. Değilleme şunu söyler: $P(x)$ olacak şekilde hiçbir $x$ yoktur veya $P(b)$ ve $P(c)$ olacak şekilde $b \ne c$ olan iki farklı nesne vardır. Bunlar @fig:quant-unique-point içindeki resmin (a) ve (c) parçalarıdır. Bir denklemin çözüm sayısının tam olarak bir olmadığını göstermek için ya hiç çözümü olmadığını gösterirsiniz ya da iki çözüm bulursunuz.

Varlık olmadan teklik de sık görülen bir önermedir. “$P(x)$ olacak şekilde en çok bir $x$ vardır” önermesi, ikinci biçimin birinci parçası olmadan yalnızca ikinci parçasıdır: $\forall b \, \forall c, \; P(b) \wedge P(c) \Rightarrow b = c$. Doğruluk kümesi (a) parçasındaki gibi boşsa bu önerme doğrudur.

::: pitfall pit:quant-uniqueness-one-solution (Teklik ikinci bir örnek değildir)
Tekliği ispatlamak için ikinci bir tahminin tutmadığını kontrol etmek yetmez. $x = 4$'ün $2x + 1 = 7$ denklemini sağlamaması, $x = 3.5$ ya da $x = \pi$ hakkında hiçbir şey söylemez. Hiçbir değer varsaymadan, $b$ ve $c$ gibi iki keyfî çözüm almalı ve $b = c$ olduğunu ispatlamalısınız.
:::

::: check chk:quant-unique
1. $\exists! \, x \in \mathbb{R}, \; 5x - 2 = 13$ önermesini ispatlayın.
2. $\exists! \, x \in \mathbb{Z}, \; x^2 < 1$ önermesi doğru mu? $\exists! \, x \in \mathbb{Z}, \; x^2 < 2$ önermesi doğru mu?
3. $\exists! \, n \in \mathbb{N}, \; P(n)$ önermesinin yanlış olmasının ne anlama geldiğini sözle yazın.
:::

---
title: Açık kümeler, kapalı kümeler ve yakınsaklık
source: content/N3-real-analysis/02-open-closed/index.md
source_hash: "968740a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de $(0, 1)$ açık aralığı ile $[0, 1]$ kapalı aralığı farklı davranır. $[0, 1]$ üzerinde sürekli bir fonksiyonun en büyük değeri vardır, ama $(0, 1)$ üzerinde $f(x) = 1/x$ fonksiyonunun en büyük değeri yoktur. $[0, 1]$ içindeki yakınsak bir dizinin limiti $[0, 1]$ içindedir, ama $(0, 1)$ içindeki $1/n$ dizisi aralığın dışındaki $0$'a yakınsar. Fark uç noktalardadır. $(0, 1)$ aralığının her noktasının, aralığın içinde her iki yanında da yer vardır. $[0, 1]$ ise kendi dizilerinin limitlerini içinde tutar.

::: figure fig:mtop-opening {fig=n3-mtop-opening width=0.7}
Düzlemin bir $U$ açık kümesi. Her $x$ noktasının çevresinde, $U$ içinde kalan bir $B(x, r)$ yuvarı vardır. $U$'nun kenarı yakınında yarıçap küçük olmalıdır ve kenarın bir noktası $U$ içinde değildir.
:::

Bu bölüm bu iki fikri her metrik uzayda kesin hâle getirir. @fig:mtop-opening içindeki resimde olduğu gibi, bir kümenin her noktası küme içinde kalan bir yuvarın merkeziyse küme açıktır. Bir küme, dizilerinin limitlerini içeriyorsa kapalıdır. Bu iki sözcükle birlikte bir kümenin yığılma noktaları, içi, kapanışı ve sınırı, yoğun kümeler ve ayrılabilir uzaylar gelir. İspatların çoğu yalnızca yuvarları ve üçgen eşitsizliğini kullanır, bu yüzden her metrik uzayda geçerlidir. Bölüm 1'in örnekleri düzlemin nerede iyi bir kılavuz olmadığını gösterir. Ayrık metrikte her küme hem açık hem kapalıdır ve $\ell^\infty$ içinde birbirine uzaklığı 1 olan sayılamaz çoklukta nokta vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir metrik uzayın bir kümesinin açık mı, kapalı mı, ikisi birden mi yoksa hiçbiri mi olduğuna yuvarlarla ya da dizilerle karar vermek;
- bir metrik uzayda limitleri ispatlamak ve $\ell^\infty$ içindeki yakınsaklığı her koordinatın yakınsaklığıyla karşılaştırmak;
- bir kümenin yığılma noktalarını, yalıtılmış noktalarını, içini, kapanışını ve sınırını bulmak;
- bir kümenin yoğun olduğunu ispatlamak ve bir uzayın ayrılabilir olup olmadığına karar vermek;
- iki metriğin denk olup olmadığına karar vermek ve bir metriğin kurallarını bilgisayarda test etmek;
- bir alt uzayın açık ve kapalı kümelerini bulmak.

## Ön koşullar

Bölüm 1'den metrik uzayları, yuvarları, alt uzayları, bir kümeye uzaklığı ve $\ell^1$, $\ell^\infty$, $B(X)$ ile $C[a, b]$ uzaylarını bilmeniz gerekir (@def:ms-metric-space, @def:ms-ball, @def:ms-subspace-metric, @def:ms-distance-to-set, @def:ms-sequence-spaces). N1'den dizilerin limitlerini ve alt dizileri (@def:sequence-limit, @def:subsequence), $\mathbb{Q}$ kümesinin yoğunluğunu (@thm:reals-rationals-dense) ve Weierstrass yaklaşım teoremini (@thm:weierstrass-approximation) bilmeniz gerekir. F1'den tümleyenleri ve kümeler ailesi için De Morgan kurallarını (@def:complement, @prop:sets-de-morgan-families), sayılabilir kümeleri (@def:countable, @prop:card-countable-union) ve köşegen yöntemini (@thm:cantor-diagonal) bilmeniz gerekir.

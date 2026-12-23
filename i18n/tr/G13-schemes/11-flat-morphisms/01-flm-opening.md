---
title: "Hangi aileler iyidir"
source: content/G13-schemes/11-flat-morphisms/01-flm-opening.md
source_hash: "f21fe8a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki halka ailesi

@fig:flm-opening içindeki iki aileyi fonksiyon halkalarıyla karşılaştırıyoruz. $k$ bir cisim olsun.

Hiperboller ailesi $\mathbb{A}^2_k \to \mathbb{A}^1_k$, $(x, y) \mapsto xy$ morfizmasıdır. Halkası, $t = xy$ ile $A = k[t]$ üzerinde bir modül olan $B = k[x, y]$'dir. @eq:flt-xy-basis gereğince bu modül serbesttir ve tabanı şudur:
$$ 1,\ x,\ x^2,\ \dots,\ y,\ y^2,\ \dots . $$ {#eq:flm-xy-basis}
$t = c$ üzerindeki lifin halkası $k[x, y]/(xy - c)$'dir ve $k$ üzerinde aynı tabana sahiptir. Bu, lifin pürüzsüz tek bir eğri olduğu $c \neq 0$ için de, iki doğru olduğu $c = 0$ için de geçerlidir. Tek bir lif üzerindeki bir fonksiyon sonlu bir $\sum a_ix^i + \sum b_jy^j$ toplamıdır. $a_i$ ve $b_j$'ler $t$'ye bağlıysa bu, bütün lifler üzerinde bir fonksiyondur. $t = 0$'da hiçbir fonksiyon ortaya çıkmaz ve hiçbiri kaybolmaz.

Patlatmanın, koordinatları $x$ ve $u$ olan ve düzleme $(x, u) \mapsto (x, xu)$ dönüşümüyle giden bir haritası vardır. Halkası olan $k[x, u]$, $y = xu$ ile $k[x, y]$ üzerinde bir modüldür. $1$ ve $u$ fonksiyonları şu bağıntıyı sağlar:
$$ y \cdot 1 - x \cdot u = 0 . $$ {#eq:flm-blow-up-relation}
$a \neq 0$ olan bir $(a, b)$ noktası üzerinde bu, $u$'nun $b/a$ sabiti olduğunu söyler. Orijin üzerinde $0 = 0$ der ve orada $u$ bir doğru üzerinde serbestçe hareket eder. Demek ki orijin üzerindeki lifin komşularından daha çok fonksiyonu vardır: $1, u, u^2, \dots$ bağımsız olur. Bağıntının katsayıları orijinde sıfır olur ve bağıntı, bu kusuru taşımayan daha basit bağıntılardan gelmez. Denklem ölçütü (A7, @thm:flt-equational), bir modülün ancak ve ancak bu hiçbir zaman olmuyorsa düz olduğunu söyler.

## Daha çok ve daha az nokta

::: example ex:flm-small (Dört küçük aile)
1. $k[t]$ üzerinde $B = k[t, y]/(ty)$ olsun. $t = c$ üzerindeki lif $\operatorname{Spec} k[y]/(cy)$'dir: $c \neq 0$ için tek bir nokta, $c = 0$ için bir doğru. $y$ fonksiyonu $t = 0$'dan uzakta $0$'dır, $t = 0$'da ise $0$ değildir. $t \cdot y = 0$ olduğundan $B$'nin burulması vardır ve $B$ düz değildir.
2. $B = k[t, x]/(x^2 - t)$ olsun. $c \neq 0$ için, karakteristik $2$ değilse ve $c$ bir kare ise, lifin $\pm\sqrt{c}$ olmak üzere iki noktası vardır. $c = 0$ için tek bir noktası vardır. Ama $B$, $k[t]$ üzerinde $1, x$ tabanıyla serbesttir. $0$ üzerindeki lif $\operatorname{Spec} k[x]/(x^2)$'dir, yani halkasının boyutu $2$ olan bir noktadır. Demek ki yine iki nokta sayılır.
3. @ex:aff-half-fibres içindeki gibi, $\mathbb{Z}$ üzerinde $B = \mathbb{Z}[1/2]$ olsun. $2$'den farklı her asal üzerindeki lif tek bir noktadır, $2$ üzerindeki lif ise boştur. $B$, $\mathbb{Z}$'nin bir yerelleştirmesidir, dolayısıyla düzdür (@prop:flt-limits).
4. $B = \mathbb{Z}[x]/(6x)$ olsun. $2$ ve $3$ asalları üzerinde lif bir doğrudur, $\operatorname{Spec}\mathbb{Z}$'nin öteki bütün noktaları üzerinde ise tek bir noktadır. $x$ elemanı burulma elemanıdır ve $B$ düz değildir.
:::

Düz bir aile nokta yitirebilir: üçüncü örnekte $p$ üzerindeki $x = 1/2$ noktası, $p = 2$ için sonsuza gider. @sec:aff-fibres kısmında, dereceleriyle sayılan noktaların sayısı, sonlu ranklı serbest bir cebir için sabitti. Düzlük bunu vermez. Özel bir nokta üzerinde bir şeyin *ortaya çıkmasını* yasaklar. Sonlu düz bir morfizma için hiçbir şey sonsuza gidemez ve sayı sabittir (@exr:flm-degree).

::: check chk:flm-opening
1. $x^3y^2 + xy + y^4$'ü, katsayıları $k[t]$'de olmak üzere, @eq:flm-xy-basis tabanında yazın.
2. $k[x, y]/(xy - c)$ halkası hangi $c$'ler için bir tamlık bölgesidir? Düzlük farkı görür mü?
3. $k[t, x]/(tx - 1)$, $k[t]$ üzerinde düz müdür? Hangi lifler boştur?
4. $k[t, x]/(t^2x - t)$'nin, $k[t]$ üzerinde, sıfırdan farklı bir burulma elemanını bulun.
:::

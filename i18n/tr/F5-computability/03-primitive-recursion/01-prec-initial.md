---
title: "Başlangıç fonksiyonları ve bileşke"
source: content/F5-computability/03-primitive-recursion/01-prec-initial.md
source_hash: "d8fc3f01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yazmaç programı bir komut listesidir ve anlamı bir çalışmadır. Bir algoritmayı anlatmanın başka bir yolu daha var: bir bakışta hesaplanabilen birkaç fonksiyon vermek ve eskilerden yenilerini kuran birkaç kural vermek. Her kural, eski fonksiyonlar için bir algoritmayı yeni fonksiyon için bir algoritmaya çevirir. Sonlu bir kural uygulaması listesi bir fonksiyonu üretiyorsa, fonksiyon bu sınıfa aittir. Böyle bir liste de bir programdır ama bir makine değil, bir tanımdır. Yazmacı, durumu ve zamanı yoktur.

Bu bölümde her fonksiyon tamdır, argümanları ve değerleri $\mathbb{N}$ içindedir ve en az bir argümanı vardır. $x$ ile $(x_1, \dots, x_k)$ argüman demetini, $\max x$ ile de $x_1, \dots, x_k$ içindeki en büyük sayıyı gösteririz.

::: definition def:prec-initial (Başlangıç fonksiyonları ve bileşke)
**Başlangıç fonksiyonları** (initial functions) şunlardır:

1. $\operatorname{zero}(x) = 0$ olan sıfır fonksiyonu $\operatorname{zero} \colon \mathbb{N} \to \mathbb{N}$;
2. $\operatorname{succ}(x) = x + 1$ olan ardıl $\operatorname{succ} \colon \mathbb{N} \to \mathbb{N}$;
3. $1 \le i \le k$ için, $\operatorname{proj}^k_i(x_1, \dots, x_k) = x_i$ olan izdüşüm $\operatorname{proj}^k_i \colon \mathbb{N}^k \to \mathbb{N}$.

$l, k \ge 1$ olsun, $g \colon \mathbb{N}^l \to \mathbb{N}$ ve $f_1, \dots, f_l \colon \mathbb{N}^k \to \mathbb{N}$ olsun. $g \circ (f_1, \dots, f_l)$ [[composition]]si, şu koşulu sağlayan $h \colon \mathbb{N}^k \to \mathbb{N}$ fonksiyonudur:
$$ h(x) = g(f_1(x), \dots, f_l(x)). $$
:::

::: lean def:prec-initial
:::

$l = 1$ için bu, F1'deki $g \circ f_1$ bileşkesidir. Her başlangıç fonksiyonu birkaç satırlık bir yazmaç programıyla hesaplanır ve @prop:rgm-macro programları birleştirir. Bu yüzden başlangıç fonksiyonlarından bileşkeyle kurulan her fonksiyon hesaplanabilirdir.

## Bileşke ne yapar

İzdüşümler işe yaramaz görünür ama bileşkeyle birlikte argümanların yerini değiştirir. $g \colon \mathbb{N}^2 \to \mathbb{N}$ olsun. O zaman şunlar olur:
$$ \begin{gathered} g \circ (\operatorname{proj}^2_2, \operatorname{proj}^2_1)(x, y) = g(y, x), \quad g \circ (\operatorname{proj}^1_1, \operatorname{proj}^1_1)(x) = g(x, x), \\ g \circ (\operatorname{proj}^3_1, \operatorname{proj}^3_3)(x, y, z) = g(x, z). \end{gathered} $$
Demek ki argümanların yerini değiştirebilir, bir argümanı tekrarlayabilir ve fonksiyonun yok saydığı argümanlar ekleyebiliriz. Bundan sonra bunu izdüşümleri yazmadan yaparız ve örneğin $h(x, y, z) = g(x, z)$ yazarız.

Sabitler sıfırdan ve ardıldan gelir. $k$ argümanlı $c$ sabit fonksiyonu şudur:
$$ \underbrace{\operatorname{succ} \circ \cdots \circ \operatorname{succ}}_{c} \circ \operatorname{zero} \circ \operatorname{proj}^k_1 . $$
Onu da $c$ diye yazarız.

Bileşke tek başına fazla ileri gitmez. Başlangıç fonksiyonlarından bileşkeyle kurulan her fonksiyon bir $c$ sabitidir ya da $x_i + c$ biçimindedir. Bunu kuruluş üzerinden tümevarımla görürüz: başlangıç fonksiyonları bu biçimlerdedir ve bu tür fonksiyonları böyle bir fonksiyonun içine koymak yine böyle bir fonksiyon verir. $x + y$ toplamı iki biçimden hiçbirinde değildir. @sec:prec-recursion içindeki ikinci kural bir döngüdür.

## Terimler

Sınıftan bir fonksiyon birçok biçimde kurulabilir ve algoritma, fonksiyon değil kuruluş biçimidir. Bu yüzden biçimlere ad veririz. Bir *terim*, sonlu bir ağaçtır: bir yaprak $\operatorname{zero}$, $\operatorname{succ}$ ya da bir $\operatorname{proj}^k_i$ izdüşümüdür ve bir iç düğüm, çocuklarına bir kural uygular. Her terimin bir aritesi vardır: gösterdiği fonksiyonun argüman sayısı. Bir düğüm ancak çocuklarının aritesi kurala uyuyorsa iyi kurulmuştur. Bileşke için $g, f_1, \dots, f_l$ çocuklarının aritesi $l, k, \dots, k$ olmalıdır.

Go paketi bir terimi, türü ve çocuk listesi olan bir yapı olarak saklar ve onu `Zero`, `Succ`, `Proj`, `Comp`, `Rec` ve `Rec0` fonksiyonlarıyla kurar. `Arity` yöntemi, terim iyi kurulmamışsa $-1$ döndürür. Terimler sonlu simge listeleridir, bu yüzden Bölüm 1'deki programların @prop:rgm-numbering içinde numaralandığı gibi numaralanabilir. @sec:prec-diagonal bu numaralamayı kullanır.

::: check chk:prec-initial
1. $(x, y, z) \mapsto y$ fonksiyonunu ve iki argümanlı $2$ sabitini başlangıç fonksiyonlarının bileşkeleri olarak yazın.
2. $h = \operatorname{succ} \circ (\operatorname{succ} \circ \operatorname{proj}^2_2)$ olsun. $h(5, 7)$ kaçtır?
3. $(x, y) \mapsto x + y$ fonksiyonu neden yalnızca bileşkeyle başlangıç fonksiyonlarından kurulamaz?
:::

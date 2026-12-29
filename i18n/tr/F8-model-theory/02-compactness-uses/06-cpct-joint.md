---
title: Aynı anda iki teori
source: content/F8-model-theory/02-compactness-uses/06-cpct-joint.md
source_hash: "7b494049"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $\mathfrak{A}$ yapısının iki elemanter genişlemesi var ve her biri istediğimiz bir şeyi ekliyor. Tek bir elemanter genişleme ikisini de içerebilir mi? Farklı dillerdeki iki teorinin modelleri varsa ortak bir modelleri ne zaman vardır?

## Elemanter amalgamlama

::: theorem thm:cpct-amalgamation (Elemanter amalgamlama)
$\mathfrak{M}$ ve $\mathfrak{N}$ $\mathcal{L}$-yapıları, $A$ da $M$'nin ve $N$'nin bir alt kümesi olsun ve her $\varphi(x)$ $\mathcal{L}$-formülü ile $A$ içindeki her sonlu $a$ sıralısı için
$$ \mathfrak{M} \models \varphi(a) \iff \mathfrak{N} \models \varphi(a) $$
geçerli olsun. O zaman $\mathfrak{N}$'nin bir $\mathfrak{K}$ elemanter genişlemesi ve bütün $a \in A$ için $g(a) = a$ olan bir $g \colon \mathfrak{M} \to \mathfrak{K}$ elemanter gömmesi vardır. Özel olarak bu, $A$ kümesi $\mathfrak{M}$ ve $\mathfrak{N}$'nin ortak bir elemanter alt yapısının evreniyse geçerlidir.
:::

::: proof
Varsayım, $A$'nın $N$ içine içerme dönüşümünün $\mathfrak{M}$'den $\mathfrak{N}$'ye bir kısmi elemanter dönüşüm olduğunu söyler (@def:mstr-partial-elementary). Demek ki @thm:mstr-extend-map $\mathfrak{K}$ ve $g$'yi verir. Yöntemin dört adımı o teoremin ispatındadır. $\mathfrak{A} \preccurlyeq \mathfrak{M}$ ve $\mathfrak{A} \preccurlyeq \mathfrak{N}$ ise denkliğin iki yanı da $\mathfrak{A} \models \varphi(a)$ der.
:::

@fig:cpct-amalgam teoremi en çok kullandığımız biçimi gösterir. İçerme dönüşümleri yerine $\mathfrak{A}$'nın gömmeleri verilmişse elemanları yeniden adlandırın.

::: figure fig:cpct-amalgam {fig=f8-cpct-amalgam width=0.6}
Ortak bir $\mathfrak{A}$ elemanter alt yapısı için kare. Dört okun hepsi elemanter gömmedir ve $\mathfrak{A}$'dan $\mathfrak{K}$'ye giden iki yol aynı dönüşümdür. Resim, $\mathfrak{M}$ ve $\mathfrak{N}$'nin $\mathfrak{A}$ dışındaki hangi elemanlarının aynı görüntüyü aldığını söylemez.
:::

::: example ex:cpct-amalgams (Bir boşluk, üç amalgam)
$\mathfrak{A} = (\mathbb{Q}, <)$ olsun. $\mathfrak{M}$, $\mathbb{Q} \cup \{s\}$ üzerindeki, $\mathfrak{N}$ de $\mathbb{Q} \cup \{t\}$ üzerindeki sıralama olsun; burada hem $s$ hem $t$, $q \leq 0$ ya da $q^2 < 2$ olan $q$ rasyonel sayılarının üstünde, bütün öbürlerinin altındadır. Üçü de $\operatorname{DLO}$'nun modelleridir ve @thm:dfn-dlo-qe gereğince $\mathfrak{M}$ ve $\mathfrak{N}$, $\mathfrak{A}$'nın elemanter genişlemeleridir. Bir $\mathfrak{K}$ amalgamında $g(s) = t$ olabilir. Ama $g(s) < t$ ve $t < g(s)$ de olanaklıdır; örneğin $s$ ile $t$ arasında daha fazla nokta bulunan $\mathbb{Q} \cup \{s\} \cup \{t\}$ içinde. Demek ki $\mathfrak{K}$ tek değildir.
:::

## İki dil

Şimdi $\mathcal{L}_1$ ve $\mathcal{L}_2$, ortak kısmı $\mathcal{L}_0 = \mathcal{L}_1 \cap \mathcal{L}_2$ olan iki dil olsun. Bir $\mathcal{L}_1$-yapısı ile bir $\mathcal{L}_2$-yapısı arasındaki bir gömme yalnızca ortak sembollere uyabilir. Bir dönüşüm, $\mathcal{L}_0$'a indirgemeler arasında elemanter ise ona *$\mathcal{L}_0$-elemanter* deriz.

::: lemma lem:cpct-two-languages (İki dil arasında bir adım)
$\mathfrak{M}$ bir $\mathcal{L}_1$-yapısı ve $\mathfrak{N}$ bir $\mathcal{L}_2$-yapısı olsun. $A \subseteq M$ olsun ve $f \colon A \to N$, $\mathcal{L}_0$'a indirgemeler arasında bir kısmi elemanter dönüşüm olsun. O zaman $\mathfrak{N}$'nin, $\mathcal{L}_2$ dilinde bir $\mathfrak{N}'$ elemanter genişlemesi ve $f$'yi genişleten bir $g \colon M \to N'$ $\mathcal{L}_0$-elemanter dönüşümü vardır.
:::

::: proof
@thm:mstr-extend-map ispatını yineler ve dillere bakarız.

*Adım 1.* $b \in N$ için $c_b$ sabitlerini alın. $m \in M \setminus A$ için yeni bir $d_m$ sabiti alın, $m \in A$ için $d_m$, $c_{f(m)}$ olsun.

*Adım 2.* $\Sigma$, $\mathfrak{N}$'nin $\mathcal{L}_2$ dilindeki elemanter diyagramını ve $\varphi(x)$ bir $\mathcal{L}_0$-formülü ve $m$, $M$ içinde $\mathfrak{M} \models \varphi(m)$ olan bir sıralı olmak üzere bütün $\varphi(d_m)$ cümlelerini içersin.

*Adım 3.* Sonlu bir parçadaki ikinci türden cümlelerin tümel evetlemesi, $\psi$ bir $\mathcal{L}_0$-formülü olmak üzere $\psi(d_a, d_e)$'dir. Burada $a$, $A$ içindedir; $e$'nin elemanları da $A$ dışındaki farklı elemanlardır.

*Adım 4.* $\mathfrak{M} \models \exists y \, \psi(a, y)$ olur. Bu, $\mathcal{L}_0$'ın bir formülüdür, dolayısıyla $\mathfrak{N} \models \exists y \, \psi(f(a), y)$. $N$ içindeki bir tanık $d_e$ sabitlerinin değerlerini verir ve $\mathfrak{N}_N$ bu değerlerle sonlu parçayı sağlar.

Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. $\mathcal{L}_2$'ye indirgemesini $\mathfrak{N}$'nin bir $\mathfrak{N}'$ elemanter genişlemesi olarak alabiliriz; $g(m)$ de $d_m$'nin değeridir. $\Sigma$ her $\mathcal{L}_0$-formülü için $\varphi(d_m)$'yi ya da $\neg \varphi(d_m)$'yi içerdiğinden $g$ $\mathcal{L}_0$-elemanterdir.
:::

::: theorem thm:cpct-robinson (Robinson ortak tutarlılık teoremi)
$T_1$ bir $\mathcal{L}_1$-teorisi, $T_2$ bir $\mathcal{L}_2$-teorisi olsun ve her birinin bir modeli bulunsun. $T_0$, $\mathcal{L}_0 = \mathcal{L}_1 \cap \mathcal{L}_2$ dilinde, $T_1 \models T_0$ ve $T_2 \models T_0$ olan tam bir teori olsun. O zaman $T_1 \cup T_2$'nin bir modeli vardır.
:::

::: proof
$\mathfrak{M}_0$, $T_1$'in bir modeli; $\mathfrak{N}_0$, $T_2$'nin bir modeli olsun. $\mathcal{L}_0$'a indirgemeleri tam olan $T_0$ teorisinin modelleridir. Demek ki aynı cümleleri sağlarlar ve aralarındaki boş dönüşüm kısmi elemanterdir. @lem:cpct-two-languages lemmasını sırayla iki yönde de kullanırız.

Lemma, $\mathcal{L}_2$ dilinde bir $\mathfrak{N}_1 \succcurlyeq \mathfrak{N}_0$ elemanter genişlemesi ve bir $g_0 \colon M_0 \to N_1$ $\mathcal{L}_0$-elemanter dönüşümü verir. $g_0$'ın tersi, $\mathcal{L}_0$ için, $N_1$'in $g_0(M_0)$ alt kümesinden $M_0$'a bir kısmi elemanter dönüşümdür. Demek ki $\mathcal{L}_1$ dilinde bir $\mathfrak{M}_1 \succcurlyeq \mathfrak{M}_0$ elemanter genişlemesi ve $m \in M_0$ için $h_0(g_0(m)) = m$ olan bir $h_0 \colon N_1 \to M_1$ $\mathcal{L}_0$-elemanter dönüşümü vardır. Sonra $h_0$'ın tersini bir $g_1 \colon M_1 \to N_2$ dönüşümüne genişletiriz ve böyle süreriz:
$$ M_0 \xrightarrow{g_0} N_1 \xrightarrow{h_0} M_1 \xrightarrow{g_1} N_2 \xrightarrow{h_1} M_2 \to \cdots , \qquad h_i(g_i(m)) = m , \quad g_{i + 1}(h_i(n)) = n . $$

$\mathfrak{M}_i$'ler $\mathcal{L}_1$ dilinde, $\mathfrak{N}_i$'ler $\mathcal{L}_2$ dilinde bir elemanter zincir oluşturur. $\mathfrak{M}$ ve $\mathfrak{N}$ birleşimleri olsun. @thm:mstr-elementary-chain gereğince $\mathfrak{M}$, $T_1$'in bir modeli ve $\mathfrak{N}$, $T_2$'nin bir modelidir. $m \in M_i$ için $g_{i + 1}(m) = g_{i + 1}(h_i(g_i(m))) = g_i(m)$ olur. Demek ki $g_i$'ler birlikte tek bir $g \colon M \to N$ dönüşümüdür. Bu dönüşüm örtendir, çünkü $n \in N_{i + 1}$, $g_{i + 1}$'in $h_i(n)$'deki değeridir. Her $g_i$ birebirdir ve $\mathcal{L}_0$'ın sembollerini korur. Demek ki $g$, $\mathcal{L}_0$'a indirgemeler arasında bir izomorfizmadır.

Şimdi $\mathcal{L}_2$'nin $\mathcal{L}_1$ içinde olmayan her sembolüne $M$ üzerinde, $N$ üzerindeki anlamını $g^{-1}$ ile taşıyarak verin. Sonuç, $\mathcal{L}_1 \cup \mathcal{L}_2$ için bir yapıdır. $\mathcal{L}_1$'e indirgemesi $\mathfrak{M}$'dir, $\mathcal{L}_2$'ye indirgemesi de $g$ ile $\mathfrak{N}$'ye izomorftur. Demek ki $T_1 \cup T_2$'nin bir modelidir.
:::

Tek tek $g_i$ dönüşümleri örten olmak zorunda değildir. Birleşimi örten kılan yalnızca iki zincir arasındaki ileri geri adımlardır.

::: example ex:cpct-not-complete (Ortak teori tam olmalıdır)
$T_1$, $\{P\}$ dilinde, $P$'nin tam olarak bir elemanı olduğunu ve $P$'nin dışında tam olarak bir eleman olduğunu söylesin. $T_2$, $\{Q\}$ dilinde, $Q$'nun tam olarak bir elemanı olduğunu ve dışında tam olarak iki eleman olduğunu söylesin. Ortak dilde yalnızca eşitlik vardır. İki teorinin de modelleri vardır ve $T_0 = \emptyset$ ikisinden de çıkar. Ama ikisinin ortak bir modelinin hem iki hem üç elemanı olurdu. $T_0$ teorisi tam değildir: eleman sayısına karar vermez.
:::

::: check chk:cpct-joint

1. @thm:cpct-robinson ispatında $\mathfrak{N}_0 \preccurlyeq \mathfrak{N}_1$ hangi dildedir? $\mathcal{L}_0$ neden yetmez?
2. $\mathcal{L}_1 = \mathcal{L}_2$ olsun. @thm:cpct-robinson ne söyler?
3. $T_1$ ve $T_2$, $P$ ve $Q$ farklı semboller olmak üzere, $\{P\}$ ve $\{Q\}$ dillerinde sonsuz modelleri olan teoriler olsun. Ortak bir modelleri var mıdır?
:::

---
title: Doygun modeller
source: content/F8-model-theory/07-types-saturation/05-mtyp-saturated.md
source_hash: "aebe2105"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rasyonel doğru $\sqrt{2}$'deki kesimi atlar, gerçek doğru ise onu gerçekler. Doygun bir model, modele göre küçük olan her küme üzerindeki her tipi gerçekleyen bir modeldir.

## Tanım

::: definition def:mtyp-saturated (Doygun model)
$\kappa$ sonsuz bir kardinal ve $\mathfrak{M}$ bir $\mathcal{L}$-yapısı olsun.

1. $\lvert A \rvert < \kappa$ olan her $A \subseteq M$ için her $p \in S_1(A)$ $\mathfrak{M}$ içinde gerçekleniyorsa $\mathfrak{M}$ *$\kappa$-doygundur*.
2. $\lvert A \rvert < \lvert M \rvert$ olan her $A \subseteq M$ için her $p \in S_1(A)$ $\mathfrak{M}$ içinde gerçekleniyorsa $\mathfrak{M}$ bir **doygun model**dir (saturated model).
:::

Sonsuz bir $\mathfrak{M}$ için ikinci koşul $\mathfrak{M}$'nin $\lvert M \rvert$-doygun olduğunu söyler. Sonlu bir yapı, alt kümelerinin her biri üzerindeki her tipi gerçekler (Alıştırma 4). Demek ki sonlu bir yapı doygundur ve her $\kappa$ için $\kappa$-doygundur; tanım ona hiçbir koşul koymaz. $\kappa$-doygun bir yapı her sonsuz $\lambda \leq \kappa$ için $\lambda$-doygundur. Sayılabilir sonsuz bir yapı, ancak ve ancak $\aleph_0$-doygunsa doygundur. Bölüm 8 böyle modellerin ne zaman var olduğunu sorar.

::: example ex:mtyp-saturated-first (İlk doygun modeller)
*Sonsuz kümeler.* $\mathfrak{M}$ sonsuz bir küme ve $A \subseteq M$, $\lvert A \rvert < \lvert M \rvert$ olsun. @ex:mtyp-sets-spaces gereğince $A$ üzerindeki tipler, $A$'nın elemanlarının tipleri ve $A$ dışındaki bir elemanın $p_A$ tipidir. $M \setminus A \neq \emptyset$ olduğundan bunların her biri gerçeklenir. Demek ki her sonsuz küme doygundur.

*Rasyonel doğru.* $(\mathbb{Q}, <)$ doygundur: büyüklüğü $\aleph_0$'dan küçük olan bir küme sonludur ve Alıştırma 5 gereğince sonlu bir küme üzerindeki her tip $\mathbb{Q}$ içinde gerçeklenir. $\aleph_1$-doygun değildir, çünkü $\mathbb{Q}$ üzerindeki $+\infty$ tipini atlar.

*Ultraçarpımlar.* $\mathcal{L}$ sayılabilir ve $U$ sayılabilir tam olmayan bir ultrafiltre olsun. @thm:ulpr-countable-saturation gereğince $U$ modülünde her ultraçarpım, parametrelerin her sayılabilir kümesi üzerindeki her kısmi tipi gerçekler. Demek ki $\aleph_1$-doygundur. Bölüm 3'ün söz verdiği ad budur.
:::

## Tek değişken yeter

Tanım tek değişkenli tiplerden söz eder. Bunlar sıralılar için ve kısmi tipler için yeterlidir.

::: lemma lem:mtyp-one-variable (Tek değişkenden çok değişkene)
$\mathfrak{M}$ $\kappa$-doygun ve $A \subseteq M$, $\lvert A \rvert < \kappa$ olsun. O zaman her $n \geq 1$ için şunlar geçerlidir:

1. her $p \in S_n(A)$ $\mathfrak{M}$ içinde gerçeklenir;
2. $A$ üzerinde $n$ değişkenli her kısmi tip $\mathfrak{M}$ içinde gerçeklenir.
:::

::: proof
1. $n$ üzerinde tümevarım; $n = 1$ durumu tanımdır. $x = (x_1, \dots, x_n)$ ve bir değişken daha, $y$, olmak üzere $p(x, y) \in S_{n+1}(A)$ olsun. $p'(x)$, $p$'nin $y$'nin serbest olmadığı formüllerinin kümesi olsun. Bu bir kısmi tiptir ve tamdır, dolayısıyla $p' \in S_n(A)$ olur. Tümevarım gereğince bir $b \in M^n$, $p'$'nü gerçekler. Şöyle olsun:
$$ q(y) = \{\psi(b, y) : \psi(x, y) \in p\} , $$
bu, $A \cup \{b_1, \dots, b_n\}$ üzerinde bir formül kümesidir. $q$'nun sonlu bir parçası $\psi_1, \dots, \psi_k \in p$'den gelir ve bunların $\psi$ tümel evetlemesi $p$ içindedir. O zaman $\exists y \, \psi$, $p$ içindedir, çünkü $\psi \wedge \neg \exists y \, \psi$'nin çözümü yoktur. Demek ki $\exists y \, \psi \in p'$ ve $\mathfrak{M} \models \exists y \, \psi(b, y)$ olur. Dolayısıyla $q$ bir kısmi tiptir. Tamdır, çünkü $A \cup \{b_1, \dots, b_n\}$ üzerinde $y$ değişkenindeki her formül, $\chi(x, y)$ $A$ üzerinde olmak üzere $\chi(b, y)$ biçimindedir ve $\chi$ ya da $\neg \chi$, $p$ içindedir. $\kappa$ sonsuz olduğundan $A \cup \{b_1, \dots, b_n\}$ kümesinin büyüklüğü $\kappa$'dan küçüktür. Demek ki bir $c \in M$, $q$'yu gerçekler ve $(b, c)$, $p$'yi gerçekler.

2. @prop:mtyp-realize önermesinden sonra gösterildiği gibi, $A$ üzerindeki her kısmi tip $A$ üzerinde bir tam tipin içindedir. Ona madde 1'i uygulayın.
:::

## Doygun genişlemeler vardır

::: theorem thm:mtyp-saturated-exists (Doygun elemanter genişlemeler)
$\kappa \geq \lvert \mathcal{L} \rvert$ bir kardinal ve $\mathfrak{M}$, $\lvert M \rvert \leq 2^\kappa$ olan bir $\mathcal{L}$-yapısı olsun. O zaman $\mathfrak{M}$'nin $\lvert N \rvert \leq 2^\kappa$ olan $\kappa^+$-doygun bir $\mathfrak{N}$ elemanter genişlemesi vardır.
:::

::: proof
*Bir adım.* $\mathfrak{M}'$, $\lvert M' \rvert \leq 2^\kappa$ olan bir yapı olsun. $I$, $A \subseteq M'$, $\lvert A \rvert \leq \kappa$ ve $p \in S_1^{\mathfrak{M}'}(A)$ olan $(A, p)$ ikililerinin kümesi olsun. Büyüklüğü en çok $\kappa$ olan bir alt küme, $\kappa$'dan bir dönüşümün görüntüsüdür ya da boştur. Demek ki böyle en çok $(2^\kappa)^\kappa + 1 = 2^{\kappa \cdot \kappa} = 2^\kappa$ tane $A$ kümesi vardır (@prop:crd-power-laws). Bunların her biri için $\mathcal{L}(A)$'nın en çok $\kappa$ formülü vardır, dolayısıyla $A$ üzerinde en çok $2^\kappa$ formül kümesi vardır. Dolayısıyla $\lvert I \rvert \leq 2^\kappa \cdot 2^\kappa = 2^\kappa$ olur. @prop:mtyp-realize önermesinin 2. maddesi gereğince $\mathfrak{M}'$'nün, $(A, p) \in I$ olan her $p$'yi gerçekleyen bir $\mathfrak{M}''$ elemanter genişlemesi vardır ve şu geçerlidir:
$$ \lvert M'' \rvert \leq \lvert M' \rvert + \lvert \mathcal{L} \rvert + \lvert I \rvert \leq 2^\kappa . $$

*Zincir.* Sonlu ötesi özyinelemeyle (@thm:tfr-recursion) $\alpha < \kappa^+$ için $\mathfrak{M}_\alpha$'yı tanımlarız. $\mathfrak{M}_0 = \mathfrak{M}$ ve adımla seçilen $\mathfrak{M}_{\alpha + 1} = (\mathfrak{M}_\alpha)''$ olsun. Bir $\lambda$ limiti için $\mathfrak{M}_\lambda$, $\alpha < \lambda$ olan $\mathfrak{M}_\alpha$'ların birleşimi olsun. @thm:mstr-elementary-chain ve tümevarım gereğince $\alpha < \beta$ için $\mathfrak{M}_\alpha \preccurlyeq \mathfrak{M}_\beta$ olur. Her $\mathfrak{M}_\alpha$'nın büyüklüğü en çok $2^\kappa$'dır: bir $\lambda < \kappa^+$ limitinde birleşimin en çok $\lvert \lambda \rvert \leq \kappa$ üyesi vardır, dolayısıyla büyüklüğü en çok $\kappa \cdot 2^\kappa = 2^\kappa$'dır (@thm:crd-union-bound). $\mathfrak{N}$, $\alpha < \kappa^+$ olan bütün $\mathfrak{M}_\alpha$'ların birleşimi olsun. O zaman $\mathfrak{M} \preccurlyeq \mathfrak{N}$ ve $\lvert N \rvert \leq \kappa^+ \cdot 2^\kappa = 2^\kappa$ olur, çünkü @thm:cantor-power-set gereğince $\kappa < 2^\kappa$, dolayısıyla $\kappa^+ \leq 2^\kappa$ olur.

*Doygunluk.* $A \subseteq N$, $\lvert A \rvert \leq \kappa$ ve $p \in S_1^{\mathfrak{N}}(A)$ olsun. Her $a \in A$ bir $M_{\alpha_a}$'nın içindedir. $\alpha_a$'ların kümesinin büyüklüğü en çok $\kappa$'dır ve $\kappa^+$ düzenlidir (@thm:cof-successor-regular). Demek ki küme bir $\alpha < \kappa^+$ ile sınırlıdır ve $A \subseteq M_\alpha$ olur. @rem:mtyp-extension-types gereğince $p \in S_1^{\mathfrak{M}_\alpha}(A)$ olur. Demek ki $\mathfrak{M}_{\alpha + 1}$, $p$'yi gerçekler; $\mathfrak{N}$ de gerçekler.
:::

Zincirin uzunluğu yalnızca $\omega$ olsaydı, sayılabilir bir $A$ kümesi her $M_m$'den bir eleman alabilirdi ve hiçbir $M_m$, $A$'yı içermezdi. $\kappa^+$'nın düzenliliği bunu önler.

::: corollary cor:mtyp-saturated-size (İki sonuç)

1. Her $\mathfrak{M}$ yapısı ve her sonsuz $\kappa$ için $\mathfrak{M}$'nin $\kappa$-doygun bir elemanter genişlemesi vardır.
2. $\kappa \geq \lvert \mathcal{L} \rvert$ ve $2^\kappa = \kappa^+$ olsun. $\lvert M \rvert \leq \kappa^+$ olan her sonsuz $\mathfrak{M}$ yapısının $\kappa^+$ büyüklüğünde doygun bir elemanter genişlemesi vardır.
:::

::: proof
1. $\lambda = \lvert M \rvert + \lvert \mathcal{L} \rvert + \kappa$ olsun. O zaman $\lvert M \rvert \leq \lambda < 2^\lambda$ olur ve @thm:mtyp-saturated-exists $\lambda^+$-doygun bir elemanter genişleme verir. $\kappa < \lambda^+$ olduğundan bu genişleme $\kappa$-doygundur.

2. Teorem, $\lvert N \rvert \leq 2^\kappa = \kappa^+$ olan $\kappa^+$-doygun bir $\mathfrak{N} \succcurlyeq \mathfrak{M}$ verir. $\lvert N \rvert \leq \kappa$ olduğunu varsayalım. $\{x \neq a : a \in N\}$ kümesi, $N$ sonsuz olduğundan, $N$ üzerinde bir kısmi tiptir ve $\lvert N \rvert < \kappa^+$ olur. @lem:mtyp-one-variable gereğince $\mathfrak{N}$ içinde gerçeklenir; bu saçmadır. Demek ki $\lvert N \rvert = \kappa^+$ olur ve $\mathfrak{N}$, $\lvert N \rvert$-doygundur.
:::

Süreklilik hipotezi, $2^\kappa = \kappa^+$'nın $\kappa = \aleph_0$ durumudur. Demek ki süreklilik hipotezi altında, sayılabilir bir dilde büyüklüğü en çok $\aleph_1$ olan her sonsuz yapının $\aleph_1$ büyüklüğünde doygun bir elemanter genişlemesi vardır. Böyle bir hipotez olmadan, verilen bir büyüklükte doygun bir model bulunmayabilir. Uç noktasız $\aleph_1$-doygun bir yoğun sıralama $\mathbb{Q}$'nun bir kopyasını içerir ve onun $2^{\aleph_0}$ kesiminin her birini gerçekler (Alıştırma 6). Demek ki $2^{\aleph_0} > \aleph_1$ ise $\aleph_1$ büyüklüğünde hiçbir uç noktasız yoğun sıralama doygun değildir.

Bölüm 8, tam bir teorinin sayılabilir doygun bir modelinin ancak ve ancak her $S_n(T)$ sayılabilirse var olduğunu gösterir. Bölüm 11, incelediği teoriler için her düzenli sayılamaz büyüklükte doygun modeller verir; Kısım 7.8 doygun cebirsel kapalı cisimleri bulur.

@fig:mtyp-chain ispatın zincirini gösterir.

::: figure fig:mtyp-chain {fig=f8-mtyp-chain width=0.9}
@thm:mtyp-saturated-exists ispatındaki $\kappa^+$ uzunluğunda $\mathfrak{M}_0 \preccurlyeq \mathfrak{M}_1 \preccurlyeq \cdots$ zinciri. $\kappa$ büyüklüğünde bir $A$ kümesi bir $\mathfrak{M}_\alpha$'nın içindedir ve $A$ üzerindeki bir tip $\mathfrak{M}_{\alpha + 1}$ içinde gerçeklenir. Resim $\kappa^+$ adımdan birkaçını ve bir limit adımını gösterir.
:::

::: check chk:mtyp-saturated

1. Boş dilde $\mathbb{N}$ sonsuz kümesi $\aleph_1$-doygun mudur?
2. @thm:mtyp-saturated-exists ispatında $\kappa \geq \lvert \mathcal{L} \rvert$ sınırı nerede kullanılır?
3. $\mathfrak{M}$ $\aleph_0$-doygun olsun. Sonlu bir küme üzerinde iki değişkenli her kısmi tipin $\mathfrak{M}$ içinde gerçeklendiğini gösterin.
:::

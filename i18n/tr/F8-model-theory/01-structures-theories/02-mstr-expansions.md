---
title: Büyüyen diller
source: content/F8-model-theory/01-structures-theories/02-mstr-expansions.md
source_hash: "49e6212a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir formül bir elemandan ancak bir değişkenle ya da bir adla söz edebilir. Bu kısımda, gerek duyduğumuzda dile adlar ekleriz. Sondaki kural, adların ne zaman yeniden kaldırılabileceğini söyler.

## Aynı evren üzerinde daha çok sembol

::: definition def:mstr-expansion (Zenginleştirmeler, indirgemeler ve adlar)
$\mathcal{L} \subseteq \mathcal{L}'$ iki dil olsun. $\mathfrak{M}$ bir $\mathcal{L}$-yapısı, $\mathfrak{M}'$ de aynı evreni olan bir $\mathcal{L}'$-yapısı olsun ve $\mathcal{L}$'nin her sembolü ikisinde de aynı anlamı taşısın. O zaman $\mathfrak{M}'$ yapısına $\mathfrak{M}$'nin $\mathcal{L}'$ diline zenginleştirmesi, $\mathfrak{M}$ yapısına da $\mathfrak{M}'$'nün $\mathcal{L}$ diline indirgemesi denir. Bu iki kavramın tam adları **yapının zenginleştirmesi** (expansion) ve **yapının indirgemesi**dir (reduct).

$A \subseteq M$ olsun. $\mathcal{L}(A)$ dili, $\mathcal{L}$'ye her $a \in A$ için yeni bir $c_a$ sabit sembolü eklenerek elde edilen dildir; farklı elemanların sembolleri farklıdır. $\mathfrak{M}_A$ yapısı, $\mathfrak{M}$'nin $\mathcal{L}(A)$ diline, $c_a$'nın değerinin $a$ olduğu zenginleştirmesidir.
:::

Bir *genişlemenin* daha çok elemanı, bir *zenginleştirmenin* ise aynı elemanlar üzerinde daha çok sembolü vardır. $(\mathbb{R}, +, \cdot, <)$ sıralı cismi $(\mathbb{R}, <)$'nin bir zenginleştirmesi, $(\mathbb{Q}, +, \cdot, <)$'nin ise bir genişlemesidir. Doğruluğun tanımı (@def:fol-satisfaction) yalnızca evreni ve formülde geçen sembolleri kullanır. Demek ki bir $\mathcal{L}$-formülü $\mathfrak{M}'$ içinde $\mathfrak{M}$ içindekiyle aynı şeyi söyler.

Daha çok sembol daha çok tanımlanabilir küme verebilir; geriye daha az otomorfizma ya da aynı otomorfizmalar kalır. @fig:mstr-names içindeki resim bunu iki ad için gösterir.

::: figure fig:mstr-names {fig=f8-mstr-names width=0.95}
Üstte: $(\mathbb{Z}, <)$ sıralaması. 1 birimlik kaydırma her noktayı yerinden oynatır ve bir otomorfizmadır. Altta: aynı sıralama, iki nokta için $c_0$ ve $c_3$ adlarıyla. Kaydırma artık bir otomorfizma değildir, çünkü adı olan noktaları yerinden oynatır. Resim, sonsuz sayıda noktanın sekizini gösterir.
:::

::: example ex:mstr-named-zero (Tam sayıların sıralamasında bir ad)
$(\mathbb{Z}, <)$ içinde hiçbir eleman parametresiz tanımlanabilir değildir. Gerçekten de $x \mapsto x + 1$ kaydırması bir otomorfizmadır ve @thm:dfn-automorphism gereğince parametresiz tanımlanabilen her kümeyi kendi üzerine götürür. Tek elemanlı hiçbir kümeyi ise kendi üzerine götürmez. Şimdi $0$'a bir ad verin. $(\mathbb{Z}, <, 0)$ içinde, @ex:mstr-even-integers örneğindeki formülle yazılan $\nu(c_0, x)$ formülü $\{1\}$ kümesini tanımlar. Aynı biçimde her tam sayı parametresiz tanımlanabilirdir, çünkü ona $0$'dan, bir sonraki ya da bir önceki noktaya giden sonlu sayıda adımla ulaşılır.
:::

Bir ad, bir parametreyle aynı işi görür. $\varphi(x, y)$ bir $\mathcal{L}$-formülü, $a$ da $A$ içinde bir sıralı olsun. $y$'nin yerine $a$'nın sabitleri konarak elde edilen formül için $\varphi(x, c_a)$ yazın. O zaman $M$ içindeki bir $b$ sıralısı $\varphi(x, c_a)$'yı $\mathfrak{M}_A$ içinde ancak ve ancak $\mathfrak{M} \models \varphi(b, a)$ ise sağlar (@thm:fol-substitution). Demek ki $\mathfrak{M}$ içinde $A$'dan parametrelerle tanımlanabilen kümeler (@def:dfn-definable), $\mathfrak{M}_A$ içinde parametresiz tanımlanabilen kümelerdir. Bundan sonra karışıklık olmayan yerlerde $c_a$ yerine $a$ yazarız ve $\varphi(x, a)$'ya *$A$ üzerinde* bir formül deriz. Tanımladığı küme *$A$ üzerinde tanımlanabilirdir*. Eklemesiz “tanımlanabilir”, $M$ üzerinde tanımlanabilir demektir.

$\mathcal{L}(A)$-formüllerinin sayısı $\lvert \mathcal{L} \rvert + \lvert A \rvert$'dır, çünkü $\mathcal{L}(A)$'nın $\lvert A \rvert$ tane fazla sembolü vardır.

Elemanter alt yapıların adlarla kısa bir betimi vardır: $\mathfrak{M} \subseteq \mathfrak{N}$ için ancak ve ancak $\mathfrak{M}_M \equiv \mathfrak{N}_M$ ise $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olur. İki taraf da, $a$ sıralısı $M$ içinde olmak üzere, iki yapıda aynı $\varphi(a)$ formüllerinin doğru olduğunu söyler.

## Yeni sabitler

Kompaktlıkla yapılan bir ispat çoğu kez teorinin anmadığı sabitler ekler. Teorinin bir modeli onlara herhangi bir değer verebilir. Bu yüzden teori onlar hakkında ne söylüyorsa bütün elemanlar hakkında da onu söyler.

::: lemma lem:mstr-new-constants (Yeni sabitler)
$T$ bir $\mathcal{L}$-cümleleri kümesi, $\varphi(x)$, $x = (x_1, \dots, x_n)$ olan bir $\mathcal{L}$-formülü ve $c = (c_1, \dots, c_n)$, $\mathcal{L}$'de bulunmayan birbirinden farklı sabit sembolleri olsun.

1. Ancak ve ancak $T \models \forall x \, \varphi(x)$ ise $T \models \varphi(c)$ olur.
2. Ancak ve ancak $T \cup \{\exists x \, \varphi(x)\}$ kümesinin bir modeli varsa $T \cup \{\varphi(c)\}$ kümesinin bir modeli vardır.

$c$'nin geçtiği taraflarda dil, $c_1, \dots, c_n$ sabitleri eklenmiş $\mathcal{L}$'dir.
:::

::: proof
1. $T \models \varphi(c)$ olsun. $\mathfrak{M}$, $T$'nin bir modeli olan bir $\mathcal{L}$-yapısı, $a = (a_1, \dots, a_n)$ da $M$ içinde bir sıralı olsun. $c_i$'ye $a_i$ değerini vererek $\mathfrak{M}$'yi $\mathfrak{M}'$'ye zenginleştirin. Sabitler $T$'de geçmez, bu yüzden $\mathfrak{M}'$, $T$'nin bir modelidir. Demek ki $\mathfrak{M}' \models \varphi(c)$; bu da $\mathfrak{M} \models \varphi(a)$ demektir. $a$ sıralısı keyfîydi, dolayısıyla $\mathfrak{M} \models \forall x \, \varphi(x)$. Tersine, $\forall x \, \varphi(x)$'in doğru olduğu bir yapı, $c$'nin her değeri için $\varphi(c)$'yi sağlar.

2. $T \cup \{\varphi(c)\}$ kümesinin ancak ve ancak $T \models \neg \varphi(c)$ ise modeli yoktur. Madde 1 gereğince bu, ancak ve ancak $T \models \forall x \, \neg \varphi(x)$ ise geçerlidir; bu da $T \cup \{\exists x \, \varphi(x)\}$ kümesinin modeli olmadığı anlamına gelir.
:::

@lem:henk-new-constant türetimler için ne söylüyorsa madde 1 modeller için onu söyler: aksiyomlarda bulunmayan bir sabitin yerine bir değişken konabilir. Tamlık teoremi bir ifadeyi öbürüne çevirir. “$\mathcal{L}$'de bulunmayan” sözleri gereklidir. $c$, $\mathcal{L}$'de olmak üzere $T = \{\varphi(c)\}$ için $T \models \varphi(c)$ olur, ama $T \models \forall x \, \varphi(x)$ genel olarak yanlıştır.

::: check chk:mstr-expansions
1. $(\mathbb{Q}, <)$, $(\mathbb{R}, +, \cdot, <)$'nin bir indirgemesi midir?
2. $M$'nin hangi alt kümeleri, $\mathfrak{M}_M$ içinde parametresiz tanımlanabilen bir $a$ elemanı için $\{a\}$ biçimindedir?
3. $T$ grupların teorisi, $c$ de yeni bir sabit olsun. $T \models c \cdot c = 1$ geçerli midir? $c$ içermeyen hangi cümle buna karar verir?
:::

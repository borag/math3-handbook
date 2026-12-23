---
title: "Yarı basitlik için Cartan ölçütü"
source: content/A9-lie-algebras/04-killing-form/05-kill-semisimplicity.md
source_hash: "b3e6d726"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3, $L \neq 0$ ve $\operatorname{Rad} L = 0$ olduğunda $L$'ye yarı basit der.

## Değişmeli idealler ve formun radikali

::: lemma lem:kill-abelian-ideal (Değişmeli idealler her şeye ortogonaldir)
$L$, herhangi bir cisim üzerinde bir Lie cebiri ve $I$, $L$'nin değişmeli bir ideali olsun. O zaman $I \subseteq \operatorname{rad} \kappa$'dır.
:::

::: proof
$x \in I$ ve $y \in L$ olsun ve $\varphi = \operatorname{ad} x \operatorname{ad} y$ koyun. $I$ bir ideal olduğundan $\varphi(L) \subseteq I$ ve $\operatorname{ad} y(I) \subseteq I$'dır. $I$ değişmeli olduğundan $\operatorname{ad} x(I) = 0$'dır. Demek ki $\varphi^2(L) \subseteq \varphi(I) \subseteq \operatorname{ad} x(I) = 0$ olur. Nilpotent bir dönüşümün izi $0$'dır, dolayısıyla $\kappa(x, y) = 0$'dır.
:::

::: lean lem:kill-abelian-ideal
:::

::: lemma lem:kill-rad-solvable (Killing formunun radikali çözülebilirdir)
$L$, $k \subseteq \mathbb{C}$ üzerinde bir Lie cebiri olsun. O zaman $\operatorname{rad} \kappa$ çözülebilir bir idealdir, dolayısıyla $\operatorname{rad} \kappa \subseteq \operatorname{Rad} L$'dir.
:::

::: proof
$S = \operatorname{rad} \kappa$ koyun. @prop:kill-perp-ideal gereğince bir idealdir. @prop:kill-ideal-restriction gereğince $\kappa_S$, $\kappa$'nın $S$'ye kısıtlamasıdır, bu da $0$'dır. Demek ki @cor:kill-solvable-killing gereğince $S$ çözülebilirdir. $\operatorname{Rad} L$'nin tanımı gereğince $\operatorname{Rad} L$'nin içindedir.
:::

::: lean lem:kill-rad-solvable
:::

$\mathfrak{b}_2$ için boyutlar $2$ ve $3$'tür. Ama iki uzay aynı anda $0$ olur ve ölçüt budur.

## Ölçüt

::: theorem thm:kill-cartan-semisimple (Yarı basitlik için Cartan ölçütü)
$L \neq 0$, $k \subseteq \mathbb{C}$ üzerinde bir Lie cebiri olsun. O zaman $L$, ancak ve ancak Killing formu dejenere değilse (@def:form-nondegenerate) yarı basittir.
:::

::: lean thm:kill-cartan-semisimple
:::

Bu teoreme **yarı basitlik için Cartan ölçütü** (Cartan's criterion for semisimplicity) denir.

::: proof
$L$'nin yarı basit olduğunu varsayın. O zaman @lem:kill-rad-solvable gereğince $\operatorname{rad} \kappa \subseteq \operatorname{Rad} L = 0$'dır, dolayısıyla $\kappa$ dejenere değildir.

$\kappa$'nın dejenere olmadığını varsayın ve $I$, $L$'nin değişmeli bir ideali olsun. O zaman @lem:kill-abelian-ideal gereğince $I \subseteq \operatorname{rad} \kappa = 0$'dır. Demek ki $L$'nin sıfırdan farklı hiçbir değişmeli ideali yoktur ve @prop:nsol-no-abelian gereğince $L$ yarı basittir.
:::

İspatın ikinci yarısı cisim üzerine hiçbir varsayım kullanmaz: her cisim üzerinde, Killing formu dejenere olmayan bir $L \neq 0$ Lie cebiri yarı basittir. Birinci yarı karakteristik $2$'de geçerli değildir. @exr:kill-char-two, karakteristiği $2$ olan bir cisim üzerindeki $\mathfrak{sl}_3$'ün, $6\operatorname{tr}(xy)$ Killing formu orada $0$ olduğu halde, yarı basit olduğunu gösterir.

## Örnekler

::: example ex:kill-semisimple (Sürekli kullandığımız cebirler)
$k \subseteq \mathbb{C}$ olsun.

1. $n \ge 2$ için $\mathfrak{sl}_n$ yarı basittir. @prop:kill-sl-n gereğince, $\operatorname{tr}(xy)$'nin $\mathfrak{sl}_n$ üzerinde dejenere olmaması gerekir. $x$'in izi $0$ olsun ve izi $0$ olan bütün $y$'ler için $\operatorname{tr}(xy) = 0$ olsun. Bu, $y = I$ için de geçerlidir ve $\mathfrak{gl}_n = \mathfrak{sl}_n + kI$'dır. Demek ki bütün $i$ ve $j$'ler için $0 = \operatorname{tr}(xE_{ji}) = x_{ij}$'dir ve $x = 0$'dır.
2. $n \ge 3$ için $\mathfrak{so}_n$ yarı basittir. Burada $\operatorname{tr}(x(E_{ij} - E_{ji})) = x_{ji} - x_{ij} = -2x_{ij}$'dir, dolayısıyla yalnızca $x = 0$ her şeye ortogonaldir ve $n - 2$ sabiti $0$ değildir.
3. $n \ge 1$ için $\mathfrak{sp}_{2n}$ yarı basittir. $\mathfrak{sp}_{2n}$'nin karmaşık germesi, $\mathbb{C}$ üzerindeki aynı cebirdir. Bu cebir, $x$ ile birlikte $y = \bar{x}^{\mathsf T}$'yi de içerir, çünkü $x = Jx^{\mathsf T}J$, $x^{\mathsf T} = JxJ$ verir. Demek ki $x$, $\mathfrak{sp}_{2n}$'ye ortogonal ise $0 = \operatorname{tr}(x\bar{x}^{\mathsf T}) = \sum_{i,j} |x_{ij}|^2$'dir ve $x = 0$'dır.
4. Kısım 4.1 ve Kısım 4.3 gereğince $\mathfrak{b}_2$, $\mathfrak{n}_3$ ve $\mathfrak{gl}_n$ cebirlerinin Killing formu dejeneredir. Demek ki yarı basit değildirler.
:::

$\kappa$ dejenere olduğunda radikali, sıfırdan farklı bir çözülebilir idealdir ve $k$ üzerindeki doğrusal cebir onu bulur.

::: algorithm alg:kill-radical (Killing formunun radikali)
Girdi: $d \ge 1$ boyutlu bir $L$ Lie cebirinin $\mathbb{Q}$ üzerindeki yapı sabitleri. Çıktı: $\operatorname{rad} \kappa$'nın bir tabanı ve $L$'nin yarı basit olup olmadığının cevabı.

1. $\kappa$'nın $K$ matrisini @alg:kill-gram ile bulun.
2. $K$'yi $\mathbb{Q}$ üzerinde indirgenmiş basamak biçimine getirin ve $Kv = 0$ olan $v$ sütunlarının uzayının bir tabanını okuyun.
3. $L$'nin koordinatları bunlar olan elemanlarını döndürün. Hiç yoksa $L$ yarı basittir. Değilse yarı basit değildir.
:::

$Kv = 0$ olan $v$ koordinatları, @def:form-nondegenerate gereğince radikalin koordinatlarıdır ve adım 3'teki cevap @thm:kill-cartan-semisimple teoremidir. $\mathfrak{gl}_2$ için Go paketinin `Radical` fonksiyonu yalnız bir vektör, birim matris olan $(1, 0, 0, 1)$'i döndürür. $\mathfrak{n}_3$ için bütün uzayı döndürür.

::: check chk:kill-semisimplicity
1. $L$'nin $\mathbb{C}$ üzerindeki boyutu $3$ olsun ve $[t, u] = u$, $[t, v] = -v$ ve $[u, v] = 0$ olsun. $\kappa$'nın rankını bulun. $L$ yarı basit midir?
2. Yarı basit bir $L$ için $Z(L) = 0$ olduğunu Killing formundan gösterin.
3. $L$, $k \subseteq \mathbb{C}$ üzerinde yarı basit olsun. $\operatorname{ad} \colon L \to \mathfrak{gl}(L)$ dönüşümü birebir midir?
:::

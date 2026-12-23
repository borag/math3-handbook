---
title: "Türetmeler"
source: content/A9-lie-algebras/04-killing-form/07-kill-derivations.md
source_hash: "332e0a25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L$'nin bir türetmesi, $D[x, y] = [Dx, y] + [x, Dy]$ olan bir $D \colon L \to L$ doğrusal dönüşümüdür ve türetmeler $\operatorname{Der} L \subseteq \mathfrak{gl}(L)$ Lie cebirini oluşturur (@prop:lalg-der-subalgebra). Jacobi özdeşliği gereğince her $\operatorname{ad} x$ bir türetmedir ve bunlar iç türetmelerdir. $k \subseteq \mathbb{C}$ varsayımını koruruz.

## İç türetmeler bir ideal oluşturur

$D \in \operatorname{Der} L$ ve $x, y \in L$ için
$$ [D, \operatorname{ad} x](y) = D[x, y] - [x, Dy] = [Dx, y] . $$
Demek ki
$$ [D, \operatorname{ad} x] = \operatorname{ad}(Dx), $$ {#eq:kill-der-ad}
olur ve $\operatorname{ad} L$, $\operatorname{Der} L$'nin bir idealidir. $x \mapsto \operatorname{ad} x$ dönüşümü, $\operatorname{ad} L$ üzerine giden, çekirdeği $Z(L)$ olan bir homomorfizmadır. $L$ yarı basit olduğunda $Z(L)$ değişmeli bir idealdir, dolayısıyla $0$'dır. O zaman $\operatorname{ad} L \cong L$'dir.

::: theorem thm:kill-derivations-inner (Yarı basit bir cebirin türetmeleri iç türetmedir)
$L$, $k \subseteq \mathbb{C}$ üzerinde yarı basit bir Lie cebiri olsun. O zaman $L$'nin her türetmesi, yalnız bir $x \in L$ için $\operatorname{ad} x$'tir. Demek ki $\operatorname{Der} L = \operatorname{ad} L \cong L$'dir.
:::

::: proof
$D = \operatorname{Der} L$ ve $A = \operatorname{ad} L$ yazın. $A$ cebiri $L$'ye izomorftur, dolayısıyla yarı basittir ve @thm:kill-cartan-semisimple gereğince $\kappa_A$ Killing formu dejenere değildir. $A$, $D$'nin bir ideali olduğundan $\kappa_A$, $\kappa_D$'nin $A$'ya kısıtlamasıdır (@prop:kill-ideal-restriction).

$A^{\perp}$, $A$'nın $\kappa_D$ için $D$'deki ortogonal uzayı olsun. Bu uzay, $\delta$'yı $A$ üzerindeki $\kappa_D(\delta, \cdot)$ fonksiyoneline gönderen, $D$'den $A^{*}$ dual uzayına doğrusal dönüşümün çekirdeğidir. Demek ki $\dim A^{\perp} \ge \dim D - \dim A$'dır. $A \cap A^{\perp}$'nin bir elemanı $\kappa_A$'nın radikalindedir, dolayısıyla $A \cap A^{\perp} = 0$'dır. İkisi birlikte $D = A \oplus A^{\perp}$ verir.

$A$ da $A^{\perp}$ de $D$'nin idealleridir; ikincisi @prop:kill-perp-ideal gereğince öyledir. Demek ki $[A^{\perp}, A] \subseteq A \cap A^{\perp} = 0$'dır. $\delta \in A^{\perp}$ olsun. @eq:kill-der-ad gereğince her $x \in L$ için $\operatorname{ad}(\delta x) = [\delta, \operatorname{ad} x] = 0$'dır. $\operatorname{ad}$ birebir olduğundan her $x$ için $\delta x = 0$ ve $\delta = 0$'dır. Demek ki $A^{\perp} = 0$ ve $D = A$'dır. Böylece her türetme bir $x$ için $\operatorname{ad} x$'tir ve $\operatorname{ad}$ birebir olduğundan $x$ biriciktir.
:::

::: lean thm:kill-derivations-inner
:::

@fig:kill-derivations ispattaki iki ideali gösterir ve @exr:kill-derivations-inner ikinci bir ispat verir.

::: figure fig:kill-derivations {fig=a9-kill-derivations width=0.95}
@thm:kill-derivations-inner teoreminin ispatı. Büyük kutu, $\operatorname{ad} L$ idealine ve onun, $\operatorname{Der} L$'nin Killing formu için ortogonal uzayına ayrılmış $\operatorname{Der} L$'dir. Ortogonal uzaydaki her $\delta$ için, bütün $x$'ler için $\operatorname{ad}(\delta x) = 0$'dır, dolayısıyla o kutunun boyutu $0$'dır.
:::

## Örnekler

::: example ex:kill-der-sl3 (Boyutu 8 ve 3 olan iki cebir)
$\mathfrak{sl}_3$ için teorem $\dim \operatorname{Der} \mathfrak{sl}_3 = \dim \mathfrak{sl}_3 = 8$ verir. @alg:lalg-derivations, $D$'nin $64$ elemanı için bir doğrusal sistem çözerek aynı sayıyı bulur.

$[x, y] = z$ olan Heisenberg cebirinde merkez, $z$'nin gerdiği doğrudur. Demek ki iç türetmelerin boyutu $3 - 1 = 2$'dir. Bir $D$ türetmesi merkezi kendi içine gönderir, dolayısıyla $Dz = cz$'dir. $Dx = a_{11}x + a_{21}y + b_1z$ ve $Dy = a_{12}x + a_{22}y + b_2z$ yazın. Yalnız bir koşul vardır: $Dz = [Dx, y] + [x, Dy] = (a_{11} + a_{22})z$. $(x, z)$ ve $(y, z)$ çiftleri $0 = 0$ verir. Demek ki altı $a_{ij}$, $b_i$ sayısı serbesttir ve $\dim \operatorname{Der} \mathfrak{n}_3 = 6$'dır. İç türetmeler, bütün $i$ ve $j$'ler için $a_{ij} = 0$ olanlardır. Demek ki $\operatorname{Der} \mathfrak{n}_3$, $\operatorname{ad} \mathfrak{n}_3$'ten büyüktür ve teorem varsayımını gerektirir.
:::

Teoremin karşıtı doğru değildir. $[x, y] = y$ olan cebir çözülebilirdir ve bütün türetmeleri iç türetmedir (@exr:lalg-der-two).

::: check chk:kill-derivations
1. $\mathfrak{sl}_2$ üzerinde $D = \operatorname{ad} h$'nin köşegenleştirilebilir olduğunu gösterin ve $\mathfrak{sl}_2$'nin, $e$, $h$, $f$ tabanında köşegen olan her türetmesini bulun.
2. $L$ yarı basit olsun. $L$'nin her türetmesinin izinin $0$ olduğunu gösterin.
3. Değişmeli $k^2$ cebirinin, iç türetme olmayan bir türetmesini bulun.
:::

---
title: "İz formları ve değişmezlik"
source: content/A9-lie-algebras/04-killing-form/02-kill-trace-forms.md
source_hash: "5886404f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $k$ herhangi bir cisimdir. Bir $L$ Lie cebiri üzerindeki bir $V$ modülü bir $\rho \colon L \to \mathfrak{gl}(V)$ homomorfizmasıyla verilir ve $\rho(x)$ dönüşümü için $x_V$ yazarız.

## Bir modülün iz formu

::: definition def:kill-trace-form (İz formu)
$V$, bir $L$ Lie cebiri üzerinde bir modül olsun. $V$'nin **iz formu** (trace form), $L$ üzerinde şu çift doğrusal formdur (@def:form-bilinear):
$$ \beta_V(x, y) = \operatorname{tr}(x_V y_V) . $$
:::

::: lean def:kill-trace-form
:::

$\operatorname{tr}(ab) = \operatorname{tr}(ba)$ olduğundan simetriktir. Matrislerden oluşan bir $L \subseteq \mathfrak{gl}_n$ cebiri ve $k^n$ doğal modülü için $\operatorname{tr}(xy)$'dir.

::: definition def:kill-killing-form (Killing formu)
Bir $L$ Lie cebirinin adjoint modülünün iz formuna $L$'nin **Killing formu** (Killing form) denir:
$$ \kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) \qquad (x, y \in L) . $$
Birden çok Lie cebiri söz konusu olduğunda $\kappa_L$ yazarız.
:::

::: lean def:kill-killing-form
:::

## Değişmezlik

::: definition def:kill-invariant (Değişmez çift doğrusal form)
Bir $L$ Lie cebiri üzerindeki bir $(\ ,\ )$ çift doğrusal formu, şu eşitlik geçerliyse bir **değişmez çift doğrusal form**dur (invariant bilinear form):
$$ ([x, y], z) = (x, [y, z]) \qquad \text{şu elemanların her biri için: } x, y, z \in L . $$
:::

::: lean def:kill-invariant
:::

Sol tarafta $[x, y] = -[y, x]$ yazın. O zaman kural şöyle okunur:
$$ (\operatorname{ad} y \, x, z) + (x, \operatorname{ad} y \, z) = 0 . $$ {#eq:kill-skew}
Demek ki form, ancak ve ancak her $\operatorname{ad} y$ dönüşümü ona göre çarpık ise değişmezdir. $\mathbb{R}^3$'te vektörel çarpımla birlikte nokta çarpım değişmezdir: kural $(u \times v) \cdot w = u \cdot (v \times w)$'dir ve iki taraf da $u$, $v$, $w$'nin determinantıdır.

::: proposition prop:kill-invariant (İz formları değişmezdir)
$L$ üzerindeki her $V$ modülü için $\beta_V$ iz formu simetrik, değişmez bir çift doğrusal formdur. Özel olarak Killing formu değişmezdir.
:::

::: proof
$a = x_V$, $b = y_V$ ve $c = z_V$ yazın. $\rho$ bir homomorfizma olduğundan $[x, y]_V = ab - ba$ ve $[y, z]_V = bc - cb$'dir. Demek ki
$$ \beta_V([x, y], z) = \operatorname{tr}(abc) - \operatorname{tr}(bac), \qquad \beta_V(x, [y, z]) = \operatorname{tr}(abc) - \operatorname{tr}(acb) . $$
$bac$'nin başındaki $b$ çarpanını sona taşıyın: $\operatorname{tr}(bac) = \operatorname{tr}(acb)$. Demek ki iki taraf eşittir. Simetri yukarıda gösterildi.
:::

::: lean prop:kill-invariant
:::

Değişmezlik, $\kappa$'nın değerlerini iz hesaplamadan bulur. Karakteristik $0$'da $\mathfrak{sl}_2$ üzerinde, $y = h$ ile @eq:kill-skew, $4\kappa(e, e) = 0$ verir. Ayrıca $\kappa(h, h) = \kappa([e, f], h) = \kappa(e, [f, h]) = 2\kappa(e, f)$'dir. @exr:kill-invariant, $\mathfrak{sl}_2$ üzerindeki her değişmez formu bu yolla bulur.

## Bir idealin ortogonal uzayı

$(\ ,\ )$, $L$ üzerinde simetrik bir çift doğrusal form olsun. $L$'nin bir $U$ alt uzayı için şunu yazarız:
$$ U^{\perp} = \{x \in L : (x, u) = 0 \text{ şu elemanların her biri için: } u \in U\} . $$
Bu bir alt uzaydır ve $L^{\perp}$ formun radikalidir. $\kappa$ için $L^{\perp}$ yerine $\operatorname{rad} \kappa$ yazarız. Onu, en büyük çözülebilir ideal olan $\operatorname{Rad} L$ ile karıştırmayın.

::: proposition prop:kill-perp-ideal (Bir idealin ortogonal uzayı)
$(\ ,\ )$, $L$ üzerinde simetrik, değişmez bir çift doğrusal form ve $I$, $L$'nin bir ideali olsun. O zaman $I^{\perp}$, $L$'nin bir idealidir. Özel olarak formun radikali bir idealdir.
:::

::: proof
$x \in I^{\perp}$, $y \in L$ ve $u \in I$ olsun. O zaman $[y, u] \in I$ olduğundan $([x, y], u) = (x, [y, u]) = 0$'dır. Demek ki $[x, y] \in I^{\perp}$'dir. $I = L$ için bu, radikal üzerine olan iddiadır.
:::

::: lean prop:kill-perp-ideal
:::

Bir idealin, ortogonal uzayıyla kesişimi $0$'dan farklı olabilir: $\mathfrak{b}_2$ üzerindeki $\kappa$ için $I = \operatorname{rad} \kappa$ idealinin ortogonal uzayı $I^{\perp} = \mathfrak{b}_2$'dir. @fig:kill-perp içindeki resim, $\mathfrak{gl}_2$'nin, ortogonal uzayıyla kesişimi $0$ olan bir idealini gösterir.

::: figure fig:kill-perp {fig=a9-kill-perp width=0.5}
$\mathbb{R}$ üzerinde $\mathfrak{gl}_2$'deki $\operatorname{diag}(a, b)$ köşegen matrisleri üzerinde $\operatorname{tr}(xy)$ değişmez formu; $a$ ve $b$ koordinatlı düzlem olarak çizilmiştir. $a = b$ doğrusu $\mathbb{R}I$ idealidir. $a + b = 0$ doğrusu $(\mathbb{R}I)^{\perp} = \mathfrak{sl}_2$'nin köşegen kısmıdır ve $h$'yi içerir. İşaretli noktalar $I$ ve $h$'dir.
:::

## Bir ideale kısıtlama

::: proposition prop:kill-ideal-restriction (Bir idealin Killing formu)
$I$, $L$'nin bir ideali olsun. O zaman bütün $x, y \in I$ için $\kappa_I(x, y) = \kappa_L(x, y)$'dir.
:::

::: proof
$I$'nın bir tabanını alın ve onu $L$'nin bir tabanına genişletin. $x, y \in I$ için $[x, L] \subseteq I$ olduğundan $\varphi = \operatorname{ad}_L x \operatorname{ad}_L y$ dönüşümü $L$'yi $I$'nın içine gönderir. Demek ki $\varphi$'nin matrisinde $I$'nın satırlarının altındaki satırlar sıfırdır ve matrisin izi, $\varphi|_I$ kısıtlamasının izidir. Bu kısıtlama $\operatorname{ad}_I x \operatorname{ad}_I y$'dir ve onun izi $\kappa_I(x, y)$'dir.
:::

::: lean prop:kill-ideal-restriction
:::

::: pitfall
Önerme, ideal olmayan bir alt cebir için geçerli değildir. $\mathfrak{sl}_2$'de $B$, $h$ ve $e$'nin gerdiği uzay olsun. $B$ üzerinde $\operatorname{ad} h$ dönüşümünün özdeğerleri $0$ ve $2$'dir, dolayısıyla $\kappa_B(h, h) = 4$'tür. Ama $\mathfrak{sl}_2$ üzerinde, $f$ özdeğerlere $-2$'yi eklediğinden $\kappa(h, h) = 8$'dir.
:::

::: check chk:kill-trace-forms
1. $V$, $L$ üzerinde $1$ boyutlu bir modül olsun. İki girdisinden biri $[L, L]$'nin içinde olduğunda $\beta_V$'nin sıfır olduğunu gösterin.
2. $Z(L)$ merkezinin $\operatorname{rad} \kappa$'nın içinde olduğunu gösterin.
3. $[L, L]$'yi içeren her alt uzay bir ideal midir? Bunu kullanarak $\mathfrak{b}_2$'nin, $\operatorname{rad} \kappa$'dan başka $2$ boyutlu bir idealini verin.
:::

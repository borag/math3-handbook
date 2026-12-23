---
title: "Tam sayılar için tek bir üreteç"
source: content/T5-local-fields/07-ramification-groups/02-lrmg-monogenic.md
source_hash: "d0f331b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılışta tek bir elemana bakmak yetti, çünkü $\mathcal{O}_L = \mathbb{Z}_2[\Pi]$'dir. Şimdi genel olarak tek bir elemanın yettiğini gösteriyoruz.

::: theorem thm:lrmg-monogenic (Tek bir üreteç) {lean="none: the proof needs the largest unramified subfield and Eisenstein generators, which Mathlib does not have"}
$K$, ayrık değerlemeli bir tam cisim ve $L/K$, $\ell/k$ kalan sınıfı cismi genişlemesi ayrılabilir olan sonlu bir genişleme olsun. O zaman $\mathcal{O}_L = \mathcal{O}_K[x]$ olan bir $x \in \mathcal{O}_L$ elemanı vardır.
:::

::: proof
$e = e(L/K)$ ve $f = f(L/K)$ olsun. $\ell/k$ genişlemesi sonlu ve ayrılabilirdir, dolayısıyla bir $\alpha$ için $\ell = k(\alpha)$'dır. $h \in \mathcal{O}_K[X]$, derecesi $f$ olan ve $\bar h(X)$ indirgemesi $\alpha$'nın minimal polinomu olan bir monik polinom olsun. $\alpha$ sınıfından bir $a \in \mathcal{O}_L$ seçin. O zaman $\overline{h(a)} = \bar h(\alpha) = 0$'dır, dolayısıyla $v_L(h(a)) \geq 1$ olur.

*$\alpha$ sınıfında $v_L(h(x)) = 1$ olan bir $x$ vardır.* $v_L(h(a)) = 1$ ise $x = a$ alın. Değilse $\Pi$, $L$'nin bir yerel üreteci ve $x = a + \Pi$ olsun. Taylor formülü gereğince
$$ h(a + \Pi) \equiv h(a) + h'(a)\Pi \equiv h'(a)\Pi \pmod{\Pi^2} . $$
$h'(a)$'nın sınıfı $\bar h'(\alpha)$'dır ve bu $0$ değildir, çünkü $\alpha$, $k$ üzerinde ayrılabilirdir. Demek ki $h'(a)$ bir birimdir ve $v_L(h(x)) = 1$'dir.

*Bu $x$ bir üreteçtir.* $h(x)$ elemanı $L$'nin bir yerel üretecidir ve $x$'in kuvvetlerinin $1, \alpha, \dots, \alpha^{f - 1}$ sınıfları, $\ell$'nin $k$ üzerinde bir tabanıdır. @thm:lext-ef teoreminin 2. maddesi gereğince
$$ x^ih(x)^j , \qquad 0 \leq i < f , \quad 0 \leq j < e , $$ {#eq:lrmg-basis}
elemanları $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerinde bir tabanıdır. Bunların hepsi $\mathcal{O}_K[x]$'tedir.
:::

İspat, $L/K$'nin ayrılabilir ya da Galois olmasını gerektirmez. İki saf durum için üreteci zaten biliyoruz: dallanmamış durumda, sınıfı $\ell$'yi üreten bir birim (@thm:lunr-unramified), tam dallanan durumda ise herhangi bir yerel üreteç (@thm:lunr-eisenstein). Teorem bunları tek bir elemanda birleştirir.

::: example ex:lrmg-monogenic (Karma bir genişleme için bir üreteç)
$K = \mathbb{Q}_3$ ve $i^2 = -1$ ile $L = \mathbb{Q}_3(i, \sqrt3)$ olsun. Burada $e = 2$, $f = 2$ ve $i$'nin $\alpha$ sınıfıyla $\ell = \mathbb{F}_9 = \mathbb{F}_3(\alpha)$'dır. $h(X) = X^2 + 1$ alıyoruz. $a = i$ için $h(a) = 0$'dır, dolayısıyla $a$ bir üreteç değildir: $\mathbb{Z}_3[i]$, yalnızca dallanmamış kısmın tam sayılar halkasıdır. $x = i + \sqrt3$ alıyoruz. O zaman
$$ h(x) = (i + \sqrt3)^2 + 1 = 3 + 2i\sqrt3 , \qquad v_L(h(x)) = 1 . $$
Demek ki $\mathcal{O}_L = \mathbb{Z}_3[i + \sqrt3]$'tür. $x$'in minimal polinomu $x^2 - 2 = 2i\sqrt3$'ten çıkar. Bu polinom şudur:
$$ (x^2 - 2)^2 + 12 = x^4 - 4x^2 + 16 . $$
$3$ modülünde bu, $(x^2 + 1)^2$, yani $\bar h(x)^e$'dir. Bu her zaman böyledir, çünkü $x$'in bütün eşleniklerinin sınıfları $\alpha$'nın eşlenikleridir.
:::

::: pitfall pit:lrmg-monogenic (Tek bir elemanın yetmediği yer)
İki varsayım gereklidir.

*Cisim tam olmalıdır.* Bir sayı cisminin tam sayılar halkasının kuvvetlerden oluşan bir tabanı olmayabilir. Dedekind'in kübik cisminde her indeks çift sayıdır, çünkü $2$ tam parçalanır (@prop:ramk-no-power-basis). $2$'nin üstündeki üç yerdeki tamlamalarda sorun yoktur: her biri $\mathbb{Q}_2$'dir.

*Kalan sınıfı cismi genişlemesi ayrılabilir olmalıdır.* İki $s, t$ değişkeniyle $k = \mathbb{F}_p(s, t)$ olsun, $\ell = k(\sqrt[p]s, \sqrt[p]t)$ olsun ve $K = k((u))$ ile $L = \ell((u))$ alın. O zaman $f(L/K) = p^2$'dir. $\ell$'nin her elemanının $p$-inci kuvveti $k$'dedir, dolayısıyla $\ell$'nin hiçbir elemanının $k$ üzerindeki derecesi $p$'den büyük değildir. $\mathcal{O}_L = \mathcal{O}_K[x]$ olsaydı $x$'in sınıfı $\ell$'yi $k$ üzerinde üretirdi. Demek ki böyle bir $x$ yoktur.
:::

Bir yerel cisim için kalan sınıfı cismi sonludur ve onun her sonlu genişlemesi ayrılabilirdir. Demek ki @thm:lrmg-monogenic, bir yerel cismin her sonlu genişlemesi için, $p$ karakteristiğinde de geçerlidir.

Bundan sonra otomorfizmaları ölçmek için tek bir üreteç kullanıyoruz.

::: lemma lem:lrmg-one-element (Tek bir eleman ölçmeye yeter) {lean="none: the proof is long and is left to a later pass"}
$L/K$, grubu $G$ olan sonlu bir Galois genişlemesi olsun ve $\mathcal{O}_L = \mathcal{O}_K[x]$ olsun. O zaman $\sigma \in G$ ve $y \in \mathcal{O}_L$ için şu geçerlidir:
$$ v_L(\sigma(y) - y) \geq v_L(\sigma(x) - x) . $$ {#eq:lrmg-one-element}
:::

::: proof
$r \in \mathcal{O}_K[X]$ ile $y = r(x)$ olsun. O zaman $\sigma(y) - y = r(\sigma(x)) - r(x)$'tir. Her kuvvet için $\sigma(x) - x$, $\mathcal{O}_L$'de $\sigma(x)^j - x^j$'yi böler. Demek ki $\sigma(x) - x$, $\sigma(y) - y$'yi böler.
:::

::: check chk:lrmg-monogenic
1. @ex:lrmg-monogenic örneğindeki $L$ cismi için $\mathcal{O}_L = \mathbb{Z}_3[i\sqrt3]$ midir? $\mathbb{Z}_3[i + 3]$ midir?
2. $\mathbb{Q}_2(\zeta_3, \sqrt2)$'nin tam sayılar halkasının $\mathbb{Z}_2$ üzerinde bir üretecini bulun.
3. $\ell/k$ ayrılabilir ve $e(L/K) = 1$ olsun. @thm:lrmg-monogenic teoreminin ispatının hangi adımı gerekli değildir?
:::

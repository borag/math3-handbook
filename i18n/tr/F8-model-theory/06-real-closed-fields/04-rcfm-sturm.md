---
title: "Sturm teoremi"
source: content/F8-model-theory/06-real-closed-fields/04-rcfm-sturm.md
source_hash: "a8e1b493"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 6.1, $x^3 - 3x + 1$'in köklerini işaret değişimleriyle saydı. Bu kısım, sayımın her gerçek kapalı cisimde doğru olduğunu ispatlar. İspat kalanlı bölmeyi, @cor:rcfm-intermediate sonucundaki ara değer özelliğini ve bir kökte yapılan tek bir hesabı kullanır.

## Zincir ve sayım

$K$, karakteristiği $0$ olan bir cisim ve $p \in K[x]$, derecesi $\geq 1$ olan bir polinom olsun. $p$'nin *Sturm zinciri*, şu $p_0, p_1, \dots, p_k$ listesidir:
$$ p_0 = p , \qquad p_1 = p' , \qquad p_{i+1} = -(\text{şu bölmenin kalanı: } p_{i-1} \text{ bölü } p_i) , $$
burada $p_k \neq 0$ son üyedir; bir sonraki kalan $0$'dır. Dereceler azaldığından liste sonludur. Kalanlı bölme, katsayılar üzerinde yalnızca cisim işlemlerini kullanır. Demek ki bütün $p_i$'lerin katsayıları, $K$'nin $p$'nin katsayılarının ürettiği alt cismindedir.

$K$'yi içeren sıralı bir cisimdeki bir $a$ için $V(a)$, değeri $0$ olan üyeler çıkarıldıktan sonra $p_0(a), \dots, p_k(a)$ listesindeki işaret değişimlerinin sayısı olsun.

::: theorem thm:rcfm-sturm (Sturm teoremi)
$R$ gerçek kapalı bir cisim, $p \in R[x]$ derecesi $\geq 1$ olan bir polinom, $R$ içinde $a < b$ ve $p(a) \neq 0$, $p(b) \neq 0$ olsun. O zaman $p$'nin $(a, b)$ aralığındaki farklı köklerinin sayısı $V(a) - V(b)$'dir.
:::

Bu, **Sturm teoremi**dir (Sturm's theorem). Katlılığı ne olursa olsun her kökü bir kez sayar. İspattan önce son üyenin rolüne bakalım.

::: example ex:rcfm-double-root (Çift katlı bir kök)
$p = x^3 - x^2 - x + 1 = (x - 1)^2 (x + 1)$ olsun. Zincir şudur:
$$ p_0 = p , \qquad p_1 = 3x^2 - 2x - 1 , \qquad p_2 = \tfrac{8}{9} (x - 1) . $$
$-2$'de değerler $-9, 15, -8/3$'tür, dolayısıyla $V(-2) = 2$ olur. $2$'de $3, 7, 8/9$'dur, dolayısıyla $V(2) = 0$ olur. Demek ki $p$'nin $(-2, 2)$ içinde $2$ farklı kökü vardır; bunlar $-1$ ve $1$'dir. Çift katlı $1$ kökünde üç üye de $0$'dır. Son üye $p_2$, $p$ ile $p'$'nün bir en büyük ortak bölenidir ve onun kökü $p$'nin katlı köküdür.
:::

## İspat

$g = p_k$ olsun. $s_i$'ler polinom olmak üzere $p_{i-1} = s_i p_i - p_{i+1}$ olduğundan $p_{i-1}$ ile $p_i$'nin ortak bölenleri, $p_i$ ile $p_{i+1}$'in ortak bölenleridir. Demek ki $g$, $p$ ile $p'$'nün bir en büyük ortak bölenidir ve her $p_i$'yi böler. $q_i = p_i / g$ diyelim. O zaman
$$ q_{i-1} = s_i q_i - q_{i+1} \quad (1 \leq i < k) , \qquad q_k = 1 . $$
İki komşu $q_i$ ve $q_{i+1}$'in ortak kökü yoktur. Böyle bir kök, eşitlik gereğince $q_{i+2}$'nin, sonra da daha sonraki bütün üyelerin kökü olurdu; oysa $q_k = 1$'in kökü yoktur.

$g$, $p$'yi böldüğünden $g(a) \neq 0$ ve $g(b) \neq 0$'dır. Böyle bir $c$ noktasında $p_i(c) = g(c) q_i(c)$ listesi, $q_i(c)$ listesinin $\neq 0$ olan tek bir elemanla çarpımıdır. Demek ki $V(c) = W(c)$'dir; burada $W(c)$, sıfırlar çıkarıldıktan sonra $q_0(c), \dots, q_k(c)$ listesinin işaret değişimlerini sayar. Teoremi $W$ için ispatlarız.

$q_0$'ın kökleri $p$'nin kökleridir ve basittir. $r$, $p$'nin katlılığı $m \geq 1$ olan bir kökü olsun; yani $u(r) \neq 0$ olmak üzere $p = (x - r)^m u$'dur. O zaman
$$ p' = (x - r)^{m-1} \bigl( m u + (x - r) u' \bigr) , $$
ve $0$ karakteristiğinde $m u(r) \neq 0$'dır. Demek ki $(x - r)^{m-1}$, $g$'yi böler, $(x - r)^m$ ise bölmez ve $w(r) \neq 0$ olmak üzere $g = (x - r)^{m-1} w$ olur. $v = u / w$ diyelim; $g$, $p$'yi böldüğünden bu bir polinomdur. O zaman
$$ q_0 = (x - r) \, v , \qquad q_1 = \frac{m u + (x - r) u'}{w} , \qquad q_1(r) = m \, v(r) . \tag{*} $$
$u(r) \neq 0$ ve $w(r) \neq 0$ olduğundan $v(r) \neq 0$'dır ve $m > 0$ olduğundan $q_1(r)$'nin işareti $v(r)$'nin işaretidir. Sözle söylersek, $(x - r) p' / p = (x - r) q_1 / q_0$'ın $r$'deki değeri $m > 0$'dır.

$Z$, bütün $q_i$'lerin $[a, b]$ içindeki köklerinin, $a$ ve $b$ ile birlikte oluşturduğu sonlu küme olsun. @cor:rcfm-intermediate sonucunun 3. maddesi gereğince her $q_i$'nin işareti, $Z$'nin iki komşu noktası arasındaki her aralıkta sabittir. Demek ki $W$ orada sabittir. Onun bir $c \in Z$ noktasındaki değerini iki komşu aralıktaki değerleriyle karşılaştırırız.

$0 < i < k$ ve $q_i(c) = 0$ olsun. O zaman $q_{i-1}(c) \neq 0$ ve $q_{i+1}(c) \neq 0$'dır ve eşitlik gereğince $q_{i-1}(c) = -q_{i+1}(c)$ olur. Komşu aralıklarda $q_{i-1}$ ile $q_{i+1}$ bu zıt işaretleri korur. Demek ki $q_i$'nin işareti ne olursa olsun üç üye orada tam olarak bir değişim verir. $c$'de sıfır çıkarılır ve iki komşu yine bir değişim verir. Öteki bütün komşu çiftler $c$'de $\neq 0$'dır ve işaretlerini korur. Demek ki bu üyeler $W$'yi değiştirmez.

Geriye $q_0$'a bakmak kalır. $q_0(c) \neq 0$ ise $W$'nin $c$'deki ve iki yandaki değeri aynıdır. $q_0(c) = 0$ ise $c$, $p$'nin bir $r$ köküdür ve $c \neq a, b$'dir. $(*)$ gereğince iki komşu aralıkta $q_0(x)$'in işareti $(x - r) \, q_1(x)$'in işaretidir, çünkü $v$ ile $q_1$ orada $v(r)$'nin işaretini korur. Demek ki $q_0, q_1$ solda bir değişim verir, sağda ise hiç vermez. Böylece $W$, $p$'nin her kökünde tam olarak $1$ azalır ve başka yerde sabittir. Buradan $W(a) - W(b)$, $p$'nin $(a, b)$ içindeki köklerinin sayısıdır.

@fig:rcfm-sturm, $x^3 - 3x + 1$ için $V$'yi gösterir.

::: figure fig:rcfm-sturm {fig=f8-rcfm-sturm width=0.86}
$x$, $-2.5$'ten $2.5$'e giderken $x^3 - 3x + 1$'in Sturm zincirindeki işaret değişimlerinin $V(x)$ sayısı. Solda $3$, sağda $0$'dır ve $-1.88$, $0.35$ ve $1.53$ yakınındaki üç kökün her birinde bir azalır. Dolu bir nokta kökteki değeri işaretler. Resim polinomun grafiğini göstermez.
:::

## Doğrunun tamamı ve alt cisimler

Büyük $\lvert x \rvert$ için her $p_i(x)$'in işareti, @lem:rcfm-root-bound gereğince baş teriminin işaretidir. $V(+\infty)$, $p_0, \dots, p_k$'nin baş katsayılarının listesindeki işaret değişimlerinin sayısı olsun. $V(-\infty)$ için önce her $p_i$'nin baş katsayısını $(-1)^{\deg p_i}$ ile çarpın.

::: corollary cor:rcfm-sturm-line (Bütün kökler ve bir alt cisim üzerinde sayım)
$R$ gerçek kapalı olmak üzere $p \in R[x]$, derecesi $\geq 1$ olan bir polinom olsun.

1. $p$'nin $R$ içindeki farklı köklerinin sayısı $V(-\infty) - V(+\infty)$'dur.
2. $K \subseteq R$, $R$'nin sıralamasını taşıyan bir alt cisim ve $p \in K[x]$ olsun. $R'$, $K$'yi içeren ve $K$ üzerinde aynı sıralamayı veren başka bir gerçek kapalı cisim olsun. $K$ içinde $p(a) p(b) \neq 0$ olan $a < b$ için $p$'nin $(a, b)$ içindeki köklerinin sayısı $R$'de ve $R'$'de aynıdır. Bütün köklerin sayısı da öyledir.
:::

::: proof
1. Baş katsayısına bölündükten sonra her $p_i$ için @lem:rcfm-root-bound lemmasındaki $M$'yi, sonra da bunların en büyüğünü alın. $x \geq M$ için bütün $p_i(x)$'lerin işaretleri baş katsayılarının işaretleridir, $x \leq -M$ için ise $V(-\infty)$ için kullanılan işaretlerdir. Demek ki $V(M) = V(+\infty)$ ve $V(-M) = V(-\infty)$'dur ve $p$'nin bütün kökleri $(-M, M)$ içindedir. @thm:rcfm-sturm teoremini uygulayın.

2. $p$'nin zincirinin katsayıları $K$ içindedir; $p_i(a)$, $p_i(b)$ sayıları ve baş katsayılar da öyledir. İşaretlerini $K$'nin sıralaması verir. Demek ki $V(a)$, $V(b)$, $V(\pm \infty)$, $R$'de ve $R'$'de aynıdır.
:::

2\. madde, sayımın, kökleri aradığımız gerçek kapalı cisme bağlı olmadığını söyler. Kısım 6.5 bunu iki gerçek kapanışı karşılaştırmak için kullanır. $x^3 - 3x + 1$ için Kısım 6.1, $V(-\infty) = 3$ ve $V(+\infty) = 0$ buldu: $\mathbb{Q}$'yu içeren her gerçek kapalı cisimde üç kök vardır. C1 cildinde, simetrik üç köşegenli bir matrisin özdeğerleri için aynı türden bir sayım vardır (@thm:evc-sturm-count).

::: check chk:rcfm-sturm

1. $x^2 + bx + c$'nin Sturm zincirini bulun ve @cor:rcfm-sturm-line sonucunun 1. maddesini kullanarak gerçek köklerin sayısını $b^2 - 4c$ cinsinden elde edin.
2. $p = (x + 1)^2 (x - 1)$ olsun. $p$'nin zinciri için $V(-1) = 0$ olduğunu ve $V(-2) - V(-1)$ sayımının $(-2, -1]$ içindeki köklerin sayısı olmadığını gösterin.
3. $x^4 - 2$'nin $(0, 2)$ içindeki köklerini zinciriyle sayın.
:::

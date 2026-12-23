---
title: "Galois genişlemeleri"
source: content/T5-local-fields/05-extensions/08-lext-galois.md
source_hash: "2f9da500"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$ ve $v$ önceki kısımdaki gibi olsun ve $L/K$, grubu $G$ olan sonlu bir Galois genişlemesi olsun. O zaman $G$, $L$'nin $v$'nin üstündeki yerleri üzerinde etki eder. $\sigma \in G$ ve bir $w$ yeri için $\sigma w$, şunu sağlayan yer olsun:
$$ \lvert x \rvert_{\sigma w} = \lvert \sigma^{-1}(x) \rvert_w . $$ {#eq:lext-action}
Demek ki $\lvert \sigma(x) \rvert_{\sigma w} = \lvert x \rvert_w$'dir ve $\sigma$, $K_v$ üzerinde bir $L_w \to L_{\sigma w}$ izomorfizmasına genişler. $w$'nin [[decomposition-group|ayrışma grubu]] $D_w = \{\sigma \in G : \sigma w = w\}$'dir. Bir sayı cisminin bir asal ideali için bu, T2'deki gruptur (@def:ramk-decomposition).

::: theorem thm:lext-decomposition (Galois grubu ve yerler) {lean="none: Mathlib has the transitive action on the primes over a prime, but not the action on places and the decomposition groups of completions"}
$L/K$, grubu $G$ olan sonlu bir Galois genişlemesi ve $v$, $K$'nin aşikâr olmayan bir yeri olsun.

1. $G$ grubu $v$'nin üstündeki yerleri geçişli olarak permüte eder.
2. Her $w \mid v$ için $L_w/K_v$ genişlemesi Galois'dır. Her $\sigma \in D_w$, $L_w$'nin bir otomorfizmasına genişler ve bu, bir $D_w \cong \operatorname{Gal}(L_w/K_v)$ izomorfizması verir.
3. $v$ ayrık ise $v$'nin üstündeki bütün yerlerin $e$'si aynıdır ve $f$'si aynıdır. $v$'nin üstündeki yerlerin sayısı $g$ ile $[L : K] = gef$ ve $\lvert D_w \rvert = ef$'dir.
:::

::: proof
1. $w$ ve $w'$'nün farklı yörüngelerde olduğunu varsayın. $\lvert c \rvert_v > 1$ olan bir $c \in K$ alalım. $v$'nin üstündeki farklı yerler denk değildir, dolayısıyla @thm:labs-weak-approximation gereğince, bütün $\sigma w$ yerlerinde $0$'a yakın ve bütün $\sigma w'$ yerlerinde $c$'ye yakın olan bir $x \in L$ vardır. Onu, bütün $\sigma \in G$ için $\lvert x \rvert_{\sigma w} < 1$ ve $\lvert x \rvert_{\sigma w'} > 1$ olacak kadar yakın seçiyoruz. $y = \prod_{\sigma \in G} \sigma(x) = N_{L/K}(x)$ olsun. O zaman
$$ \lvert y \rvert_w = \prod_{\sigma \in G} \lvert \sigma(x) \rvert_w = \prod_{\sigma \in G} \lvert x \rvert_{\sigma^{-1}w} < 1 , $$
olur ve aynı biçimde $\lvert y \rvert_{w'} > 1$ olur. Ama $y \in K$'dir, dolayısıyla iki sayı da $\lvert y \rvert_v$'dir. Bu bir çelişkidir.
2. $n = [L : K]$ ve $g$, $v$'nin üstündeki yerlerin sayısı olsun. 1\. madde gereğince bütün $L_w$ tamlamaları $K_v$ üzerinde izomorftur, dolayısıyla @thm:lext-tensor gereğince $[L_w : K_v] = n/g$'dir. $D_w$ grubu, uzunluğu $g$ olan bir yörüngedeki bir noktanın sabitleyenidir, dolayısıyla $\lvert D_w \rvert = n/g$'dir. Bir $\sigma \in D_w$ elemanı $L$'nin mutlak değerini korur, dolayısıyla $L_w$'nin, $K_v$ üzerinde birim dönüşüm olan tek bir sürekli otomorfizmasına genişler. $D_w \to \operatorname{Aut}(L_w/K_v)$ dönüşümü birebirdir, çünkü $L \subseteq L_w$'dir. Dolayısıyla $L_w$'nin $K_v$ üzerinde en az $[L_w : K_v]$ otomorfizması vardır. Demek ki $L_w/K_v$ Galois'dır ve dönüşüm bir izomorfizmadır (@thm:ftgt-galois-equiv).
3. $K_v$ üzerindeki $L_w \to L_{\sigma w}$ izomorfizmaları $e$ ve $f$'yi korur. Gerisi @cor:lext-local-norm sonucunun 3. maddesinden çıkar.
:::

Demek ki sayı cisimlerinin bir Galois genişlemesi, her yer için, yerel cisimlerin bir Galois genişlemesini verir. Onun grubu, eşlenik alma farkıyla, global grubun bir alt grubudur: $D_{\sigma w} = \sigma D_w\sigma^{-1}$. Sayı cisimlerinin asalları için $D_w$'nin yapısını da @prop:ramk-decomposition önermesinden biliyoruz. Bölüm 6'da onu bütün yerel cisimler için buluyoruz.

Grup bir polinomun çarpanlarını da verir. $L$, ayrılabilir bir $h \in K[x]$ polinomunun parçalanma cismi olsun. $h(x)$'in $K_v$ üzerindeki indirgenemez çarpanları, $D_w$'nin $h(x)$'in kökleri üzerindeki yörüngelerine karşılık gelir, çünkü $D_w$, $h(x)$'in $K_v$ üzerindeki Galois grubudur.

::: example ex:lext-cubic-group ($x^3 - 10$'un parçalanma cismi)
Mertebesi $3$ olan $\zeta$ ile $L = \mathbb{Q}(\sqrt[3]{10}, \zeta)$ olsun. $G$ grubu, üç kökün simetrik grubudur. @ex:lext-cube-root-ten örneğinden, eşlenik alma farkıyla, $D_w$ gruplarını elde ediyoruz.

| $v$ | $x^3 - 10$'un $K_v$ üzerindeki çarpanları | $D_w$ | $e$ | $f$ | $L$'nin yerleri |
|---|---|---|---|---|---|
| $2$, $5$ | derece $3$ | $G$, mertebe $6$ | $3$ | $2$ | $1$ |
| $3$ | dereceler $1$, $2$ | mertebe $2$ | $2$ | $1$ | $3$ |
| $7$ | derece $3$ | mertebe $3$ | $1$ | $3$ | $2$ |
| $11$ | dereceler $1$, $2$ | mertebe $2$ | $1$ | $2$ | $3$ |
| $37$ | dereceler $1$, $1$, $1$ | mertebe $1$ | $1$ | $1$ | $6$ |
| $\infty$ | dereceler $1$, $2$ | mertebe $2$ | | | $3$ |

$p = 2$ ve $p = 5$ için $\mathbb{Q}_p$ cismi $\zeta$'yı içermez, çünkü $p \equiv 2 \pmod 3$'tür. Demek ki kalan sınıfı derecesi $2$ ve yerel derece $6$'dır. $p = 7$ için $\zeta \in \mathbb{Q}_7$'dir ve yerel derece $3$'tür.
:::

::: example ex:lext-zeta-eight (Her asal modülünde indirgenebilir olan bir polinom)
$x^4 + 1$ polinomu, mertebesi $8$ olan bir $\zeta$ birim kökünün $\mathbb{Q}$ üzerindeki minimal polinomudur. $L = \mathbb{Q}(\zeta)$ cisminin grubu $G \cong (\mathbb{Z}/8)^\times$'tir ve bunda her elemanın mertebesi $1$ ya da $2$'dir.

$p$ tek sayı olsun. O zaman $x^4 + 1$, $p$ modülünde ayrılabilirdir. Demek ki çokgenin eğimi $0$ olan yalnız bir kenarı vardır ve hepsinde $e = 1$'dir. $L_w$'nin $\mathbb{Q}_p$ üzerinde, kalan sınıfı cismi üzerinde aşikâr olan bir otomorfizması $\zeta$'yı sabit bırakır, çünkü $x^4 + 1$'in köklerinin sınıfları farklıdır. Demek ki $D_w$, sonlu bir cismin otomorfizmalarının bir grubuna izomorftur ve devirlidir. Dolayısıyla $D_w$'nin mertebesi $1$ ya da $2$'dir ve $x^4 + 1$'in $\mathbb{Q}_p$ üzerinde en az iki çarpanı vardır. Demek ki $p$ modülünde de indirgenebilirdir. $p = 2$ için $2$ modülünde $(x + 1)^4$'tür.

$\mathbb{Q}_2$ üzerinde polinom indirgenemezdir: $(z + 1)^4 + 1 = z^4 + 4z^3 + 6z^2 + 4z + 2$'nin eğimi $-\frac14$ olan yalnız bir kenarı vardır. Demek ki $2$'de $D_w = G$ ve $e = 4$'tür.
:::

::: check chk:lext-galois
1. $L/K$, $n$ dereceli bir Galois genişlemesi olsun ve $v$'nin üstünde tam olarak $n$ yer olsun. $D_w$ ve $L_w$ nedir?
2. $L = \mathbb{Q}(\sqrt2, \sqrt3)$ olsun. $2$, $3$, $5$ ve $23$'ün üstündeki yerler için $D_w$'yi bulun.
3. $\mathbb{Q}$'nun $\mathbb{Q}(\sqrt[3]{10})$ genişlemesinin $3$'ün üstünde $e$'leri farklı olan yerleri vardır. Bu, genişleme hakkında ne söyler?
:::

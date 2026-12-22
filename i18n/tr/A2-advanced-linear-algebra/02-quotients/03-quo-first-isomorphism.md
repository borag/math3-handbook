---
title: Birinci izomorfizma teoremi
source: content/A2-advanced-linear-algebra/02-quotients/03-quo-first-isomorphism.md
source_hash: "d1a7487a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$W$ üzerinde sıfır olan bir doğrusal dönüşüm, $W$'nin aynı yan kümesindeki iki vektörü birbirinden ayıramaz. Bu yüzden $V/W$ üzerinde bir dönüşüm verir. Bu kısım bunu kesin hâle getirir ve her görüntünün bir bölüm uzayı olduğunu göstermek için kullanır.

## Bir bölüm uzayından çıkan dönüşümler

::: theorem thm:quo-universal (Bir bölüm uzayından çıkan dönüşümler)
$W$, $V$'nin bir alt uzayı olsun ve $T \colon V \to U$, $W \subseteq \ker T$ olacak biçimde doğrusal bir dönüşüm olsun. O zaman $\bar{T} \circ q = T$ olacak biçimde, yani $V$ içindeki her $v$ için $\bar{T}(v + W) = T(v)$ olacak biçimde tek bir doğrusal $\bar{T} \colon V/W \to U$ dönüşümü vardır.
:::

::: proof
$\bar{T}(v + W) = T(v)$ olarak tanımlayın. Bu, temsilciye bağlı değildir: $v + W = v' + W$ ise $v - v'$, $W$ içindedir, bu yüzden $T(v) - T(v') = T(v - v') = 0$ olur. Bu, @prop:well-defined-quotient-map içindeki argümandır. $\bar{T}$ doğrusaldır, çünkü $\bar{T}((u + W) + (v + W)) = \bar{T}((u + v) + W) = T(u + v) = T(u) + T(v)$ olur ve katlar için de aynı biçimde gösterilir. Bu özellikte başka dönüşüm yoktur, çünkü $\bar{T} \circ q = T$ eşitliği, her $q(v)$ yan kümesindeki değerini belirler ve $q$ örtendir.
:::

::: lean thm:quo-universal
:::

Bu durumda $T$'nin $V/W$ üzerinden [çarpanlara ayrılma]{.idx}sından söz ederiz: $T$ dönüşümü, önce $q$ bölüm dönüşümü, sonra $\bar{T}$ uygulanarak elde edilir. $W \subseteq \ker T$ koşulu kaldırılamaz. $W$ içinde $T(w) \neq 0$ olan bir $w$ varsa, $0 + W = w + W$ olduğu için $T(0) = 0$ ve $T(w)$ olmak üzere iki değer gerekirdi.

$V/W$'den çıkan her doğrusal dönüşüm bu yolla ortaya çıkar. $S \colon V/W \to U$ doğrusal ise $T = S \circ q$ doğrusaldır ve $W$ üzerinde sıfırdır, ayrıca $\bar{T} = S$ olur. Yani $V/W \to U$ doğrusal dönüşümleri, $W$ üzerinde sıfır olan $V \to U$ doğrusal dönüşümleriyle eşleşir.

## Birinci izomorfizma teoremi

::: theorem thm:quo-first-isomorphism (Birinci izomorfizma teoremi)
$T \colon V \to U$ doğrusal olsun. O zaman $\bar{T}(v + \ker T) = T(v)$ bir izomorfizmadır:
$$ V / \ker T \cong \operatorname{im} T . $$ {#eq:quo-first-iso}
:::

::: proof
@thm:quo-universal teoremini $W = \ker T$ ile uygulayın ve $\bar{T}$'yi $\operatorname{im} T$ üzerine bir dönüşüm olarak görün. Dönüşüm örtendir, çünkü her $T(v)$, $\bar{T}(v + \ker T)$'dir. Dönüşüm birebirdir: $\bar{T}(v + \ker T) = 0$ ise $T(v) = 0$ olur, yani $v$, $\ker T$ içindedir ve $v + \ker T$ sıfır yan kümesidir.
:::

::: lean thm:quo-first-isomorphism
:::

$\ker T$'nin yan kümeleri $T$'nin lifleridir: @thm:solution-structure gereğince $v + \ker T$, $T(x) = T(v)$ olan bütün $x$'lerin kümesidir. Yani teorem, her lifi bir noktaya indirmenin görüntünün bir kopyasını verdiğini söyler. @fig:quo-first-isomorphism içindeki resim bunu $\mathbb{R}^2$'den $\mathbb{R}$'ye giden $T(x, y) = x + y$ için gösteriyor.

::: figure fig:quo-first-isomorphism {fig=a2-quo-first-isomorphism width=0.95}
$T(x, y) = x + y$ dönüşümü. Solda: lifleri $x + y = c$ doğrularıdır, yani $\ker T$'nin yan kümeleridir. Sağda: her lif, $\mathbb{R}$'nin tek bir $c$ noktasına gider. $\bar{T}$ dönüşümü her doğruyu kendi noktasına gönderir ve $\mathbb{R}^2/\ker T \cong \mathbb{R}$ izomorfizmasıdır.
:::

$V$ sonlu boyutlu olduğunda @thm:quo-dimension ve @eq:quo-first-iso, $\dim V - \dim \ker T = \dim \operatorname{im} T$ eşitliğini verir. Bu, A1'deki rank-sıfırlık teoremidir (@thm:rank-nullity-maps), burada yeni bir ispatla. Yeni ispat teoremin neden doğru olduğunu söyler: görüntü, çekirdeği bir noktaya indirilmiş $V$ uzayıdır ve bir alt uzayı indirmek tam olarak onun boyutunu götürür.

::: example ex:quo-polynomials-at-point (Bir noktada sıfır olanlara göre polinomlar)
$V = \mathbb{R}[x]$ olsun ve $T \colon V \to \mathbb{R}$, $p$'yi $p(2)$'ye göndersin. $T$ doğrusaldır ve örtendir; çekirdeği $W$, $p(2) = 0$ olan polinomların kümesidir. @thm:quo-first-isomorphism gereğince $V/W \cong \mathbb{R}$ olur. İki polinom, ancak ve ancak 2'de aynı değeri alıyorlarsa aynı yan kümededir. Burada $V$ ve $W$ sonsuz boyutludur, bu yüzden $\dim V/W$'yi bulmak için @thm:quo-dimension kullanılamaz, ama izomorfizma bunu verir: $\dim V/W = 1$.
:::

::: example ex:quo-matrices-trace (İzi sıfır olanlara göre matrisler)
$\operatorname{tr} \colon M_n(F) \to F$ iz dönüşümü doğrusaldır ve örtendir. Çekirdeği, izi 0 olan matrislerin uzayı $W$'dir. Yani $M_n(F)/W \cong F$ olur ve iki matris, ancak ve ancak izleri aynıysa aynı yan kümededir. @thm:quo-dimension gereğince $\dim W = n^2 - 1$ olur.
:::

::: pitfall pit:quo-not-a-subspace-of-v (Bölüm uzayı bir alt uzay değildir)
$V/W$ uzayı $V$'nin bir alt uzayı değildir. Elemanları $V$'nin vektörleri değil, $V$'nin alt kümeleridir. $W$'nin $V$ içindeki bir tümleyeni $C$, $c \mapsto c + W$ ile $V/W$'ye izomorftur, ama pek çok tümleyen vardır ve $W$ bunlardan birini seçmez. Bölüm uzayı hiçbir seçim gerektirmez; sonraki bölümlerin onu kullanmasının nedeni budur.
:::

::: check chk:quo-first-isomorphism
1. $T \colon \mathbb{R}^3 \to \mathbb{R}^2$, $T(x, y, z) = (x + y, y + z)$ olsun. $\ker T$'nin yan kümelerini betimleyin ve @thm:quo-first-isomorphism içindeki izomorfizmayı verin.
2. $\mathbb{R}^2$ üzerinde $T(x, y) = x$ dönüşümü, $W$, $x$ ekseni olduğunda $\mathbb{R}^2 / W$ üzerinden çarpanlara ayrılır mı? Peki $W$, $y$ ekseni olduğunda?
:::

---
title: Yarı basit operatörler
source: content/A6-modules/10-semisimple-modules/04-ssm-operators.md
source_hash: "0ffff617"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir operatörün modülü

$V$, $k$ cismi üzerinde sonlu boyutlu bir vektör uzayı ve $A$, $V$ üzerinde bir operatör olsun. $k[x]$ üzerindeki $V_A$ modülünde $x \cdot v = Av$ olur (@def:canf-module-of-operator). Bu modülün alt modülleri, $A$'nın değişmez alt uzaylarıdır (@prop:canf-submodules-invariant). Bu yüzden @thm:ssm-equivalent gereğince $V_A$, ancak ve ancak her değişmez alt uzayın değişmez bir tümleyeni varsa yarı basittir. A2 böyle bir operatöre yarı basit dedi ve onu minimal polinomla tanımladı (@def:minp-semisimple). İki tanım örtüşür.

::: theorem thm:ssm-operator (Yarı basit operatörler)
$A$, $k$ cismi üzerinde sonlu boyutlu $V \neq 0$ uzayında minimal polinomu $m_A$ olan bir operatör olsun. O zaman $V_A$, ancak ve ancak $m_A$ birbirinden farklı monik indirgenemez polinomların çarpımı ise yarı basit bir $k[x]$-modülüdür.
:::

::: proof
@thm:snf-elementary gereğince $V_A \cong \bigoplus_{j} k[x]/(p_j^{e_j})$ olur; burada her $p_j$ monik indirgenemez ve $e_j \geq 1$'dir. $m_A$ polinomu $V_A$'nın sıfırlayanını üretir (@prop:canf-annihilator-minpoly), yani son değişmez çarpandır. @thm:snf-elementary teoreminin 2. maddesi gereğince $p$'nin bu çarpandaki üssü, $p_j = p$ olan en büyük $e_j$'dir. Bu yüzden $m_A$, ancak ve ancak her $e_j = 1$ ise farklı indirgenemez polinomların çarpımıdır.

Her $e_j = 1$ ise $V_A$, $k[x]/(p_j)$ basit modüllerinin direkt toplamıdır, dolayısıyla yarı basittir. Şimdi bir $e = e_j \geq 2$ olsun ve $p = p_j$ alalım. $U = k[x]/(p^e)$ toplam terimi $V_A$'nın bir alt modülüdür. @thm:modh-isomorphism-theorems içindeki karşılık gereğince onun alt modülleri $0 \leq i \leq e$ için $(p^i)/(p^e)$ biçimindedir ve bir zincir oluşturur. Bunlar içinde tek basit olan $(p^{e-1})/(p^e)$, $U$'nun tamamı değildir. Bu yüzden $U$ yarı basit değildir ve @prop:ssm-sub-quotient gereğince $V_A$ da değildir.
:::

::: lean thm:ssm-operator
:::

$\mathbb{C}$ üzerinde her indirgenemez polinomun derecesi $1$'dir. Bu yüzden $V_A$, ancak ve ancak $A$ köşegenleştirilebilir ise yarı basittir (@prop:canf-diagonalizable). $\mathbb{R}$ üzerinde dik açılı dönmenin minimal polinomu $m_A = x^2 + 1$'dir, dolayısıyla bu dönme yarı basittir, ama özvektörü yoktur.

::: example ex:ssm-jordan (Bir köşegen matris ve bir Jordan bloğu)
$\mathbb{Q}$ üzerinde $D = \operatorname{diag}(2, 3)$ ve $J = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$ olsun. $D$'nin değişmez alt uzayları $0$, iki eksen ve $\mathbb{Q}^2$'dir ve iki eksen birbirinin tümleyenidir. Bu yüzden $V_D \cong \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 3)$ yarı basittir. $J$ için $\mathbb{Q}v$ doğrusu ancak ve ancak $v$ bir özvektör ise değişmezdir ve $J$'nin özvektörleri birinci eksen üzerindedir. Bu yüzden $J$'nin değişmez alt uzayları $0$, $\mathbb{Q}e_1$ ve $\mathbb{Q}^2$'dir; $\mathbb{Q}e_1$'in değişmez bir tümleyeni yoktur. Burada $V_J \cong \mathbb{Q}[x]/((x - 2)^2)$ ve $m_J = (x - 2)^2$ olur (@fig:ssm-operators).
:::

::: figure fig:ssm-operators {fig=a6-ssm-operators width=0.95}
Solda: $D = \operatorname{diag}(2, 3)$ birim karenin her noktasını bir dikdörtgenin noktasına taşır ve iki değişmez doğru, yani eksenler, vurgu renginde gösterilmiştir. Her biri ötekinin tümleyenidir. Sağda: $J$ Jordan bloğu kareye kayma uygular. Tek değişmez doğrusu birinci eksendir. $0$'dan geçen öteki doğrular yerinde kalmaz, bu yüzden birinci eksenin değişmez bir tümleyeni yoktur.
:::

## Kesin aritmetikle bir test

İspat, çarpanlara ayırma gerektirmeyen bir test verir. $\mathbb{Q}$ üzerinde çalışırız. Sabit olmayan bir $p$ polinomunun türevi $p' \neq 0$ olur ve derecesi daha küçüktür, bu yüzden indirgenemez bir $p$ için $\gcd(p, p') = 1$'dir. $m = p_1^{e_1} \cdots p_r^{e_r}$ yazalım; burada $p_i$ farklı monik indirgenemez polinomlardır. Çarpım kuralı şunu verir:
$$ m' = \sum_{i=1}^r e_i p_i' \, p_i^{e_i - 1} \prod_{j \neq i} p_j^{e_j} . $$ {#eq:ssm-derivative}
Burada $p_i^{e_i - 1}$ her terimi böler. $i$. terim $p_i^{e_i}$ ile bölünmez, çünkü $\mathbb{Q}$'da $e_i \neq 0$ ve $p_i \nmid p_i'$ olur, öteki terimlerin hepsi ise bölünür. Bu yüzden $\gcd(m, m') = p_1^{e_1 - 1} \cdots p_r^{e_r - 1}$ olur ve $m / \gcd(m, m') = p_1 \cdots p_r$, $m$'nin karesiz kısmıdır. Bu, A2'deki @prop:minp-squarefree önermesidir; karesiz kısım da ek olarak elde edilir.

::: algorithm alg:ssm-test (Bir operatörün yarı basitliğini test etmek)
Girdi: $\mathbb{Q}$ üzerinde $n \times n$ bir $A$ matrisi, $n \geq 1$. Çıktı: $m_A$, onun karesiz kısmı $r$ ve $V_A$'nın yarı basit olup olmadığı.

1. $m \gets A$'nın son değişmez çarpanı, yani $m_A$
2. $g \gets \gcd(m, m')$ olsun; Öklid algoritmasıyla bulun ve monik yapın
3. $r \gets m / g$
4. $m$'yi, $r$'yi ve $g = 1$ olup olmadığını döndürün
:::

::: lean alg:ssm-test
:::

Değişmez çarpanlar, $V_A$'yı sunan $\mathbb{Q}[x]$ üzerindeki $xI - A$ matrisinin Smith biçiminden gelir (@thm:canf-presentation). `examples/A6/semisimple` içindeki `Test` fonksiyonu, A4'ün `canonical` paketinin değişmez çarpanlarıyla algoritmayı izler:

```go file=examples/A6/semisimple/semisimple.go region=test
m = Monic(ds[len(ds)-1]) // the minimal polynomial is the last invariant factor
g := GCD(m, Deriv(m))
r, _ = qx.DivMod(m, g)
return m, r, g.Deg() == 0
```

@ex:ssm-jordan içindeki $J$ için $m = (x - 2)^2$, $g = x - 2$ ve $r = x - 2$ çıkar, dolayısıyla $V_J$ yarı basit değildir. $A = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ için $m = x^2 + 1$ ve $g = 1$ çıkar. $\operatorname{diag}(J, 5)$ blok matrisi için $m = (x - 2)^2 (x - 5)$ ve $r = (x - 2)(x - 5)$ çıkar. Paketin testleri bu durumları kontrol eder.

::: pitfall pit:ssm-derivative-char-p (Test, karakteristik $0$ ya da sonlu cisim ister)
@eq:ssm-derivative eşitliğinden sonraki argüman $e_i \neq 0$ ve $p_i' \neq 0$ koşullarını kullanır. İkisi de $p$ karakteristiğinde bozulabilir. $K = \mathbb{F}_p(t)$ ve $m = x^p - t$ olsun. Bu polinom $K$ üzerinde indirgenemezdir, bu yüzden $m$'nin eşlik matrisi $A$ basit bir $V_A \cong K[x]/(m)$ modülü verir. Ama $m' = p x^{p-1} = 0$ olur, yani $\gcd(m, m') = m$ çıkar ve @alg:ssm-test testi $K$ üzerinde çalıştırılırsa $V_A$'nın yarı basit olmadığını söyler. Sonlu bir cisim üzerinde her indirgenemez $p_i$ için $p_i' \neq 0$ olur. O zaman ancak ve ancak $m$'nin kare çarpanı yoksa $g = 1$ olur, yani testin cevabı doğrudur. $\operatorname{char} k$ bir $e_i$'yi bölüyorsa $r$ kısmı yanlış olabilir.
:::

$\mathbb{R}$ üzerinde indirgenemez polinomların derecesi $1$ ya da $2$'dir. Kökleri $a \pm bi$, $b \neq 0$ olan ikinci dereceden gerçek bir polinom, $\mathbb{R}[x]/((x - a)^2 + b^2)$ basit modülünü verir. $1, (x - a)/b$ tabanında $x$ operatörünün matrisi $\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ olur; bu, bir dönmenin ardından bir ölçeklemedir. Bu yüzden gerçek bir operatör, ancak ve ancak $(c)$ blokları ve bu biçimdeki bloklarla kurulmuş bir blok köşegen matrise benzerse yarı basittir.

::: check chk:ssm-operators
1. $\mathbb{Q}$ üzerinde $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ için $V_A$ yarı basit midir?
2. $N \neq 0$ nilpotent olsun. $V_N$'nin yarı basit olmadığını gösterin.
3. $A$, $A^2 = -I$ olan gerçek bir matris olsun. $V_A$, $\mathbb{R}$ üzerinde yarı basit midir?
:::

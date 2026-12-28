---
title: "Güçlü çözümler"
source: content/N11-elliptic-equations/10-krylov-safonov/03-eks-strong.md
source_hash: "fde0ba73"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teklik

$U \subset \mathbb{R}^n$ sınırlı ve açık olsun ve $L$, @eq:ecz-operator operatörü olsun:
$$ Lu = -A : D^2 u + b \cdot \nabla u + cu , $$ {#eq:eks-operator}
burada $A$ ölçülebilirdir ve sınırları $a_0$ ile $a_1$'dir, $b$ ve $c$ ise ölçülebilir ve sınırlıdır. Alexandrov maksimum ilkesi, ikinci türevleri pürüzlü iki fonksiyonu, @cor:emx-comparison sonucunun $C^2$ sınıfından iki fonksiyonu karşılaştırdığı kadar kolay karşılaştırır.

::: corollary cor:eks-uniqueness (Karşılaştırma ve teklik)
$c \ge 0$ olsun ve $u, v \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$, $U$'da hemen her yerde $Lu \le Lv$ ve $\partial U$ üzerinde $u \le v$ ile verilsin. O zaman $U$'da $u \le v$'dir. Özel olarak, her $f$ ve her $g$ için $U$'da hemen her yerde $Lu = f$ ve $\partial U$ üzerinde $u = g$ olan en çok bir $u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$ vardır.
:::

::: proof
$w = u - v$ fonksiyonu $Lw \le 0$'ı sağlar ve $\partial U$ üzerinde $w \le 0$'dır. $f = 0$ ve $m = 0$ ile @prop:eks-abp-drift $\max w \le 0$ verir. $b = 0$ için @thm:eks-abp yeterlidir. Dirichlet probleminin iki çözümü iki sırada da karşılaştırılır.
:::

$A$'nın sürekliliği gerekmez. Bu, @prop:eks-nonuniqueness ile birlikte @sec:eks-opening kısmındaki soruyu yanıtlar: $W^{2,p}$ uzayları arasında $W^{2,n}$, bütün sınırlı ölçülebilir $A$'lar için teklik veren en büyük uzaydır.

$c$ bir yerde negatifse teklik bozulabilir; $(0, \pi)$ üzerinde $-u'' - u = 0$ için böyledir. Ama bölge yeterince küçükse teklik geçerlidir.

::: proposition prop:eks-small-volume (Küçük hacim)
$u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$, $U$'da hemen her yerde $Lu \le 0$ ve $\partial U$ üzerinde $u \le 0$ ile verilsin. Burada $c$'nin işareti serbesttir. $d$, $U$'nun çapı ve $C$, @prop:eks-abp-drift önermesindeki sabit olsun.
$$ C \, d \, |U|^{1/n} \, \sup_U c_- < 1 , $$ {#eq:eks-small-volume}
ise $U$'da $u \le 0$'dır.
:::

İspat kısadır (@exr:eks-small-volume). Bölüm 5 aynısını $-\Delta$ ve zayıf çözümler için @prop:emx-small-volume önermesinde Poincaré eşitsizliğiyle ispatladı. Yeni olan nokta, $A$ ile $b$'nin yalnızca ölçülebilir olması ve diverjans biçiminin bulunmamasıdır.

::: example ex:eks-small (Ne kadar küçük?)
$A = I$, $b = 0$ ve bir $\kappa > 0$ sabitiyle $c = -\kappa$ olsun. O zaman $C$ olarak @eq:eks-abp içindeki $C_n$'yi alabiliriz, yani $C = C_n$. Boyut $1$'de, uzunluğu $l$ olan bir aralık üzerinde $C_1 = \frac12$'dir ve @eq:eks-small-volume $\kappa \, l^2 < 2$ der. Kesin koşul $\kappa \, l^2 < \pi^2$'dir. Düzlemde yarıçapı $R$ olan bir disk için $C_2 = \frac{1}{2 \sqrt\pi}$, $d = 2R$ ve $|U|^{1/2} = \sqrt\pi \, R$'dir. Demek ki @eq:eks-small-volume $\kappa R^2 < 1$ der ve kesin koşul $\kappa R^2 < 5.783$'tür; bu sayı birim diskin birinci özdeğeridir. Sınır keskin değildir, ama $b = 0$ ise aynı sayı $a_0 = 1$ olan bütün matrisler için işe yarar.
:::

## Dirichlet problemi

@sec:ecz-solvability kısmında $-\Delta u = f$'yi $W^{2,p}$'de çözdük ve genel katsayılar için bir adım eksikti: @cor:ecz-uniqueness sonucunun gerektirdiği teklik. Şimdi $p \ge n$ için ona sahibiz.

::: theorem thm:eks-solvability (Güçlü çözümler için Dirichlet problemi)
$U$ sınırlı ve sınırı $C^\infty$ sınıfından olsun ve $1 < p < \infty$ ile $p \ge n$ olsun. $A$ simetrik, $\bar U$ üzerinde sürekli ve sınırları $a_0$ ile $a_1$ olsun. $b$ ve $c$ ölçülebilir ve sınırlı, $c \ge 0$ olsun. Her $f \in L^p(U)$ için $U$'da hemen her yerde $Lu = f$ olan yalnız bir $u \in W^{2,p}(U) \cap W_0^{1,p}(U)$ vardır. Bu $u$ şunu sağlar:
$$ \lVert u \rVert_{W^{2,p}(U)} \le C \, \lVert f \rVert_{L^p(U)} , $$ {#eq:eks-solvability}
burada $C$ yalnızca $U$'ya, $p$'ye, $a_0$'a, $a_1$'e, $|b| + c$'nin bir sınırına ve $A$'nın süreklilik modülüne bağlıdır.
:::

::: proof
Plan [[method-of-continuity|süreklilik yöntemidir]]. $X = W^{2,p}(U) \cap W_0^{1,p}(U)$, $W^{2,p}(U)$'nun normuyla alınsın, $Y = L^p(U)$ olsun ve $t \in [0, 1]$ için $L_t$ şöyle tanımlansın:
$$ L_t = (1 - t)(-\Delta) + tL . $$ {#eq:eks-path}
$X$, $W^{2,p}(U)$'nun kapalı bir alt uzayıdır, dolayısıyla bir Banach uzayıdır ve $L_t$, $X$'ten $Y$'ye sınırlıdır.

*Bütün $t$'ler için tek bir sabit.* $L_t$'nin matrisi $A_t = (1 - t) I + tA$'dır. Özdeğerleri $\min(1, a_0)$ ile $\max(1, a_1)$ arasındadır ve $A$'nın bir süreklilik modülü $A_t$ için de bir süreklilik modülüdür. Alt mertebeli $tb$ ve $tc$ katsayılarının sınırları $b$ ve $c$'ninkilerdir. Demek ki @thm:ecz-global, $t$'ye bağlı olmayan bir $C'$ sabiti verir ve
$$ \lVert u \rVert_{W^{2,p}(U)} \le C' \big( \lVert u \rVert_{L^p(U)} + \lVert L_t u \rVert_{L^p(U)} \big) \qquad \text{şunların hepsi için: } u \in X . $$ {#eq:eks-uniform-global}

*$u$'lu terim.* $u \in X$ olsun. $2p > n$ olduğundan $u$, $\bar U$ üzerinde süreklidir (@thm:esm-embedding) ve $\partial U$ üzerinde $u = 0$'dır (@thm:esb-trace-kernel). $p \ge n$ olduğundan $u \in W^{2,n}(U)$'dur. Demek ki @prop:eks-abp-drift, $L_t$ operatörüyle $u$ ve $-u$ için geçerlidir ve
$$ \lVert u \rVert_{L^p(U)} \le |U|^{1/p} \max_{\bar U} |u| \le C'' \, \lVert L_t u \rVert_{L^n(U)} \le C''' \, \lVert L_t u \rVert_{L^p(U)} . $$ {#eq:eks-uniform-sup}
Son adım $p \ge n$ ile Hölder eşitsizliğidir. Önermedeki sabit $\lVert tb \rVert_{L^n} \le \lVert b \rVert_{L^n}$'ye ve $\min(1, a_0)$'a bağlıdır, ama $t$'ye bağlı değildir.

*Son.* İki kestirim gereğince her $u \in X$ ve her $t$ için $\lVert u \rVert_X \le C \, \lVert L_t u \rVert_Y$'dir. $L_0 = -\Delta$ operatörü @thm:ecz-solvability gereğince $X$'i $Y$'nin üzerine gönderir. Demek ki @thm:esc-continuity, $L_1 = L$'nin $X$'ten $Y$'ye bir bijeksiyon olduğunu gösterir ve @eq:eks-solvability eşitsizliğini verir.
:::

İki kestirimin görevleri farklıdır. @thm:ecz-global ikinci türevleri denetler ve $A$'nın sürekli olmasını gerektirir. Maksimum ilkesi $u$'nun büyüklüğünü denetler ve $p \ge n$'yi gerektirir. Boyut $1$'de teorem $p > 1$ için geçerlidir.

*Sınır değerleri.* $G \in W^{2,p}(U)$ olsun. $u - G \in W_0^{1,p}(U)$ ile $U$'da $Lu = f$ probleminin yalnız bir $u \in W^{2,p}(U)$ çözümü vardır: teoremi, $f - LG$ sağ tarafıyla $u - G$'ye uygulayın.

*Daha küçük üsler.* Sürekli $A$ için teorem, $1 < p < \infty$ olan bütün $p$'ler için doğrudur [@gilbargtrudinger2001, Teorem 9.15]. Önce $Lu = 0$'ın $W^{2,p}(U) \cap W_0^{1,p}(U)$'daki bir çözümünün her $q < \infty$ için $W^{2,q}(U)$'da olduğu gösterilir, sonra $q \ge n$ için teklik kullanılır. Biz bunu kullanmıyoruz. Bunu @prop:eks-nonuniqueness ile karşılaştırın: orada $A$'nın yalnız bir sıçraması vardır ve küçük $p$ için teorem yanlıştır.

::: example ex:eks-three-classes (Üç çözüm sınıfı)
$U$'nun sınırı pürüzsüz olsun ve $f \in C^\infty(\bar U)$ olsun. $\partial U$ üzerinde $u = 0$ ile $-A : D^2 u = f$ için şimdi üç yanıtımız var. $A$, $\bar U$ üzerinde Hölder sürekliyse @thm:esc-solvability gereğince $u \in C^{2,\gamma}(\bar U)$'dur. $A$ sürekliyse @thm:eks-solvability gereğince her $p < \infty$ için $u \in W^{2,p}(U)$'dur, dolayısıyla her $\gamma < 1$ için $u \in C^{1,\gamma}(\bar U)$'dur. $A$ yalnızca ölçülebilirse $W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$'da en çok bir çözüm vardır ve bu bölümün hiçbir teoremi bir çözüm vermez. Düzlem bir istisnadır: orada @exr:eks-plane, dışbükey $U$ için $W^{2,2}(U)$'da bir çözüme götürür.
:::

::: check chk:eks-strong
1. @thm:eks-solvability boyut $2$'de hangi $p$'ler için geçerlidir ve $p = 1.5$ için hangi adım işlemez?
2. $c \ge 0$ ve $U$'da $Lu = 0$ olsun ve $u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$'nun $\partial U$ üzerindeki değerleri $g$ olsun. $\max_{\bar U} |u| \le \max_{\partial U} |g|$ olduğunu gösterin.
3. @eq:eks-path yoluna neden $L_0 = -\operatorname{div}(A \nabla u)$'dan başlayamayız?
:::

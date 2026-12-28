---
title: "Kısmi integrasyon yok"
source: content/N11-elliptic-equations/10-krylov-safonov/01-eks-opening.md
source_hash: "c92be801"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Zayıf biçimi olmayan bir denklem

Şu denklemi ele alın:
$$ -\sum_{i,j=1}^n a_{ij}(x) \, \partial_{ij} u = f . $$ {#eq:eks-equation}
$a_{ij}$'lerin türevleri sınırlıysa bunu $b_j = \sum_i \partial_i a_{ij}$ ile $-\operatorname{div}(A \nabla u) + b \cdot \nabla u = f$ olarak yazabiliriz ve Bölüm 3 uygulanır. $a_{ij}$'ler yalnızca ölçülebilirse böyle bir $b$ yoktur. Bir türevi $u$'dan bir test fonksiyonuna taşıyamayız, çünkü türev $a_{ij}$'nin üzerine de düşerdi. Demek ki @eq:eks-equation denkleminin zayıf biçimi yoktur ve $u$'nun ikinci türevleri olmalıdır.

Bölüm 7'deki güçlü bir çözümün ikinci türevleri vardır: bir $p$ için $W^{2,p}_{\mathrm{loc}}(U)$'dadır ve denklem hemen her yerde sağlanır. Sürekli $A$ için o bölümün kestirimleri $1 < p < \infty$ olan bütün $p$'ler için geçerlidir. O zaman $p$'nin seçimi yalnızca bir zevk meselesi midir? Değildir ve @pit:ecz-discontinuous bunun nedenini zaten gösterdi. Bu örneğe yeniden, sayılarla bakıyoruz.

::: proposition prop:eks-nonuniqueness (İki çözüm)
$n \ge 2$, $b > n - 2$, $\gamma = 1 - \frac{n-1}{1+b}$ olsun ve $A$ şöyle tanımlansın:
$$ A(x) = I + b \, \frac{x \otimes x}{|x|^2} \qquad (x \ne 0) . $$ {#eq:eks-radial-matrix}
O zaman $0 < \gamma < 1$'dir ve $A$'nın $x$ yönünde $1 + b$ özdeğeri, $x$'e ortogonal bütün yönlerde $1$ özdeğeri vardır. $u(x) = |x|^\gamma - 1$ fonksiyonu $0$ dışında $B_1$'de $A : D^2 u = 0$'ı sağlar ve $\partial B_1$ üzerinde $u = 0$'dır. Ancak ve ancak $p < \frac{n}{2 - \gamma}$ ise $W^{2,p}(B_1)$'dedir.
:::

$|x|^\gamma$'nın ikinci türevleri ışın boyunca $\gamma (\gamma - 1) |x|^{\gamma - 2}$, ona dik yönlerde $\gamma |x|^{\gamma - 2}$'dir. Demek ki $A : D^2 u = \gamma \, |x|^{\gamma - 2} \big( (1 + b)(\gamma - 1) + n - 1 \big)$'dir ve parantez, $\gamma$'nın seçimi gereğince $0$'dır. Kontrolün geri kalanı @exr:eks-nonuniqueness alıştırmasıdır.

::: pitfall pit:eks-almost-everywhere (Hemen her yerde sağlanan bir denklem yetmez)
$1 \le p < \frac{n}{2-\gamma}$ için $B_1$'de $A : D^2 u = 0$, $\partial B_1$ üzerinde $u = 0$ Dirichlet probleminin $W^{2,p}(B_1)$'de iki çözümü vardır ve $|x|^\gamma - 1$'in bütün katları da çözümdür. Katsayılar sınırlıdır ve yalnızca bir noktada sıçrar. $u$ fonksiyonu $\bar B_1$ üzerinde süreklidir. Hatta içeride bir kesin minimumu vardır, dolayısıyla onun için hiçbir maksimum ilkesi geçerli değildir.
:::

::: example ex:eks-numbers (Boyut 3'te sayılar)
$n = 3$ olsun. $b = 4$ için $\gamma = 1 - \frac25 = 0.6$ elde ederiz ve $u = |x|^{0.6} - 1$, tam olarak $p < \frac{3}{1.4} = 2.1429$ için $W^{2,p}(B_1)$'dedir. $b = 9$ için sayılar $\gamma = 0.8$ ve $p < 2.5$, $b = 2$ için $\gamma = \frac13$ ve $p < 1.8$'dir. Genel olarak sınır $\frac{3(1+b)}{3+b}$'dir. $b$ ile artar ve $3$'ün altında kalır (@fig:eks-exponent).
:::

::: figure fig:eks-exponent {fig=n11-eks-exponent width=0.8}
Boyut $n = 3$'te @prop:eks-nonuniqueness önermesindeki $\frac{n}{2 - \gamma} = \frac{3(1+b)}{3+b}$ sınırı, $b$'ye karşı. Eğrinin altındaki gölgeli bölgede bulunan $p$'ler için $|x|^\gamma - 1$ fonksiyonu $W^{2,p}(B_1)$'de ikinci bir çözümdür. Kesikli çizgi $p = n$'dir.
:::

## $n$ üssü

$\gamma < 1$ olduğundan $\frac{n}{2 - \gamma}$ sınırı her zaman $n$'den küçüktür ve $b \to \infty$ iken $n$'ye yakınsar. Demek ki her $p < n$ için, $W^{2,p}$'de tekliğin bozulduğu bir matris vardır. Örnek $p = n$ hakkında hiçbir şey söylemez. Gerçekte teklik orada her sınırlı ölçülebilir $A$ için geçerlidir (@cor:eks-uniqueness). Demek ki $n$ keskin bir sınırdır: $p \ge n$ için çözüm biriciktir, $p < n$ için biricik olmayabilir.

$n$ nereden gelir? $D^2 u$'nun determinantı, $n$ tane ikinci türevin çarpımlarının bir toplamıdır, dolayısıyla $u \in W^{2,n}$ ise integrallenebilirdir. Determinant da bir hacimdir: $x \mapsto \nabla u(x)$ dönüşümünün ne kadar uzattığını söyler. Sonraki kısım bunu kullanır.

Boyut $n = 1$'de örnek yoktur. Denklem $-a u'' = f$'dir ve $-u'' = f / a$ ile aynıdır. Eliptiklik, $a$ ile bölmeyi zararsız kılar.

::: check chk:eks-opening
1. $n = 2$ olsun. @prop:eks-nonuniqueness hangi $b$'ler için ikinci bir çözüm verir ve $b = 1$ ise $p$ için sınır nedir?
2. @cor:emx-comparison neden @prop:eks-nonuniqueness ile çelişmez?
3. $A(0)$ uygun seçildikten sonra, @eq:eks-radial-matrix matrisi hangi $b$ için $0$'da süreklidir?
:::

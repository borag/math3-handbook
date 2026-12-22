---
title: Alıştırmalar
source: content/G2-classical-geometry/08-projective-plane/exercises.md
source_hash: "9604ca57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rpp-join-example {level=1}
$\mathbf{P}^2(\mathbb{R})$ içinde $[1 : 2 : 1]$ ve $[0 : 1 : 3]$ noktalarından geçen doğruyu bulun. Bu doğru, sonsuzdaki $z = 0$ doğrusunu nerede keser?
:::

::: exercise exr:rpp-infinity-example {level=1}
$\mathbb{R}^2$ içindeki $y = 2x + 1$ doğrusunun sonsuzdaki noktasını bulun. $\mathbb{R}^2$ içindeki başka hangi doğrular bu noktadan geçer?
:::

::: exercise exr:rpp-f5-count {level=1}
$\mathbf{P}^2(\mathbb{F}_5)$ düzleminin kaç noktası ve kaç doğrusu vardır? Her doğrunun kaç noktası vardır ve düzlemin noktalarından kaçı $z = 0$ doğrusu üzerindedir?
:::

::: exercise exr:rpp-dual-pappus {level=2}
@thm:rpp-pappus teoreminin dualini yazın. Dual konfigürasyonun resmini $\mathbb{R}^2$ içinde çizin.
:::

::: exercise exr:rpp-order-two {level=2}
Mertebesi $2$ olan her projektif düzlemin Fano düzlemine izomorf olduğunu ispatlayın. Bir doğruyu çıkarın ve @thm:rpp-affine-completion teoremini ve Bölüm 1'deki mertebesi $2$ olan afin düzlemleri kullanın.
:::

::: exercise exr:rpp-affine-minus-line {level=2}
@thm:rpp-affine-completion teoreminin 2. maddesini ispatlayın. Önce, $m, m' \ne \ell$ olan iki doğrunun çıkarmadan sonra ancak ve ancak $\ell$ üzerinde kesişiyorlarsa paralel olduğunu gösterin.
:::

::: exercise exr:rpp-desargues-special {level=2}
$\mathbf{P}^2(\mathbb{R})$ içindeki $z = 1$ haritasında $O = (0, 0)$, $A = (1, 0)$, $B = (0, 1)$, $C = (1, 1)$ ve $A' = (2, 0)$, $B' = (0, 3)$, $C' = (2, 2)$ olsun. Üçgenlerin $O$ noktasından perspektif olduğunu kontrol edin. @thm:rpp-desargues teoremindeki $P$, $Q$, $R$ noktalarını ve bunlardan geçen doğruyu bulun.
:::

::: exercise exr:rpp-f7-pappus {level=2 compute=true}
$\mathbf{P}^2(\mathbb{F}_7)$ içindeki $57$ doğruyu noktalarıyla birlikte listelemek için examples/G2/projective paketini kullanın. İki doğru seçin ve her birinde üç nokta alın, @thm:rpp-pappus teoremindeki üç $C_{ij}$ noktasını hesaplayın ve bunların doğrusal olduğunu kontrol edin. Sonra bütün doğru çiftleri üzerindeki konfigürasyonları sayın.
:::

::: exercise exr:rpp-desargues-lift {level=3}
@thm:rpp-desargues teoremini @prop:rpp-desargues-space önermesinden ispatlayın. $\mathbf{P}^2(F)$ düzlemini $\mathbf{P}^3(F)$ içindeki $w = 0$ düzlemi olarak görün. Bu düzlemin dışında bir $S$ noktası, $SB$ doğrusu üzerinde de $S$ ve $B$ dışında bir $B''$ noktası seçin. $OB''$ doğrusunun $SB'$ doğrusunu bir $B'''$ noktasında kestiğini gösterin. Önermeyi $AB''C$ ve $A'B'''C'$ üçgenlerine uygulayın ve $S$ noktasından düzleme geri izdüşürün.
:::

::: exercise exr:rpp-moulton-fails {level=3}
@ex:rpp-moulton-plane örneğindeki Moulton düzleminde $O = (-2, 1)$, $A = (-2, 2)$, $B = (0, 5)$, $C = (1, 3)$ ve $A' = (-2, 4)$, $B' = (2, 9)$, $C' = (\frac{5}{2}, 4)$ olsun. Üçgenlerin Moulton düzleminde $O$ noktasından perspektif olduğunu gösterin. $P$, $Q$ ve $R$ noktalarını bulun ve bunların aynı Moulton doğrusu üzerinde olmadığını gösterin.
:::

::: exercise exr:rpp-counting-axioms {level=3}
$n \ge 2$ olsun. Sonlu bir geliş yapısının $n^2 + n + 1$ noktası olsun. Her doğrunun $n + 1$ noktası olsun, her nokta $n + 1$ doğru üzerinde bulunsun ve birbirinden farklı herhangi iki nokta tek bir doğru üzerinde yer alsın. Birbirinden farklı herhangi iki doğrunun tek bir noktada kesiştiğini ispatlayın.
:::

::: exercise exr:rpp-fano-axiom {level=3}
Bir tam dörtgenin dört köşesi ve altı kenarı vardır. Üç köşegen noktası, karşılıklı kenarların ortak noktalarıdır: $AB \cap CD$, $AC \cap BD$, $AD \cap BC$. $\mathbf{P}^2(F)$ içinde köşeleri $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$, $[1 : 1 : 1]$ olan dörtgen için, köşegen noktalarının ancak ve ancak $F$ içinde $1 + 1 = 0$ ise doğrusal olduğunu ispatlayın. $F = \mathbb{F}_2$ durumunu @fig:rpp-fano içindeki resimde kontrol edin.
:::

::: exercise exr:rpp-desargues-space-converse {level=4 source=field1987}
Desargues önce uzayda çalıştı. $ABC$ ve $A'B'C'$, $\mathbf{P}^3(F)$ içindeki iki farklı düzlemde bulunan üçgenler olsun ve $A \ne A'$, $B \ne B'$, $C \ne C'$ olsun. $AB$ ile $A'B'$ doğrularının, $AC$ ile $A'C'$ doğrularının ve $BC$ ile $B'C'$ doğrularının kesiştiğini varsayın. $AA'$, $BB'$, $CC'$ doğrularının ortak bir noktadan geçtiğini ispatlayın.
:::

::: exercise exr:rpp-moulton-affine {level=4 source=moulton1902}
Moulton düzleminin bir afin düzlem olduğunu ispatlayın. İki noktanın tek bir Moulton doğrusu üzerinde bulunduğunu ve bir doğrunun dışındaki bir noktadan tek bir paralel geçtiğini gösterin. Kırık bir doğrunun eğimini, $x$ ekseninin üstündeki eğimi olarak alın.
:::

::: exercise exr:rpp-bruck-ryser {level=4 source=bruck1949}
$n \le 30$ olan ve asal kuvvet olmayan sayıları listeleyin. Bruck ve Ryser teoremi bunlardan hangilerini projektif düzlemlerin mertebesi olarak dışlar? Mertebe $10$'un dışlandığı göz önüne alınırsa [@lam1991], bunlardan hangileri için soru hâlâ açıktır?
:::

::: exercise exr:rpp-incidence-matrix {level=4 source=lam1991}
Mertebesi $n$ olan bir projektif düzlemin noktalarını ve doğrularını $1$'den $N = n^2 + n + 1$'e kadar numaralandırın. $M$ geliş matrisinin $i$. satırı ve $j$. sütunundaki elemanı, $i$ noktası $j$ doğrusu üzerindeyse $1$, değilse $0$'dır. $M M^{T} = nI + J$ olduğunu ispatlayın. Burada $J$, birlerden oluşan matristir. Buradan $M$ matrisinin $\mathbb{R}$ üzerinde tersinir olduğunu çıkarın. Lam'ın taraması, $n = 10$ için $M$ matrisinin satırlarının gerdiği $\mathbb{F}_2$ üzerindeki kodu inceledi.
:::

## Konuşalım

- Projektif düzlem, kimsenin ziyaret edemeyeceği noktalar ekler. Sonsuzdaki doğru uzay hakkında bir olgu mudur, yoksa uzayın resimleri hakkında bir olgu mu? Orijinden geçen doğrular modeli hangi cevabı verir?
- Pappus teoremi yalnızca noktalar ve doğrular hakkında bir ifadedir, ama çarpmanın değişmeli olup olmadığına karar verir. Noktalar ve doğrular hakkında bir ifade, sayılar hakkındaki başka hangi olguları ortaya çıkarabilir?

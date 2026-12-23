---
title: "Tek bir denklemden iki türev"
source: content/N11-elliptic-equations/04-l2-regularity/01-edq-opening.md
source_hash: "60c76c23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Özdeşlik ve eksik olan

Bir $u \in C_c^\infty(\mathbb{R}^n)$ fonksiyonu için iki kısmi integrasyon türevlerin yerini değiştirir:
$$ \int \partial_{ij} u \, \partial_{ij} u \, dx = -\int \partial_{j} u \, \partial_{iij} u \, dx = \int \partial_{jj} u \, \partial_{ii} u \, dx . $$
$i$ ve $j$ üzerinden toplam şudur:
$$ \int |D^2 u|^2 \, dx = \int (\Delta u)^2 \, dx . $$ {#eq:edq-identity}
@lem:ewk-hessian bunu her $u \in H_0^2(U)$'ya genişletir. @fig:edq-opening bir örnek gösteriyor. Şimdi $u$, $f \in L^2(U)$ ile $-\Delta u = f$'nin bir zayıf çözümü olsun. @eq:edq-identity eşitliğini sağdan sola okumak ve $D^2 u \in L^2$ sonucunu çıkarmak isteriz. Üç şey eksiktir.

1. *Türevler.* Özdeşlik, ikinci türevleri olan fonksiyonlar için geçerlidir. Bizim $u$'nun yalnızca bir türevi vardır. İkinci türevlerin var olduğunu ispatlamalıyız ve onları içeren bir formül bunu ispatlayamaz.
2. *Kompakt destek.* Bir çözüm $\partial U$'nun yakınında sıfır olmaz. Onu kesmeliyiz ve kesme, $u$ ve $\nabla u$ içeren yeni terimler doğurur.
3. *Sınır.* $\partial U$'ya kadar gidildiğinde hiç kesemeyiz. Orada belirleyici olan sınırın biçimidir.

@sec:edq-quotients, @sec:edq-caccioppoli ve @sec:edq-boundary bu noktaları bu sırayla yanıtlar.

## Bir değişkende

$1$ boyutta denklemin kendisi biricik ikinci türevi içerir. $(0, 1)$ üzerinde zayıf anlamda, $f \in L^2$ ile $-u'' = f$ olsun. Bu, $-f$'nin $u'$'nün zayıf türevi olduğunu söyler, dolayısıyla $u \in H^2(0, 1)$'dir. Bir katsayı varken zaten görülecek bir şey vardır.

::: example ex:edq-jump (Sıçrayan bir katsayı)
@ex:ewk-wall örneğindeki $u$ sıcaklığı, sol yarıda $A = 1$ ve sağ yarıda $A = 4$ ile, $(0, 1)$ üzerinde $-(A u')' = 0$'ı çözer. $A u' = -1.6$ akısı sabittir, dolayısıyla olabildiğince pürüzsüzdür. Ama $u'$, $x = \frac12$'de $-1.6$'dan $-0.4$'e sıçrar. Sıçraması olan bir fonksiyonun $L^2$'de zayıf türevi yoktur, dolayısıyla $u \notin H^2$'dir.

Genel olarak, bir $q$ sabitiyle $u' = \frac{q}{A}$'dır. Demek ki $A$ Lipschitz ise $u' \in H^1(0, 1)$'dir, çünkü o zaman $\frac1A$ da Lipschitz'dir (@prop:esb-lipschitz). $u$'nun türevi $A$ kadar pürüzsüzdür, daha pürüzsüz değildir.
:::

Demek ki katsayılar üzerinde bir koşul gereklidir. @sec:edq-interior kısmının teoremi Lipschitz katsayılar ister.

## İspatın planı

Bir an için $u$'nun pürüzsüz olduğunu varsayın ve $\zeta$ bir kesme fonksiyonu olsun. $\int \nabla u \cdot \nabla v \, dx = \int f v \, dx$ zayıf denklemine $v = -\partial_k (\zeta^2 \partial_k u)$ koyun ve $\partial_k$'yi öteki çarpana taşıyın. Sol taraf şuna dönüşür:
$$ \int \nabla \partial_k u \cdot \nabla (\zeta^2 \partial_k u) \, dx = \int \zeta^2 |\nabla \partial_k u|^2 \, dx + 2 \int \zeta \, \partial_k u \, \nabla \partial_k u \cdot \nabla \zeta \, dx . $$
Sağdaki birinci terim istediğimiz terimdir. İkincisi, ikinci türevleri yalnızca birinci kuvvetten içerir, dolayısıyla birinci terimin küçük bir parçası onu yutar. Bütün hesap budur.

Bir zayıf çözüm için bu $v$'ye izin yoktur, çünkü $u$'nun iki türevini içerir ve bir türevi daha olması gerekir. Çıkış yolu, $\partial_k$'nin yerine $h$ adımlı fark bölümünü koymaktır. O zaman $v$, $u$'nun kaydırılmış kopyalarının pürüzsüz çarpanlarla bir toplamıdır ve $u$ kadar iyidir. Hesap aynı kalır ve sınır $h$'ye bağlı değildir.

::: check chk:edq-opening
1. $u = x^2 - y^2$ için $\Delta u = 0$ ve $|D^2 u|^2 = 8$'dir. Bu, @eq:edq-identity ile neden çelişmez?
2. $(0, 2\pi)^2$ karesi üzerinde $u = \sin x \, \sin 2y$ için @eq:edq-identity eşitliğinin iki tarafını da hesaplayın. $u$'nun desteği kompakt olmadığı hâlde özdeşlik neden geçerlidir?
3. $(-1, 1)$ üzerinde $A(x) = 1 + \sqrt{|x|}$ olsun ve $u' \ne 0$ ile $(A u')' = 0$ olsun. $u \in H^2(-1, 1)$ midir?
:::

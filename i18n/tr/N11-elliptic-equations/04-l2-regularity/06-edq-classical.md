---
title: "Sonunda klasik çözümler"
source: content/N11-elliptic-equations/04-l2-regularity/06-edq-classical.md
source_hash: "c1fdb9bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çember kapanır

N9, $U$'da $-\Delta u = f$ ve $\partial U$ üzerinde $u = g$ olan, $C^2$ sınıfından bir fonksiyon istiyordu. Çoğu bölge için, sınıra kadar pürüzsüz olan bir tanesinin var olup olmadığını söyleyemiyordu. Şimdi söyleyebiliriz. $C^\infty(\bar U)$, $C^\infty(U)$'daki, bütün mertebelerden türevleri $\bar U$'ya sürekli olarak genişleyen fonksiyonların kümesi olsun.

::: corollary cor:edq-classical (Pürüzsüz verilerle Dirichlet problemi)
$U$ sınırlı ve sınırı $C^\infty$ sınıfından olsun. $L$'nin katsayıları $C^\infty(\bar U)$'da olsun ve $Lu = 0$'ın $H_0^1(U)$'daki biricik zayıf çözümü $u = 0$ olsun. Her $f, G \in C^\infty(\bar U)$ için şunları sağlayan yalnız bir $u \in C^\infty(\bar U)$ vardır:
$$ Lu = f \ \text{ şurada: } U , \qquad u = G \ \text{ şurada: } \partial U . $$ {#eq:edq-classical}
$L = -\Delta$ ve $f = 0$ için bu, $G$ sınır değerleri için Perron çözümüdür.
:::

::: proof
*Varlık.* @prop:ewk-dirichlet-data gereğince $Lu = f$'nin, $z = u - G \in H_0^1(U)$ olan bir $u \in H^1(U)$ zayıf çözümü vardır. O zaman $z$, $Lz = f - LG$'nin bir zayıf çözümüdür ve sağ taraf $C^\infty(\bar U)$'dadır. Demek ki @cor:edq-smooth gereğince $z \in C^\infty(\bar U)$'dur ve @thm:esb-trace-kernel gereğince $\partial U$ üzerinde $z = 0$'dır. Buradan $u = z + G$, @eq:edq-classical problemini çözer, çünkü pürüzsüz fonksiyonlar için zayıf denklem denklemin kendisidir.

*Teklik.* İki çözümün farkı @prop:esb-zero-boundary gereğince $H_0^1(U)$'dadır ve @prop:ewk-classical gereğince $Lz = 0$'ın bir zayıf çözümüdür. Demek ki $0$'dır. $L = -\Delta$, $f = 0$ durumunda $u$ fonksiyonu harmoniktir, $\bar U$ üzerinde süreklidir ve $\partial U$ üzerinde $G$'ye eşittir. Demek ki @thm:pgn-perron gereğince Perron çözümüdür.
:::

Teklik koşulu $b = 0$, $c \ge 0$ için sağlanır (@thm:ewk-existence). Bölüm 5, $b$ üzerindeki koşulu kaldırır. Verilerin yalnızca sonlu sayıda türevi varsa $u$'nun da sonlu sayıda türevi vardır. $\partial U$, $C^{k+2}$ sınıfından, $f \in H^k(U)$ ve $k > \frac n2$ ise çözüm, @thm:esm-embedding gereğince, sınıra kadar $C^2$ sınıfındandır. Bu sayım savurgandır. Bölüm 6, $0 < \gamma < 1$ için, $f \in C^{0,\gamma}(\bar U)$'dan ve $C^{2,\gamma}$ sınıfından bir sınırdan $u \in C^{2,\gamma}(\bar U)$ elde eder.

## Pürüzsüz bir bölgenin Green fonksiyonu

N9, @eq:pgn-green-solution formülünü,
$$ u(x) = \int_U G(x, y) f(y) \, dy - \int_{\partial U} g(y) \, \partial_\nu G(x, y) \, dS(y) , $$
bir varsayım altında türetti: $u$ çözümü ve Green fonksiyonundaki $h_x$ düzeltmesi sınırın ötesine kadar $C^2$ sınıfından olmalıydı. Pürüzsüz bir bölge için bu varsayımı kaldırabiliriz.

$h_x$ düzeltmesi, $\partial U$ üzerindeki değerleri $\Phi(y - x)$ olan, $U$'daki harmonik fonksiyondur; burada $\Phi$ artık N9'un temel çözümüdür, @sec:edq-boundary kısmının dönüşümü değildir. $x \in U$'yu sabit tutun ve $\eta \in C_c^\infty(U)$, $x$'in yakınında $1$ olsun. O zaman $y \mapsto (1 - \eta(y)) \, \Phi(y - x)$ fonksiyonu $C^\infty(\bar U)$'dadır ve sınır değerleri aynıdır. Demek ki @cor:edq-classical gereğince $h_x \in C^\infty(\bar U)$'dur ve $f$ ile $g$ pürüzsüzse aynı şey $u$ için de doğrudur. N9'daki ispat yalnızca Green'in ikinci özdeşliğini kullanır. Bu özdeşlik, @cor:esb-green gereğince, $\bar U$ üzerinde $C^2$ sınıfından fonksiyonlar için geçerlidir. Demek ki formül, sınırı pürüzsüz olan her sınırlı bölge ve bütün pürüzsüz veriler için doğrudur.

::: example ex:edq-square (Bir kare pürüzsüz değildir)
$U = (0, 1)^2$ olsun ve $u$, $\partial U$ üzerinde $u = 0$ ile $-\Delta u = 1$'in zayıf çözümü olsun. Sınır dışında bütün veriler olabildiğince pürüzsüzdür. $u$'nun $\bar U$ üzerinde $C^2$ sınıfından olduğunu varsayın. Alt kenarda $u(x_1, 0) = 0$'dır, dolayısıyla orada $\partial_{11} u = 0$'dır; sol kenarda da aynı nedenle $\partial_{22} u = 0$'dır. Köşede ikisi de $0$'dır, dolayısıyla orada $-\Delta u = 0$'dır. Ama $U$'da $-\Delta u = 1$'dir. Demek ki $u$, $\bar U$ üzerinde $C^2$ sınıfından değildir.

$U$'nun içinde fonksiyon pürüzsüzdür. Açık kenarların her birine kadar da pürüzsüzdür, çünkü ispatlarımız yereldir. Sonraki kısım $u \in H^2(U)$ olduğunu gösterir. Köşe, $C^2$ için olan sınırları bozar, ama $H^2$ için olanları bozmaz.
:::

::: check chk:edq-classical
1. @ex:edq-square örneğinde $f = 1$'in yerine $f = \sin \pi x_1 \sin \pi x_2$ koyun. $u$, $\bar U$ üzerinde $C^\infty$ sınıfından mıdır?
2. $U$ birim disk ve $f = 1$ olsun, sınır değerleri sıfır olsun. $u$'yu bulun ve sonucu doğrulayın.
3. $G$ sınır değeri neden yalnızca $\partial U$ üzerinde değil de $\bar U$ üzerinde bir fonksiyon olarak verilir?
:::

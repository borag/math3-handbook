---
title: "Schauder kestirimleri"
source: content/N11-elliptic-equations/06-schauder-estimates/index.md
source_hash: "3e073ecf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4 bir çözümün ikinci türevlerini ortalamada sınırlar. Bir çatlaktan korkan mühendis onları her noktada bilmek ister. $f$ sürekliyse $-\Delta u = f$'nin çözümünün ikinci türevleri sürekli midir?

Cevap, küçük bir farkla, hayırdır. $xy \sqrt{-\log r}$ fonksiyonunun Laplasyeni süreklidir, ama karışık türevi sınırlı değildir. Fark bir logaritmadır ve süreklilikten biraz fazlası onu ortadan kaldırır. Bir $\gamma \in (0, 1)$ ile $|f(x) - f(y)| \le C |x - y|^\gamma$ ise ikinci türevler aynı koşulu sağlar. Bu, Schauder'in teoremidir ve bu bölüm onu değişken katsayılı operatörler için ispatlar.

::: figure fig:esc-opening {fig=n11-esc-opening width=0.95}
$x = y$ köşegeni üzerinde $u = xy \sqrt{-\log r}$ fonksiyonu. (a) Logaritmik bir ölçekte $r$'ye karşı $-\Delta u$'nun değeri: $r \to 0$ için $0$'a gider. (b) Aynı noktalarda $\partial_{12} u$ karışık türevi: sınırsız büyür. Kesikli eğri $\sqrt{-\log r}$'dir.
:::

İspatın iki fikri vardır. Birincisi, bir fonksiyonun pürüzsüzlüğünü, küçük yuvarlarda bir sabite olan uzaklığının karesinin ortalamasıyla ölçer. Bu türden integraller zayıf çözümlerle iyi geçinir. İkincisi, küçük bir yuvarda katsayıların yerine merkezdeki değerlerini koyar. Sabit katsayılar için çözümler pürüzsüzdür ve değiştirmenin hatası küçüktür, çünkü katsayılar küçük bir yuvarda az değişir.

Henüz elimizde olmayan fonksiyonlar için bir kestirim yararsız görünür. Gerçekte ise onları üretir. Bir problem ailesinin her çözümü aynı sınırı sağlıyorsa Laplace operatöründen ailenin herhangi bir operatörüne yürüyebiliriz ve çözüm bizimle birlikte gelir. Böylece bölüm olması gerektiği gibi biter: Dirichlet probleminin, sınıra kadar iki sürekli türevi olan bir çözümüyle.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük yuvarlar üzerindeki integrallerden, bir fonksiyonun Hölder sürekli olup olmadığına karar vermek;
- bir çözümü dondurulmuş katsayıların çözümüyle karşılaştırmak ve hataları bütün ölçekler üzerinden toplamak;
- iç ve global Schauder kestirimini ifade etmek ve sabitin neye bağlı olduğunu söylemek;
- süreklilik yöntemiyle bir kestirimi bir varlık teoremine dönüştürmek;
- doğrusal denklemler için ve $-\Delta u = f(u)$ için, bir çözümün pürüzsüzlüğünü adım adım yükseltmek;
- bir Hölder üssünü bilgisayarda ölçmek.

## Ön koşullar

Bölüm 2'den: Hölder uzayları (@def:esm-holder-space) ve gömme teoremi (@thm:esm-embedding). Bölüm 3'ten: zayıf çözümler (@def:ewk-weak-solution) ve varlıkları (@thm:ewk-existence). Bölüm 4'ten: Caccioppoli eşitsizliği (@prop:edq-caccioppoli), iç düzenlilik (@thm:edq-interior, @thm:edq-interior-smooth), fark bölümleri (@lem:edq-rules) ve pürüzsüz Dirichlet problemi (@cor:edq-classical). Bölüm 5'ten: bir çözümün verileriyle sınırlanması (@prop:emx-bound) ve klasik çözümler (@prop:emx-classical). N3'ten: Arzelà ve Ascoli teoremi (@thm:asc-arzela-ascoli) ve Neumann serisi (@prop:cmap-neumann). N6'dan: Lebesgue noktaları (@thm:ldiff-lebesgue-differentiation). N7'den: Fredholm alternatifi (@thm:fred-alternative). N9'dan: Poincaré eşitsizliği (@prop:psv-poincare) ve, alıştırmalarda, Weyl lemması (@thm:plp-weyl).

Bu bölümde, başka bir şey söylenmedikçe, $0 < \gamma < 1$'dir. Operatör diverjans dışı biçimdedir,
$$ Lu = -\sum_{i,j=1}^n a_{ij} \, \partial_{ij} u + b \cdot \nabla u + c u , $$ {#eq:esc-operator}
burada $a_{ij} = a_{ji}$ ve $a_0 > 0$ olmak üzere $A(x) \xi \cdot \xi \ge a_0 |\xi|^2$'dir. Bu sağlanıyorsa ve bütün $a_{ij}$, $b_i$ ve $c$'nin $C^{0,\gamma}(\bar U)$'daki normları en çok $\Lambda$ ise *$L$'nin $U$ üzerindeki sınırları $a_0$, $\Lambda$'dır* deriz. $C$ harfi, satırdan satıra değişebilen sabitleri gösterir; metin bunların neye bağlı olduğunu sıralar.

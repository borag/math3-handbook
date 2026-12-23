---
title: "İki halka arasında bir sabun zarı"
source: content/N11-elliptic-equations/11-quasilinear-equations/01-eql-opening.md
source_hash: "541cf41a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En küçük alanın denklemi

Bir sabun zarı, alanı olabildiğince küçük olana dek kendini toplar. $u$'nun $U$ üzerindeki grafiğinin alanı şudur:
$$ \mathcal{A}(u) = \int_U \sqrt{1 + |\nabla u|^2} \, dx . $$ {#eq:eql-area}
Bu, @ex:edg-area örneğindeki $G(p) = \sqrt{1 + |p|^2}$ yoğunluğuyla $\int_U G(\nabla u) \, dx$ enerjisidir. $u$'nun alanı, sınır değerleri aynı olan bütün fonksiyonlar arasında en küçükse, $\varphi \in C_c^\infty(U)$ ile $s \varphi$ eklediğimizde alan birinci mertebede değişmez. Bu, $\int_U \nabla G(\nabla u) \cdot \nabla \varphi \, dx = 0$ verir (@exr:eql-first-variation) ve burada $\nabla G(\nabla u) = \frac{\nabla u}{W}$'dir.

::: definition def:eql-minimal-surface (Bir sabun zarının denklemi)
Bir $u \in C^2(U)$ fonksiyonu şunu sağlıyorsa $U$'da *minimal yüzey denklemini* çözer:
$$ \operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} = 0 \quad \text{şurada: } U . $$ {#eq:eql-minimal-surface}
:::

Türevi alırız. $W = \sqrt{1 + |\nabla u|^2}$ ile $\partial_i W = \frac1W \sum_j \partial_j u \, \partial_{ij} u$'dur. Demek ki
$$ \operatorname{div} \frac{\nabla u}{W} = \frac{\Delta u}{W} - \frac{1}{W^3} \sum_{i,j=1}^n \partial_i u \, \partial_j u \, \partial_{ij} u , $$
ve $W$ ile çarptıktan sonra denklem şu biçimi alır:
$$ \sum_{i,j=1}^n \Big( \delta_{ij} - \frac{\partial_i u \, \partial_j u}{1 + |\nabla u|^2} \Big) \partial_{ij} u = 0 . $$ {#eq:eql-minimal-surface-open}
$n = 2$ için $W^2$ ile çarpar ve şunu elde ederiz:
$$ (1 + u_y^2) \, u_{xx} - 2 u_x u_y \, u_{xy} + (1 + u_x^2) \, u_{yy} = 0 . $$ {#eq:eql-lagrange}
Eğimin küçük olduğu yerde bu, neredeyse $\Delta u = 0$'dır. @eq:eql-minimal-surface-open içindeki matris, $\nabla u$'nun her değeri için pozitif tanımlıdır. Özdeğerleri $\nabla u$ yönünde $\frac{1}{1 + |\nabla u|^2}$, ona dik yönlerde $1$'dir. Demek ki denklem eliptiktir, ama grafiğin dik olduğu yerde eliptikliği zayıflar. Güçlük buradadır.

## İki halka arasındaki zar

::: example ex:eql-catenoid (İki halka arasındaki zar)
$U = \{ x \in \mathbb{R}^2 : 1 < |x| < R \}$ olsun. Dıştaki $r = R$ halkasında $0$ olan ve içteki halkada $h > 0$ değerini alan bir $u = u(r)$, $r = |x|$ çözümü arıyoruz. Radyal bir fonksiyon için $\nabla u = u'(r) \, \frac xr$'dir. @eq:eql-minimal-surface denkleminin iki çember arasındaki bölge üzerindeki integrali, diverjans teoremi gereğince, her çemberden geçen akının aynı olduğunu verir:
$$ \frac{r \, u'(r)}{\sqrt{1 + u'(r)^2}} = -c $$ {#eq:eql-first-integral}
burada $c$ bir sabittir. Sol tarafın mutlak değeri $r$'nin altındadır. Bu, her $r > 1$ için geçerli olmalıdır, dolayısıyla $|c| \le 1$'dir. $u'$ için çözeriz:
$$ u'(r) = - \frac{c}{\sqrt{r^2 - c^2}} , \qquad u(r) = c \, \Big( \operatorname{arcosh} \frac Rc - \operatorname{arcosh} \frac rc \Big) \quad \text{şunun için: } 0 < c \le 1 . $$ {#eq:eql-catenoid}
$r = c \cosh \frac{z}{c}$ eğrisi bir *zincir eğrisidir*, yani asılı bir zincirin biçimidir; yüzey ise bir *katenoittir*. Yükseklik şudur:
$$ h(c) = \int_1^R \frac{c}{\sqrt{r^2 - c^2}} \, dr , \qquad 0 < c \le 1 . $$ {#eq:eql-height}
Süreklidir ve $c$ ile, $0$'dan şu değere kadar artar:
$$ h(1) = \operatorname{arcosh} R . $$ {#eq:eql-critical}
Demek ki her $0 < h \le \operatorname{arcosh} R$ yüksekliği için yalnız bir radyal zar vardır, bunun üstünde ise yoktur. En büyük yükseklik $R = 2$ için $\operatorname{arcosh} 2 = 1.3170$, $R = 3$ için $\operatorname{arcosh} 3 = 1.7627$'dir. $c = 1$ için içteki halkada eğim sonsuzdur.
:::

$c$ sayısının bir anlamı vardır. Zar, içteki halkayı, düşey bileşeni yüzey gerilimi biriminde $\int_{|x| = 1} \frac{|u'|}{W} \, dS = 2 \pi c$ olan bir kuvvetle çeker. Düşey bir zar $2 \pi$ ile çekerdi ve hiçbir zar daha çok çekemez. Bu sayıyı bir hesapta yeniden göreceğiz. @fig:eql-catenary bunun beş değeri için zarları gösteriyor.

::: figure fig:eql-catenary {fig=n11-eql-catenary width=0.8}
$r = 2$'deki dış halkadan asılı duran zarların profilleri, beş $c$ sayısı için. Kalın parçalar $1 \le r \le 2$ üzerinde grafiklerdir. İnce eğriler, zincir eğrilerinin boyunlarından geçerek nasıl sürdüğünü gösterir. $c = 1$ için profil $r = 1$'de düşeydir. Kesikli eğri zarf eğrisidir ve dış halkadan geçen hiçbir zincir eğrisi onun üstüne çıkmaz.
:::

İnce eğriler, kritik yüksekliğin üstünde ne olduğunu gösterir. Bir süre daha bir yüzey, halkalar arasında boynu olan bir katenoit, vardır. Ama içteki halkanın yakınındaki noktaların üzerinde iki yüksekliği vardır, dolayısıyla bir grafik değildir. @eq:eql-minimal-surface için problemin çözümü yoktur. Radyal olmayan bir çözümün de bulunmadığını @prop:eql-annulus önermesinde ispatlıyoruz.

## Belirleyici olan nedir?

$-\Delta u = 0$ için Dirichlet problemi her pürüzsüz bölge üzerinde çözülebilir. Minimal yüzey denklemi için bölge önemlidir. $U$ üzerinde öyle koşullar arıyoruz ki, bunlar altında

$$ \operatorname{div} \frac{\nabla u}{W} = 0 \ \text{ şurada: } U , \qquad u = g \ \text{ şurada: } \partial U $$ {#eq:eql-problem}

probleminin *her* pürüzsüz $g$ için bir çözümü olsun. Planın dört adımı vardır ve her adım, pürüzsüz bir çözümün verilmiş olduğunu varsayar:

1. sabitlerle karşılaştırarak $|u| \le \max |g|$ (@sec:eql-comparison);
2. düzlemlerle karşılaştırarak sınırda $|\nabla u| \le K$. $U$'nun biçimi yalnızca burada işin içine girer (@sec:eql-boundary-gradient);
3. $u$'yu kendi ötelemeleriyle karşılaştırarak içeride $|\nabla u| \le K$ (@sec:eql-interior-gradient);
4. Bölüm 9'un teoremiyle $[\nabla u]_\gamma \le C$ (@sec:eql-gradient-holder).

Bir çözümün var olduğunu bilmeden önce bir çözüm için ispatlanan bir sınıra *a priori kestirim* denir. Adım 3 eliptikliği düzgün kılar, adım 4 ise katsayıları Hölder sürekli yapar. O zaman Bölüm 6'nın doğrusal teorisi $u$'ya uygulanır. @sec:eql-leray-schauder kısmının sabit nokta teoremi dört sınırı bir çözüme çevirir. Karşılaştırma ilkesinden sonra onunla başlıyoruz, çünkü hangi sınırlara ihtiyacımız olduğunu o söyler.

::: check chk:eql-opening
1. Dış halkanın yarıçapı $6$ cm, iç halkanınki $2$ cm'dir. Grafik olan bir zarın en büyük yüksekliği nedir?
2. @ex:eql-catenoid örneğinde $c < 0$ neden gerekmez?
3. Hangi $c$ için içteki halkada eğim $1$'e eşittir?
4. @eq:eql-lagrange denkleminde $u = xy$ koyun. Bir çözüm müdür? Ya $x > 0$ için $u = \arctan \frac yx$?
:::

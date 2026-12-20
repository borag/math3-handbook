---
title: Denge noktalarının çatallanmaları
source: content/N4-ordinary-differential-equations/09-linearization/07-lzn-bifurcations.md
source_hash: "ce141a23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, $r$ parametreli $x' = f(x, r)$ denklemlerini inceledi ve faz doğrusunun değiştiği $r$ değerlerini buldu (@def:foe-bifurcation). Düzlemde de aynı sorular ortaya çıkar ve doğrusallaştırma nereye bakmamız gerektiğini söyler. Bu kısım, hiperbolik bir denge noktasının yakınında hiçbir şeyin olmadığını gösterir. Sonra bir denge noktasının hiperbolikliğini yitirmesinin iki en basit yolunu anlatır: bir özdeğer $0$'dan geçer ya da bir çift karmaşık özdeğer sanal ekseni keser.

## Hiperbolik denge noktaları korunur

$\mathbf{f}(\mathbf{x}, \mu)$, $(\mathbf{x}, \mu)$ değişkenlerinde $C^1$ sınıfından olsun ve $\mathbf{p}_0$, $\mathbf{x}' = \mathbf{f}(\mathbf{x}, \mu_0)$ sisteminin hiperbolik bir denge noktası olsun. O zaman $0$, $D_{\mathbf{x}} \mathbf{f}(\mathbf{p}_0, \mu_0)$ matrisinin bir özdeğeri değildir, dolayısıyla bu matris tersinirdir. @thm:implicit-function gereğince $\mu_0$ ve $\mathbf{p}_0$ için komşuluklar ve $\mathbf{p}(\mu_0) = \mathbf{p}_0$ olan bir $C^1$ dönüşümü $\mu \mapsto \mathbf{p}(\mu)$ vardır; öyle ki $\mu$, $\mu_0$'a yakınken $\mathbf{p}_0$ yakınındaki tek denge noktası $\mathbf{p}(\mu)$'dür. $D_{\mathbf{x}} \mathbf{f}(\mathbf{p}(\mu), \mu)$ matrisinin özdeğerleri, katsayıları $\mu$'ye sürekli bağlı olan bir karakteristik polinomun kökleridir, bu yüzden sürekli hareket ederler. $\mu$, $\mu_0$'a yakınken hiçbiri sanal eksene ulaşmaz ve eksenin iki yanındaki özdeğer sayıları aynı kalır. $E^s$ ve $E^u$ boyutları aynı olan iki hiperbolik doğrusal akış topolojik eşleniktir [@teschl2012, Kısım 9.3]. Dolayısıyla @thm:lzn-hartman-grobman gereğince, $\mu$, $\mu_0$ yakınında hareket ederken $\mathbf{p}(\mu)$ yakınındaki portre türünü değiştirmez.

Bir denge noktasındaki yerel portrenin değişmesi bu nedenle ancak denge noktasının hiperbolik olmadığı bir parametre değerinde olabilir. Düzlemde bu, Jacobi matrisinin $0$ özdeğerine ya da $\omega > 0$ olmak üzere $\pm i\omega$ çiftine sahip olması demektir.

## Eyer-düğüm

Şu sistemi ele alın:
$$ x' = r - x^2 , \qquad y' = -y $$ {#eq:lzn-saddle-node}
Bu sistem, @prop:foe-saddle-node içindeki eyer-düğüm denklemi ile ondan bağımsız, sönümlenen bir $y$'den oluşur. $r < 0$ için denge noktası yoktur. $r > 0$ için iki denge noktası $(\pm \sqrt r, 0)$ vardır ve Jacobi matrisleri şunlardır:
$$ \begin{pmatrix} -2\sqrt r & 0 \\ 0 & -1 \end{pmatrix} \quad \text{şu noktada: } (\sqrt r, 0) , \qquad \begin{pmatrix} 2\sqrt r & 0 \\ 0 & -1 \end{pmatrix} \quad \text{şu noktada: } (-\sqrt r, 0) . $$
Yani $(\sqrt r, 0)$ kararlı bir düğüm, $(-\sqrt r, 0)$ ise bir eyerdir. $r$, $0$'a azalırken ikisi birbirine yaklaşır ve $r = 0$ değerinde, Jacobi matrisi $\operatorname{diag}(0, -1)$ olan ve $0$ özdeğerine sahip tek bir $\mathbf{0}$ denge noktasında birleşir. $r < 0$ için ikisi de yok olmuştur. Bu, düzlemde bir eyer-düğüm çatallanmasıdır: bir düğüm ile bir eyer birlikte doğar ve tek boyutlu durumdaki ad artık bu iki denge noktasını betimler. Gerçek bir özdeğerin $0$'dan geçtiği birçok sistemde aynı şey olur.

## Hopf çatallanması

Bir çift karmaşık özdeğer sanal ekseni kestiğinde, kapalı fonksiyon teoremi gereğince denge noktası varlığını sürdürür ama kararlı bir odaktan kararsız bir odağa dönüşür. Başka bir şeyin ortaya çıkması gerekir: denge noktasından artık uzaklaşan çözümler, üçüncü mertebeden terimler tarafından yine de onun yakınında tutulur. Model örnek şudur:
$$ x' = \mu x - y - x(x^2 + y^2) , \qquad y' = x + \mu y - y(x^2 + y^2) . $$ {#eq:lzn-hopf-example}
$\mathbf{0}$ noktasında Jacobi matrisi $\begin{pmatrix} \mu & -1 \\ 1 & \mu \end{pmatrix}$ olur ve özdeğerleri $\mu \pm i$'dir. @prop:lzn-center-fails ispatındaki gibi, kutupsal koordinatlar şunu sağlar:
$$ r' = \mu r - r^3 , \qquad \theta' = 1 . $$
$\mu \le 0$ için her $r > 0$ değerinde $r' < 0$ olur ve bütün çözümler $\mathbf{0}$'a doğru spiral çizer. $\mu = 0$ için bunu yavaşça yaparlar, tıpkı $\varepsilon = -1$ ile @prop:lzn-center-fails içinde olduğu gibi. $\mu > 0$ için $r' = r(\mu - r^2)$ denkleminin $r = \sqrt\mu$ denge noktası vardır ve @thm:foe-phase-line gereğince $r_0 > 0$ olan her çözüm ona yakınsar. Yani yarıçapı $\sqrt\mu$ olan çember, periyodu $2\pi$ olan bir periyodik yörüngedir ve $\mathbf{0}$ dışındaki bütün çözümler içeriden ve dışarıdan ona doğru spiral çizer (@fig:lzn-hopf).

::: figure fig:lzn-hopf {fig=n4-lzn-hopf width=1.0}
@eq:lzn-hopf-example sistemi, $\mu = -0.2$, $0$ ve $0.2$ için. $\mu = -0.2$ için orijin kararlı bir odaktır ve çözüm hızla içeri doğru spiral çizer. $\mu = 0$ için doğrusallaştırma bir merkezdir ve çözüm yine de yavaşça içeri doğru spiral çizer. $\mu = 0.2$ için orijin kararsız bir odaktır ve içeriden ve dışarıdan gelen çözümler yarıçapı $\sqrt{0.2}$ olan periyodik yörüngeye (vurgu renginde) yaklaşır.
:::

Bir çift karmaşık özdeğer sanal ekseni keserken bir denge noktasından bir periyodik yörüngenin bu biçimde doğmasına **Hopf çatallanması** (Hopf bifurcation) denir. Teorem, bu örneğin tipik olduğunu söyler.

::: theorem thm:lzn-hopf (Hopf çatallanma teoremi)
$\mathbf{f}(\mathbf{x}, \mu)$, $\mathbb{R}^2 \times \mathbb{R}$ kümesinden $\mathbb{R}^2$ kümesine giden bir $C^\infty$ dönüşümü olsun ve her $\mu$ için $\mathbf{f}(\mathbf{0}, \mu) = \mathbf{0}$ olsun. $D_{\mathbf{x}} \mathbf{f}(\mathbf{0}, \mu)$ matrisinin özdeğerlerinin $\alpha(\mu) \pm i\omega(\mu)$ olduğunu ve $\alpha(0) = 0$, $\omega(0) \ne 0$, $\alpha'(0) > 0$ koşullarının sağlandığını varsayın. $\mathbf{0}$ yakınında pürüzsüz bir koordinat değişikliğinden sonra sistem şu kutupsal biçimi alır:
$$ r' = \alpha(\mu) r + a(\mu) r^3 + O(r^4) , \qquad \theta' = \omega(\mu) + O(r) , $$
Burada $a(\mu)$ süreklidir. $a = a(0)$ sayısı, $\mathbf{f}(\cdot, 0)$ fonksiyonunun $\mathbf{0}$ noktasındaki ikinci ve üçüncü mertebeden türevleriyle belirlenir. $a \ne 0$ olsun. $a < 0$ ise küçük $\mu > 0$ için $\mathbf{0}$ yakınında tek bir periyodik yörünge vardır. Bu yörünge yakındaki çözümleri çeker ve yarıçapı baş mertebede $\sqrt{\alpha'(0) \mu / |a|}$ olur. Küçük $\mu \le 0$ için böyle bir yörünge yoktur. $a > 0$ ise aynısı $\mu > 0$ yerine $\mu < 0$ ile geçerlidir ve periyodik yörünge iter.
:::

İspat, bir dizi polinom koordinat değişikliğiyle sistemi kutupsal biçime indirger ve sonra örnekteki gibi $r'$ ile $\alpha r + a r^3$ ifadesini karşılaştırır. İspat [@marsden1976] içindedir ve orada Hopf'un 1942 tarihli makalesinin çevirisi de bulunur. @eq:lzn-hopf-example için $\alpha(\mu) = \mu$, $\omega = 1$ ve $a = -1$'dir ve yarıçap tam olarak $\sqrt\mu$ olur. $a < 0$ durumuna süperkritik denir. $a > 0$ olan subkritik durumda, örneğin $r' = \mu r + r^3$ için, $\mu < 0$ iken yarıçapı $\sqrt{-\mu}$ olan iten bir periyodik yörünge kararlı odağı çevreler. $\mu \to 0$ iken bu yörünge denge noktasına büzülür ve $\mu > 0$ için yakındaki çözümler komşuluğu büsbütün terk eder (@exr:lzn-hopf-polar). Komşularını çeken ya da iten periyodik yörüngeler Bölüm 12'nin konusudur.

::: check chk:lzn-bifurcations
1. $x' = r + x^2$, $y' = -y$ sisteminin hangi $r$ değerleri için denge noktaları vardır ve bunlar hangi türdendir?
2. $\mu = 0.25$ olan @eq:lzn-hopf-example sisteminde periyodik yörüngenin yarıçapı ve periyodu nedir?
3. Özdeğerleri $\mu$ değişirken sanal eksenden uzak kalan kararlı bir odağın yakınında neden hiçbir periyodik yörünge ortaya çıkamaz?
:::

---
title: Tam diferansiyel denklemler
source: content/N4-ordinary-differential-equations/01-first-order/03-foe-exact.md
source_hash: "a2c55014"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinci mertebeden pek çok denklem şu biçimde karşımıza çıkar:
$$ M(t, y) + N(t, y) \, y' = 0 , $$ {#eq:foe-mn-form}
Bu denklem çoğu kez $M \, dt + N \, dy = 0$ diye yazılır. $N \ne 0$ olan yerde bu, @eq:foe-normal-form normal biçiminde bir denklem olan $y' = -M/N$ denklemidir. @eq:foe-mn-form biçiminin bir avantajı vardır: $(M, N)$ ikilisi $(t, y)$-düzleminin bir kümesi üzerinde bir vektör alanıdır ve N2'deki korunumlu alanlar teorisi ona uygulanır.

$F(t, y)$ bir $C^1$ sınıfı fonksiyon ve $y$ türevlenebilir bir fonksiyon olsun. Zincir kuralına göre,
$$ \frac{d}{dt} F(t, y(t)) = F_t(t, y(t)) + F_y(t, y(t)) \, y'(t) . $$ {#eq:foe-chain}
$F_t = M$ ve $F_y = N$ ise sağ taraf, @eq:foe-mn-form denkleminin sol tarafıdır. Yani denklem, $F$'nin çözüm boyunca sabit olduğunu söyler.

::: definition def:foe-exact (Tam diferansiyel denklem)
$U$ düzlemin bir açık kümesi olsun ve $M, N \colon U \to \mathbb{R}$ sürekli olsun. $C^1$ sınıfından ve aşağıdaki koşulları sağlayan bir $F \colon U \to \mathbb{R}$ fonksiyonu varsa $M + N y' = 0$ denklemine $U$ üzerinde bir **tam diferansiyel denklem** (exact equation) denir:
$$ F_t = M \qquad\text{ve}\qquad F_y = N \qquad \text{şu küme üzerinde: } U . $$
Böyle bir $F$ fonksiyonuna denklemin bir potansiyeli denir.
:::

::: lean def:foe-exact
:::

N2'nin diliyle, $(M, N)$ alanı bir [[conservative-field]] ise denklem tamdır ve o zaman $F$ bu alanın bir [[potential-function]]dur (@def:conservative-field). Çözümler potansiyelin düzey eğrileri üzerinde yer alır.

::: proposition prop:foe-exact-levels (Tam denklemin çözümleri)
$M + N y' = 0$ denklemi, $F$ potansiyeliyle $U$ üzerinde tam olsun.

1. Bir $J$ aralığında tanımlı, grafiği $U$ içinde olan türevlenebilir bir $y$ fonksiyonu denklemi ancak ve ancak $F(t, y(t))$ fonksiyonu $J$ üzerinde sabitse çözer.
2. $N(t_0, y_0) \ne 0$ olacak biçimde $(t_0, y_0) \in U$ olsun. $t_0$ çevresinde bir açık $I$ aralığı ve $I$ üzerinde $y(t_0) = y_0$ koşulunu sağlayan tek bir $y$ çözümü vardır. Bu çözümün grafiği, $F = F(t_0, y_0)$ düzey kümesinin $(t_0, y_0)$ yakınındaki parçasıdır.
:::

::: proof
Birinci madde @eq:foe-chain eşitliğinden çıkar: $t \mapsto F(t, y(t))$ fonksiyonunun türevi $M + N y'$ olur ve bir aralıkta tanımlı fonksiyon ancak ve ancak türevi sıfırsa sabittir. İkinci madde için kapalı fonksiyon teoremini (@thm:implicit-function-two-variables) $G_y(t_0, y_0) = N(t_0, y_0) \ne 0$ olan $G = F - F(t_0, y_0)$ fonksiyonuna uygulayalım. Teorem, $I \ni t_0$ ve $K \ni y_0$ aralıklarını ve $I \times K$ içindeki düzey kümesi $\varphi$'nin grafiği olacak biçimde $C^1$ sınıfından bir $\varphi \colon I \to K$ fonksiyonunu verir. Birinci madde gereğince $\varphi$ bir çözümdür. $y$, $y(t_0) = y_0$ koşulunu sağlayan ikinci bir çözümse $t_0$ yakınındaki $t$ için $y(t) \in K$ olur ve birinci madde gereğince $F(t, y(t)) = F(t_0, y_0)$ olur. Dolayısıyla $t_0$ yakınında $y(t) = \varphi(t)$ olur.
:::

::: lean prop:foe-exact-levels
:::

Teklik ispatı hiçbir Lipschitz koşulu kullanmadı. Korunan bir nicelik olan potansiyeli kullandı. Bölüm 3 böyle bir fonksiyona ilk integral der ve sarkacın yörüngelerini bu yolla bulur.

## Tamlık testi

Denklem tam ve $F$ fonksiyonu $C^2$ sınıfındansa $M_y = F_{ty}$ ve $N_t = F_{yt}$ olur ve bu ikisi eşittir. Yıldız biçimli bir kümede bunun karşıtı da doğrudur.

::: theorem thm:foe-exact-test (Tamlık testi)
$U$ düzlemin [[star-shaped]] olan bir açık kümesi olsun (örneğin bir disk ya da bir açık dikdörtgen) ve $M$ ile $N$ fonksiyonları $U$ üzerinde $C^1$ sınıfından olsun. $M + N y' = 0$ denklemi $U$ üzerinde ancak ve ancak şu eşitlik sağlanıyorsa tamdır:
$$ \frac{\partial M}{\partial y} = \frac{\partial N}{\partial t} \qquad \text{şu küme üzerinde: } U . $$ {#eq:foe-exact-test}
:::

::: proof
Denklemin $F$ potansiyeliyle tam olduğunu varsayalım. O zaman $F_t = M$ ve $F_y = N$ fonksiyonları $C^1$ sınıfındandır, yani $F$ fonksiyonu $C^2$ sınıfındandır ve Schwarz teoremi (@thm:schwarz) $M_y = F_{ty} = F_{yt} = N_t$ eşitliğini verir. Tersine, @eq:foe-exact-test eşitliğinin geçerli olduğunu varsayalım. O zaman $(M, N)$, $U$ üzerinde bir [[closed-field]]dır (@def:closed-field). Poincaré lemmasına (@thm:poincare-lemma) göre yıldız biçimli bir kümedeki kapalı alan korunumludur. Alanın bir potansiyeli, denklemin de bir potansiyelidir.
:::

$(t_0, y_0)$ noktasını içeren bir dikdörtgen üzerinde potansiyel için daha basit bir formül vardır. Önce $M$ fonksiyonunun $(t_0, y_0)$ noktasından $(t, y_0)$ noktasına giden yatay doğru parçası boyunca, sonra $N$ fonksiyonunun $(t, y_0)$ noktasından $(t, y)$ noktasına giden düşey doğru parçası boyunca integralini alırız:
$$ F(t, y) = \int_{t_0}^{t} M(s, y_0) \, ds + \int_{y_0}^{y} N(t, s) \, ds . $$ {#eq:foe-rectangle-potential}
@exr:foe-exact-test-proof alıştırmasında $F_t = M$ ve $F_y = N$ olduğu ispatlanır.

::: example ex:foe-exact-cubic (Tam bir denklem)
Bütün düzlemde $(2ty + 1) + (t^2 + 3y^2) y' = 0$ denklemini ele alın. Burada $M_y = 2t = N_t$ olur, yani denklem tamdır. @eq:foe-rectangle-potential formülü $(t_0, y_0) = (0, 0)$ ile şunu verir:
$$ F(t, y) = \int_0^t 1 \, ds + \int_0^y (t^2 + 3s^2) \, ds = t + t^2 y + y^3 . $$
$y(0) = 1$ koşulunu sağlayan çözüm $t^2 y + t + y^3 = 1$ denklemini sağlar. Her $t$ için $y \mapsto t + t^2 y + y^3$ fonksiyonu $-\infty$'dan $\infty$'a kesin artandır. Bu yüzden, @fig:foe-exact-levels içindeki resimde görüldüğü gibi, her düzey kümesi bütün $t$-ekseni üzerinde tanımlı bir fonksiyonun grafiğidir. $F = 0$ düzeyi, $N = 0$ olan orijinden geçer. Orada teğeti düşeydir ve fonksiyon $t = 0$ noktasında türevlenebilir değildir. Diğer her düzey orijinden kaçınır ve bütün doğru üzerinde bir çözüm verir.
:::

::: figure fig:foe-exact-levels {fig=n4-foe-exact-levels width=0.8}
@ex:foe-exact-cubic örneğindeki potansiyelin $C = -3, \dots, 3$ için $t^2 y + t + y^3 = C$ düzey eğrileri ve gri renkte $-M/N$ eğim alanı. $C = 1$ düzeyi (vurgulu), $y(0) = 1$ koşulunu sağlayan çözümdür. $C = 0$ düzeyinin orijinde, yani $N = 0$ olan yerde düşey bir teğeti vardır.
:::

::: pitfall pit:foe-exact-local (Test yereldir)
Yıldız biçimli olmayan bir kümede, test tam olmayan bir denklem için de geçerli olabilir. Orijini çıkarılmış düzlemde şunları alın:
$$ M = \frac{-y}{t^2 + y^2} , \qquad N = \frac{t}{t^2 + y^2} , $$
Bu, N2'deki [[angle-field]]dır (@def:angle-field). O zaman $M_y = N_t$ olur, ama alanın birim çember üzerindeki integrali $2\pi$ olduğundan alanın delinmiş düzlemde potansiyeli yoktur. Her yarı düzlemde denklem tamdır. $t > 0$ üzerinde potansiyel kutupsal açı olan $\arctan(y/t)$ fonksiyonudur ve çözümler $y = ct$ ışınlarıdır. Teorem, yıldız biçimli her parça üzerinde bir potansiyel verir. Parçaların birbirine uyması gerekmez.
:::

## İntegrasyon çarpanları

Tam olmayan bir denklem, bir çarpmadan sonra tam olabilir. Sıfırı olmayan bir $\mu$ fonksiyonu, $\mu M + \mu N y' = 0$ denklemi tamsa $M + N y' = 0$ denkleminin bir integrasyon çarpanıdır. $\mu \ne 0$ olduğundan iki denklemin çözümleri aynıdır. Doğrusal bir denklem için bu, N1'deki [[integrating-factor]]dır. Genel olarak $\mu$ fonksiyonu $(\mu M)_y = (\mu N)_t$ koşulunu sağlamalıdır; bu, $\mu$ için bir kısmi diferansiyel denklemdir ve ilk denklemden daha kolay değildir. İki durum kolaydır: $\mu$ yalnızca $t$'ye bağlıdır ya da yalnızca $y$'ye bağlıdır.

::: proposition prop:foe-integrating-factor (Tek değişkenli integrasyon çarpanları)
$M$ ve $N$ fonksiyonları bir $U$ açık dikdörtgeni üzerinde $C^1$ sınıfından olsun.

1. $U$ üzerinde $N \ne 0$ ise ve $(M_y - N_t)/N = p(t)$ yalnızca $t$'ye bağlıysa, $P' = p$ olmak üzere $\mu(t) = e^{P(t)}$ bir integrasyon çarpanıdır.
2. $U$ üzerinde $M \ne 0$ ise ve $(N_t - M_y)/M = q(y)$ yalnızca $y$'ye bağlıysa, $Q' = q$ olmak üzere $\mu(y) = e^{Q(y)}$ bir integrasyon çarpanıdır.
:::

::: proof
Birinci durumda $\mu$ fonksiyonu $y$'ye bağlı değildir ve $\mu' = p \mu$ olur. Dolayısıyla şunu buluruz:
$$ (\mu M)_y = \mu M_y , \qquad (\mu N)_t = \mu' N + \mu N_t = \mu \big( (M_y - N_t) + N_t \big) = \mu M_y . $$
İkisi eşittir ve dikdörtgen üzerinde @thm:foe-exact-test uygulanır. İkinci durum, $t$ ile $y$'nin rollerinin yeri değiştirilmiş aynı hesaptır: $(\mu M)_y = \mu' M + \mu M_y = \mu (N_t - M_y) + \mu M_y = \mu N_t = (\mu N)_t$.
:::

::: example ex:foe-linear-exact (Doğrusal denklemler)
$y' + a(t) y = b(t)$ doğrusal denklemi, $M = a(t) y - b(t)$ ve $N = 1$ olmak üzere $M + N y' = 0$ biçimindedir. Burada $(M_y - N_t)/N = a(t)$ olur, yani $A' = a$ olmak üzere N1'deki integrasyon çarpanı olan $\mu = e^{A(t)}$ bulunur. Çarpmadan sonra potansiyel $F = e^{A(t)} y - \int e^{A(t)} b(t) \, dt$ olur ve $F = C$ eşitliği @eq:foe-linear-solution formülüdür.
:::

::: example ex:foe-mu-t ($t$'ye bağlı bir çarpan)
$t > 0$ ve $y > 0$ için $(3ty + y^2) + (t^2 + ty) y' = 0$ denklemini ele alın. O zaman $M_y = 3t + 2y$ ve $N_t = 2t + y$ olur, yani denklem tam değildir. Ama
$$ \frac{M_y - N_t}{N} = \frac{t + y}{t(t + y)} = \frac{1}{t} , $$
olduğundan $\mu = e^{\ln t} = t$ olur. $(3t^2 y + t y^2) + (t^3 + t^2 y) y' = 0$ denklemi tamdır ve potansiyeli $F = t^3 y + \tfrac12 t^2 y^2$ olur. Çözümleri $t^3 y + \tfrac12 t^2 y^2 = C$ denklemini sağlar. Bu, $y$ için ikinci dereceden bir denklemdir ve pozitif kökü $y = -t + \sqrt{t^2 + 2C/t^2}$ olur.
:::

Euler integrasyon çarpanlarını uzun uzun inceledi ve birçok denklem sınıfı için buldu (notlara bakın). $N \ne 0$ olan bir noktanın yakınında bir integrasyon çarpanı her zaman vardır. $F_y \ne 0$ olan ve her çözüm boyunca sabit kalan $C^1$ sınıfından bir $F$ fonksiyonu varsa, @eq:foe-chain eşitliği $F_t = F_y M/N$ verir ve $\mu = F_y/N$ bir integrasyon çarpanı olur. Ama $F$ fonksiyonunu bulmak için önce denklemi çözmek gerekir, bu yüzden bu bilgi bir yöntem vermez.

::: check chk:foe-exact
1. $(y \cos t + 2t) + (\sin t - 1) y' = 0$ denklemi tam mı? Tamsa bir potansiyel bulun.
2. $y + (2t - y e^y) y' = 0$ denklemi için bir $\mu(y)$ integrasyon çarpanı bulun.
3. @ex:foe-exact-cubic örneğinde $y(0) = 1$ koşulunu sağlayan çözüm neden bütün $t$ değerleri için vardır?
:::

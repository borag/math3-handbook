---
title: Gama fonksiyonu
source: content/N5-complex-analysis/12-gamma-zeta/04-gz-gamma.md
source_hash: "d682aea7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de [[gamma-function]], gerçek $x > 0$ için Euler integraliyle tanımlandı (@def:gamma-function) ve $\Gamma(n + 1) = n!$ eşitliği ispatlandı (@prop:gamma-factorial). Bu kısım karmaşık argümanları ele alır ve $\Gamma$ fonksiyonunu, $n \le 0$ tam sayıları dışında bütün düzleme devam ettirir.

## Karmaşık argümanlar için Euler integrali

$t > 0$ ve $z \in \mathbb{C}$ için $t^{z - 1} = e^{(z - 1) \ln t}$ olsun. O zaman $x = \operatorname{Re} z$ olmak üzere $|t^{z - 1}| = t^{x - 1}$ olur. Bu yüzden $\operatorname{Re} z > 0$ için şu [[improper-integral]] mutlak yakınsar:
$$ \Gamma(z) = \int_0^\infty t^{z - 1} e^{-t} \, dt $$ {#eq:gz-euler-integral}
Bu integral gerçek eksende @def:gamma-function ile uyuşur.

::: proposition prop:gz-gamma-holomorphic (Euler integrali holomorftur)
@eq:gz-euler-integral ile verilen $\Gamma$ fonksiyonu, $\operatorname{Re} z > 0$ yarı düzleminde holomorftur. Bu yarı düzlemde $\Gamma(z + 1) = z \Gamma(z)$ eşitliğini sağlar ve $\Gamma(\bar z) = \overline{\Gamma(z)}$ olur.
:::

::: proof
$\Gamma_n(z) = \int_{1/n}^{n} t^{z - 1} e^{-t} \, dt$ olsun. İntegrand $(t, z)$ değişkenine göre süreklidir ve $z$ değişkenine göre holomorftur, bu yüzden @prop:cif-integral-holomorphic gereğince $\Gamma_n$ tam fonksiyondur. $0 < a < b$ sabitleyin. $a \le \operatorname{Re} z \le b$ şeridinde şu eşitsizlik geçerlidir:
$$ |\Gamma(z) - \Gamma_n(z)| \le \int_0^{1/n} t^{a - 1} \, dt + \int_n^\infty t^{b - 1} e^{-t} \, dt , $$
ve iki integral de $0$'a yakınsar. Böylece her böyle şeritte $\Gamma_n \to \Gamma$ düzgün yakınsar ve @thm:cif-weierstrass gereğince $\Gamma$ holomorftur. $[\frac1n, n]$ üzerinde kısmi integrasyon şunu verir:
$$ \int_{1/n}^{n} t^{z} e^{-t} \, dt = \Big[ -t^{z} e^{-t} \Big]_{1/n}^{n} + z \int_{1/n}^{n} t^{z - 1} e^{-t} \, dt , $$
ve $\operatorname{Re} z > 0$ için sınır terimleri $0$'a yakınsar. Bu, $\Gamma(z + 1) = z \Gamma(z)$ eşitliğidir. $\ln t$ gerçek olduğundan $t^{z - 1}$'in eşleniği $t^{\bar z - 1}$'dir. Bu da son özdeşliği verir.
:::

::: lean prop:gz-gamma-holomorphic
:::

$\Gamma(\frac12)$ değeri Gauss integralinden gelir (@thm:gaussian-integral). $t = u^2$ yerine koyma şunu verir:
$$ \Gamma\big( \tfrac12 \big) = \int_0^\infty t^{-1/2} e^{-t} \, dt = 2 \int_0^\infty e^{-u^2} \, du = \sqrt\pi . $$ {#eq:gz-gamma-half}

## Devam

::: theorem thm:gz-gamma-continuation (Gama fonksiyonunun devamı)
$\Gamma$ fonksiyonunun $\mathbb{C} \setminus \{0, -1, -2, \dots\}$ üzerinde holomorf bir fonksiyona tek bir devamı vardır. Bu devam, bu kümedeki bütün $z$ için $\Gamma(z + 1) = z \Gamma(z)$ eşitliğini sağlar ve her $n \ge 0$ tam sayısı için şu eşitlik geçerlidir:
$$ \Gamma(z) = \frac{\Gamma(z + n + 1)}{z (z + 1) \cdots (z + n)} , \qquad \operatorname{Re} z > -n - 1 . $$ {#eq:gz-gamma-shift}
:::

::: proof
Her $n \ge 0$ için @eq:gz-gamma-shift eşitliğinin sağ tarafı, $\operatorname{Re} z > -n - 1$ yarı düzleminden $0, -1, \dots, -n$ noktaları çıkarılarak elde edilen kümede holomorftur. $\Gamma(z + 1) = z \Gamma(z)$ eşitliği $n + 1$ kez uygulanınca, bu taraf $\operatorname{Re} z > 0$ üzerinde $\Gamma$'ya eşit olur. $n$ ve $n + 1$ için formüller ortak tanım kümesinde, özdeşlik teoremi gereğince uyuşur, çünkü bu küme bağlantılıdır ve sağ yarı düzlemi içerir. Böylece birlikte $\mathbb{C} \setminus \{0, -1, -2, \dots\}$ üzerinde tek bir holomorf fonksiyon tanımlarlar. $\Gamma(z + 1) = z \Gamma(z)$ özdeşliği sağ yarı düzlemde geçerlidir, bu yüzden bütün bağlantılı tanım kümesinde geçerlidir. Başka her devam, özdeşlik teoremi gereğince bununla uyuşur.
:::

::: lean thm:gz-gamma-continuation
:::

Teorem, yarı düzlemin sınırını geçmek için bir fonksiyonel denklem kullanır. İntegral $\operatorname{Re} z \le 0$ için ıraksar, bu yüzden orada bir bilgi vermez, ama denklem verir.

::: proposition prop:gz-gamma-residues (Gama fonksiyonunun kutupları)
$n \ge 0$ bir tam sayı olmak üzere her $-n$ noktası $\Gamma$ için basit bir kutuptur ve rezidüsü şudur:
$$ \operatorname{Res}(\Gamma, -n) = \frac{(-1)^n}{n!} . $$
Dolayısıyla $\Gamma$, $\mathbb{C}$ üzerinde bir [[meromorphic-function]] olur.
:::

::: proof
@eq:gz-gamma-shift gereğince $-n$ yakınında $(z + n) \Gamma(z) = \frac{\Gamma(z + n + 1)}{z (z + 1) \cdots (z + n - 1)}$ olur. Sağ taraf $-n$ noktasında holomorftur ve değeri $\frac{\Gamma(1)}{(-n)(-n + 1) \cdots (-1)} = \frac{(-1)^n}{n!}$'dir. Bu değer $0$ değildir, bu yüzden kutup basittir ve rezidü @prop:res-simple-pole sonucundan çıkar.
:::

::: lean prop:gz-gamma-residues
:::

## Gama fonksiyonunun resimleri

@fig:gz-gamma-real içindeki resim, $\Gamma$ fonksiyonunu gerçek sayı doğrusu üzerinde gösteriyor. İki kutup arasında işaret sabittir ve @eq:gz-gamma-shift eşitliğinden görüldüğü gibi bir aralıktan ötekine değişir. $x \to -\infty$ iken yerel ekstremum değerleri küçülür.

::: figure fig:gz-gamma-real {fig=n5-gz-gamma-real width=0.52}
Gerçek sayı doğrusu üzerinde gama fonksiyonu ve $0, -1, -2, -3, -4$ noktalarındaki kutuplar (kesikli). İki kutup arasında grafiğin tek bir yerel ekstremum noktası vardır: $(-0.504, -3.545)$, $(-1.573, 2.302)$, $(-2.611, -0.888)$ ve $(-3.635, 0.245)$. Pozitif eksende minimum $(1.462, 0.886)$ noktasıdır.
:::

Karmaşık düzlemde $|\Gamma|$, kutuplar yakınında büyüktür ve gerçek eksenden uzakta küçüktür. @eq:gz-euler-integral gereğince $x > 0$ için $|\Gamma(x + iy)| \le \Gamma(x)$ olur. @fig:gz-gamma-modulus içindeki resim, $|\Gamma|$ fonksiyonunun seviye eğrilerini gösteriyor.

::: figure fig:gz-gamma-modulus {fig=n5-gz-gamma-modulus width=0.6}
$-4.5 \le \operatorname{Re} z \le 3.5$, $|\operatorname{Im} z| \le 2$ dikdörtgeninde $c = \frac12, 1, 2, 4$ için $|\Gamma(z)| = c$ seviye eğrileri. $|\Gamma| = 1$ eğrisi (vurgulu) $1$ ve $2$ noktalarından geçer. İçi boş noktalar, $0, -1, -2, -3, -4$ kutuplarıdır ve büyük seviyeler bunları küçük halkalarla çevreler.
:::

::: check chk:gz-gamma
1. @eq:gz-gamma-half eşitliğinden $\Gamma(-\frac12)$ ve $\Gamma(-\frac32)$ değerlerini hesaplayın.
2. $\Gamma$ fonksiyonunun $-3$ noktasındaki rezidüsünü bulun.
3. $x > 0$ için $\Gamma(x) > 0$ olduğunu gösterin ve $\Gamma$ fonksiyonunun $(-3, -2)$ üzerindeki işaretini bulun.
:::

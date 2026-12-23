---
title: "Elastisite"
source: content/N11-elliptic-equations/12-elliptic-systems/03-esy-elasticity.md
source_hash: "82d57147"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Enerji yalnızca gerinimi görür

@ex:esy-elastic-coefficients gereğince elastik enerji yoğunluğu $A \nabla u : \nabla u = 2\mu |e(u)|^2 + \lambda (\operatorname{div} u)^2$'dir. Her antisimetrik $\nabla u$ matrisi için $0$'dır. Demek ki Legendre koşulu hiçbir $\lambda$ ve $\mu$ için sağlanmaz ve sağlanmaması da gerekir: cismin küçük bir dönmesi hiçbir şeye mal olmaz (@fig:esy-shear). Rankı $1$ olan matrisler için ne olur?

::: figure fig:esy-shear {fig=n11-esy-shear width=0.95}
Üç doğrusal yer değiştirme altında bir kare. (a) $s = 0.5$ ile $u(x) = (s x_2, 0)$ kayması. (b) Gradyanının simetrik parçası, köşegenlerin uzunluklarını değiştiren $u(x) = \frac s2 (x_2, x_1)$'i verir. (c) Antisimetrik parça $u(x) = \frac s2 (x_2, -x_1)$'i, birinci mertebeye kadar bir dönmeyi, verir. (b) ile (c)'nin toplamı (a)'dır.
:::

$|\operatorname{sym}(p \otimes q)|^2 = \frac12 |p|^2 |q|^2 + \frac12 (p \cdot q)^2$ ve $\operatorname{tr}(p \otimes q) = p \cdot q$'dur, dolayısıyla
$$ A (p \otimes q) : (p \otimes q) = \mu \, |p|^2 |q|^2 + (\lambda + \mu) (p \cdot q)^2 . $$ {#eq:esy-lame-hadamard}
$s = (p \cdot q)^2 / (|p|^2 |q|^2) \in [0, 1]$ ile, $|p| = |q| = 1$ için en küçük değer $s = 0$'da ya da $s = 1$'dedir. Demek ki Legendre-Hadamard koşulu ancak ve ancak $\mu > 0$ ve $\lambda + 2\mu > 0$ ise, $a_0 = \min(\mu, \lambda + 2\mu)$ sabitiyle, sağlanır. Malzemenin yoğunluğuna bölünürse $\mu$ ve $\lambda + 2\mu$, cisimdeki iki tür dalganın hızlarının kareleridir. Birinci türde noktalar dalganın yönüne dik, ikinci türde dalganın yönü boyunca hareket eder.

Sabit $\lambda$ ve $\mu$ için çözümlerin varlığı artık @cor:esy-existence sonucundan çıkar. Ama bir makine parçası birkaç malzemeden oluşur ve o zaman $\lambda$ ve $\mu$ sıçrar. Ne @cor:esy-existence ne de Gårding eşitsizliği uygulanabilir. Enerji gerinimi sınırlar ve bizim, gradyanın gerinimle bir sınırına ihtiyacımız vardır.

## Korn eşitsizliği

::: theorem thm:esy-korn (Korn eşitsizliği)
$U \subset \mathbb{R}^n$ açık olsun. O zaman bütün $u \in H_0^1(U; \mathbb{R}^n)$'ler için
$$ \int_U |\nabla u|^2 \, dx \le 2 \int_U |e(u)|^2 \, dx . $$ {#eq:esy-korn}
Eşitlik ancak ve ancak $\operatorname{div} u = 0$ ise geçerlidir.
:::

::: proof
Önce $u \in C_c^\infty(U; \mathbb{R}^n)$ olsun. @eq:esy-strain gereğince
$$ |e(u)|^2 = \tfrac14 \sum_{i,j} ( \partial_i u^j + \partial_j u^i )^2 = \tfrac12 |\nabla u|^2 + \tfrac12 \sum_{i,j} \partial_i u^j \, \partial_j u^i . $$
Son toplamda iki kez kısmi integrasyon yaparız ve türevler yer değiştirir:
$$ \int_U \partial_i u^j \, \partial_j u^i \, dx = - \int_U u^j \, \partial_i \partial_j u^i \, dx = \int_U \partial_j u^j \, \partial_i u^i \, dx . $$
Sağ tarafın $i$ ve $j$ üzerinden toplamı $\int (\operatorname{div} u)^2 \, dx$'tir. Demek ki
$$ \int_U |e(u)|^2 \, dx = \tfrac12 \int_U |\nabla u|^2 \, dx + \tfrac12 \int_U (\operatorname{div} u)^2 \, dx . $$ {#eq:esy-korn-identity}
İki taraf da $H^1$ normunda süreklidir. Demek ki özdeşlik bütün $u \in H_0^1(U; \mathbb{R}^n)$'ler için geçerlidir ve iki iddiayı da içerir.
:::

Bu, sıfır sınır değerleri için **Korn eşitsizliği**dir (Korn's inequality). Tek bir noktada $e(u) = 0$ iken $\nabla u$ büyük olabilir. Cisim üzerindeki integral bunu dışlar, çünkü sınırı tutulan cisim dönemez. $2$ sabiti en iyisidir (@exr:esy-korn-sharp).

::: corollary cor:esy-elasticity (Ankastre cisim)
$U \subset \mathbb{R}^n$ sınırlı ve çapı $d$ olsun. $\lambda$ ve $\mu$, $U$ üzerinde, bir $m_0 > 0$ sabiti için $2\mu \ge m_0$ ve $2\mu + n\lambda \ge m_0$ olan sınırlı ölçülebilir fonksiyonlar olsun. O zaman her $f \in L^2(U; \mathbb{R}^n)$ için şunu sağlayan yalnız bir $u \in H_0^1(U; \mathbb{R}^n)$ yer değiştirmesi vardır:
$$ \int_U \big( 2\mu \, e(u) : e(\varphi) + \lambda \operatorname{div} u \, \operatorname{div} \varphi \big) \, dx = \int_U f \cdot \varphi \, dx \qquad \text{şunların hepsi için: } \varphi \in H_0^1(U; \mathbb{R}^n) , $$ {#eq:esy-elastic-weak}
ve $\lVert \nabla u \rVert \le \frac{2d}{\pi m_0} \lVert f \rVert$'dir. Bu $u$, $\int_U \big( \mu |e(v)|^2 + \frac\lambda2 (\operatorname{div} v)^2 - f \cdot v \big) \, dx$'i $v \in H_0^1(U; \mathbb{R}^n)$'ler arasında en küçük yapan biricik fonksiyondur.
:::

::: proof
Simetrik bir $e$ matrisi için Cauchy-Schwarz eşitsizliği $(\operatorname{tr} e)^2 \le n |e|^2$ verir. Demek ki $2\mu |e|^2 + \lambda (\operatorname{tr} e)^2$, $\lambda \ge 0$ ise en az $2\mu |e|^2$, $\lambda < 0$ ise en az $(2\mu + n\lambda) |e|^2$'dir. İki durumda da en az $m_0 |e|^2$'dir. $a(u, \varphi)$, @eq:esy-elastic-weak eşitliğinin sol tarafı olsun. @thm:esy-korn gereğince
$$ a(u, u) \ge m_0 \int_U |e(u)|^2 \, dx \ge \frac{m_0}{2} \, \lVert \nabla u \rVert^2 . $$
$\lVert u \rVert \le \frac d\pi \lVert \nabla u \rVert$ (@prop:psv-poincare) ile form koersiftir ve @thm:hilb-lax-milgram $u$'yu verir. Sınır için $u$ ile test edin. Form simetriktir. $v = u + w$ için enerji, $u$'nun enerjisi artı $\frac12 a(w, w)$'dir ve bu, $w \ne 0$ için pozitiftir.
:::

Legendre-Hadamard koşulu $\lambda > -2\mu$'ye izin verir, sonuç ise $\lambda > -\frac2n \mu$ gerektirir. İkisinin arasında $u(x) = x$'in enerji yoğunluğu negatiftir. O zaman $\lambda$ ve $\mu$'sü sabit olan ankastre bir cisim kararlıdır, ama onun serbest bir parçası kararlı değildir.

## Çekilen bir çubuk

::: example ex:esy-bar (Bir ucundan çekilen bir cisim)
Bir $0 < x_1 < \ell$ çubuğunun $x_2$, $x_3$ değişkenlerinde herhangi bir kesiti vardır. $x_1 = 0$'da, noktaları bu düzlemde kayabilecek biçimde tutulur ve $x_1 = \ell$'de birim alan başına $T$ kuvvetiyle çekilir. Öteki yanlara hiçbir kuvvet etki etmez. $u = (\varepsilon x_1, -\nu \varepsilon x_2, -\nu \varepsilon x_3)$'ü deneriz: çubuk $1 + \varepsilon$ çarpanıyla uzar ve $1 - \nu\varepsilon$ çarpanıyla incelir.

Gerinim $\varepsilon \operatorname{diag}(1, -\nu, -\nu)$'dür ve gerilme sabit ve köşegendir, dolayısıyla $\operatorname{div} \sigma = 0$'dır. $\sigma_{22} = \sigma_{33} = 0$, yani $\lambda (1 - 2\nu) = 2\mu\nu$ ise yanlar serbesttir. Demek ki
$$ \nu = \frac{\lambda}{2 (\lambda + \mu)} , \qquad T = \sigma_{11} = E \varepsilon , \quad E = \lambda (1 - 2\nu) + 2\mu = \frac{\mu (3\lambda + 2\mu)}{\lambda + \mu} . $$ {#eq:esy-young}
$E$ sayısı *Young modülü*, $\nu$ ise *Poisson oranıdır*.

$\lambda = 121$ GPa ve $\mu = 81$ GPa olan bir çelik için $\nu = 0.2995$ ve $E = 210.5$ GPa buluruz. Her santimetrekare üzerinde yaklaşık bir tonun ağırlığı olan $0.1$ GPa'lık bir çekme, $1$ m'lik bir çubuğu $0.1 / 210.5$ m, yani $0.475$ mm uzatır. Kalınlığı $1$ cm olan bir çubuk metrenin milyonda $1.4$'ü kadar incelir.
:::

Sonucun $n = 3$ için koşulları $\mu > 0$ ve $3\lambda + 2\mu > 0$'dır. Bunlar ancak ve ancak $E > 0$ ve $-1 < \nu < \frac12$ ise sağlanır. $\nu \to \frac12$ için $\lambda \to \infty$'dur ve limitte cisim, kauçuğun neredeyse yaptığı gibi, hacmini korur.

Çubuk bütün sınırında ankastre değildir. Böyle problemler için Korn eşitsizliğinin başka bir biçimi gerekir.

::: remark rem:esy-korn-second (Sınır değerleri olmadan Korn eşitsizliği)
$U$ sınırlı ve bağlantılı bir Lipschitz bölgesi olsun. Yalnızca $U$'ya bağlı öyle bir $C$ sabiti vardır ki bütün $u \in H^1(U; \mathbb{R}^n)$'ler için
$$ \int_U |\nabla u - W|^2 \, dx \le C \int_U |e(u)|^2 \, dx , $$ {#eq:esy-korn-second}
burada $W$, $\nabla u$'nun $U$ üzerindeki ortalama değerinin antisimetrik parçasıdır. Demek ki gerinimi küçük olan bir cisim neredeyse katı bir cisim gibi hareket eder: bir öteleme ve $W$ dönmesi. İspat yukarıdakinden daha zordur ve onu vermiyoruz. Nitsche'nin kısa bir ispatı vardır [@nitsche1981]; Horgan'ın derlemesi [@horgan1995] uygulamaları ve $C$'nin değerlerini içerir. $\partial U$'nun alanı pozitif olan bir parçası üzerinde $u = 0$ ise @eq:esy-korn-second ve $H^1(U) \to L^2(U)$'nun kompaktlığı $W$'siz bir sınır verir. Demek ki @fig:esy-opening içindeki gibi yalnızca bir ucundan tutulan bir cismin yalnız bir yer değiştirmesi vardır.
:::

::: check chk:esy-elasticity
1. $\psi \in C_c^\infty(U)$ ile $u = \nabla \psi$ için @eq:esy-korn-identity eşitliğinin iki tarafını hesaplayın. $\int |\nabla u|^2 / \int |e(u)|^2$ ne kadar büyüktür?
2. Antisimetrik bir $W \ne 0$ matrisiyle $u(x) = Wx$ olsun. @thm:esy-korn teoreminin hangi varsayımı sağlanmaz?
3. $\lambda = \mu$ için ve $\lambda = 0$ için $\nu$ ve $E$'yi hesaplayın.
:::

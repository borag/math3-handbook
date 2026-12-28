---
title: "Fredholm alternatifi"
source: content/N11-elliptic-equations/03-weak-solutions/05-ewk-fredholm.md
source_hash: "4bc6f5b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Verileri üzerinde koşul olan bir denklem

Kaydırma olmadan Dirichlet problemi başarısız olabilir. Ama düzenli bir biçimde başarısız olur.

::: example ex:ewk-resonance (Rezonans)
$U = (0, 1)$ ve $Lu = -u'' - \pi^2 u$ olsun. $s(x) = \sin \pi x$ fonksiyonu, $s(0) = s(1) = 0$ ile $Ls = 0$'ı çözer. Demek ki çözümler biricik değildir. $u \in H_0^1(0, 1)$, $f \in L^2(0, 1)$ ile $Lu = f$'yi çözsün. Bu denklemi $s$ ile, $Ls = 0$ denklemini de $u$ ile test edin:
$$ \int_0^1 f s \, dx = \int_0^1 (u' s' - \pi^2 u s) \, dx = 0 . $$
Demek ki $f$, $s$'ye ortogonal olmalıdır. $f = 1$ için çözüm yoktur, çünkü $\int_0^1 \sin \pi x \, dx = \frac2\pi$'dir. $f = x - \frac12$ için integral $0$'dır ve çözümler vardır:
$$ u(x) = \frac{1}{\pi^2} \Big( \frac12 - x - \frac12 \cos \pi x \Big) + t \sin \pi x , \qquad t \in \mathbb{R} . $$
:::

Genel durum, $a^*(v, u) = a(u, v)$ *eşlenik formuyla*, bunun aynısıdır. Pürüzsüz katsayılar için bu form $L^* v = -\operatorname{div}(A^T \nabla v) - \operatorname{div}(b v) + c v$ operatörüne aittir. Şunlar olsun:
$$ \begin{gathered} N = \{ u \in H_0^1(U) : a(u, v) = 0 \text{ şunların her biri için: } v \in H_0^1(U) \} , \\ N^* = \{ v \in H_0^1(U) : a(u, v) = 0 \text{ şunların her biri için: } u \in H_0^1(U) \} . \end{gathered} $$
$N$, $Lu = 0$'ın çözümlerinin kümesi; $N^*$, $L^* v = 0$'ın çözümlerinin kümesidir.

::: theorem thm:ewk-fredholm (Eliptik operatörler için Fredholm alternatifi)
$U$ sınırlı, $L$ sınırlı katsayılı ve düzgün eliptik olsun.

1. Ya her $\ell \in H^{-1}(U)$ için $Lu = \ell$'nin yalnız bir $u \in H_0^1(U)$ zayıf çözümü vardır ya da $N \ne \{0\}$'dır.
2. $\dim N = \dim N^* < \infty$'dur.
3. $Lu = \ell$ denkleminin, ancak ve ancak her $v \in N^*$ için $\ell(v) = 0$ ise bir $u \in H_0^1(U)$ zayıf çözümü vardır.
4. $N = \{0\}$ ise öyle bir $C$ sabiti vardır ki her $u \in H_0^1(U)$ için $\lVert u \rVert_{H^1(U)} \le C \lVert Lu \rVert_{H^{-1}(U)}$ olur. Bu sabit yalnızca $U$'ya ve $L$'nin katsayılarına bağlıdır.
:::

::: proof
Plan: büyük bir $\mu$ ile $L + \mu$'nün tersini alın ve $\mu u$ terimini kompakt bir pertürbasyon olarak görün.

*Kompakt operatör.* $\mu = \beta + \frac{a_0}{2} > 0$ sayısını sabit tutun. @thm:ewk-existence gereğince $L + \mu$'nün sınırlı bir $G \colon H^{-1}(U) \to H_0^1(U)$ çözüm operatörü vardır. $g \in L^2(U)$ için $K g = \mu G g$ olsun. Bu, $L^2(U)$'dan $H_0^1(U)$'ya sınırlı bir dönüşümdür. @thm:esm-rellich-kondrachov gereğince $H_0^1(U)$'nun $L^2(U)$ içine içerme dönüşümü kompakttır, dolayısıyla $K$, $L^2(U)$ üzerinde kompakt bir operatördür.

*$L^2$'deki denklem.* Bir $u \in H_0^1(U)$ fonksiyonu, ancak ve ancak $(L + \mu) u = \ell + \mu u$ ise, yani şu sağlanıyorsa $Lu = \ell$'yi çözer:
$$ u - K u = G \ell . $$ {#eq:ewk-integral-equation}
Tersine, $u \in L^2(U)$, @eq:ewk-integral-equation denklemini sağlıyorsa $u \in H_0^1(U)$'dur, çünkü $G$'nin değerleri oradadır. Demek ki $N = \ker(1 - K)$'dır. @thm:fred-alternative gereğince $1 - K$, ancak ve ancak birebirse örtendir ve o zaman tersi sınırlıdır. Bu, 1. iddiadır: $N = \{0\}$ ise @eq:ewk-integral-equation denklemini çözün. $N \ne \{0\}$ ise teklik yoktur.

*Kestirim.* $N = \{0\}$ ise $\lVert u \rVert \le C \lVert G\ell \rVert \le C' \lVert \ell \rVert_{H^{-1}(U)}$'dur. $u = G(\ell + \mu u)$ eşitliğinden $H^1(U)$'daki sınırı elde ederiz. Bu, 4. iddiadır.

*Eşlenik operatör.* Eşlenik form artı $\mu \int_U uv \, dx$, aynı sabitlerle sınırlı ve koersiftir, dolayısıyla bir $G^*$ çözüm operatörü vardır. $f, g \in L^2(U)$ için $u = Gf$ ve $v = G^* g$ olsun. O zaman
$$ \int_U (Gf) \, g \, dx = a(u, v) + \mu \int_U uv \, dx = \int_U f \, (G^* g) \, dx . $$
Demek ki $K^* = \mu G^*$, $K$'nin $L^2(U)$'daki eşleniğidir ve önceki gibi $N^* = \ker(1 - K^*)$'dır. Gerçek skalerler için Riesz-Fréchet teoremi $K'$ devriğini $K^*$ ile özdeşleştirir. @thm:fred-alternative teoreminin 2. maddesi gereğince iki boyut sonlu ve eşittir. Bu, 2. iddiadır.

*Çözülebilirlik.* @prop:fred-solvability gereğince @eq:ewk-integral-equation denkleminin, ancak ve ancak her $v \in N^*$ için $\int_U (G \ell) \, v \, dx = 0$ ise bir çözümü vardır. Böyle bir $v$ için $v = \mu G^* v$'dir. $w = G\ell$ ile
$$ \int_U w v \, dx = a(w, G^* v) + \mu \int_U w \, G^* v \, dx = \ell(G^* v) = \frac1\mu \ell(v) . $$
Demek ki koşul, her $v \in N^*$ için $\ell(v) = 0$ olmasıdır.
:::

Sözle: *teklik varlığı gerektirir*. Bir problemin bütün veriler için bir çözümü olduğunu ispatlamak için $Lu = 0$'ın $0$'dan başka çözümü olmadığını göstermek yeterlidir. Bölüm 5'in maksimum ilkesi bunu $c \ge 0$ ve herhangi bir sınırlı $b$ için yapacaktır.

3\. maddede koşul, her doğrusal denklem için gereklidir, çünkü $\ell(v) = a(u, v) = 0$'dır. Teorem, başka hiçbir şeyin ters gidemeyeceğini söyler.

## Hangi sayılar istisnadır

::: corollary cor:ewk-spectrum (İstisna olan sayılar)
$U$ ve $L$, @thm:ewk-fredholm teoremindeki gibi olsun. $\Sigma$, $Lu = \mu u$'nun $H_0^1(U)$'da bir $u \ne 0$ çözümü olan bütün $\mu \in \mathbb{R}$'lerin kümesi olsun. O zaman $\Sigma \subset (-\beta, \infty)$'dur ve her sınırlı aralık $\Sigma$'nın yalnızca sonlu sayıda noktasını içerir. $\mu \notin \Sigma$ için $Lu - \mu u = \ell$ denkleminin her $\ell \in H^{-1}(U)$ için yalnız bir $u \in H_0^1(U)$ zayıf çözümü vardır.
:::

::: proof
$\mu \le -\beta$ olsun ve $u \in H_0^1(U)$ ile $Lu = \mu u$ olsun. @eq:ewk-energy gereğince $0 = a(u, u) - \mu \lVert u \rVert^2 \ge \frac{a_0}{2} \lVert \nabla u \rVert^2$'dir, dolayısıyla @eq:ewk-poincare gereğince $u = 0$'dır. Demek ki $\Sigma \subset (-\beta, \infty)$'dur.

$\mu_0 = \beta + \frac{a_0}{2}$ olsun ve $G$, $L + \mu_0$'ın çözüm operatörü olsun. O zaman $Lu = \mu u$, $u = (\mu + \mu_0) G u$ demektir. Demek ki $\mu \in \Sigma$ için $\frac{1}{\mu + \mu_0}$ sayısı, $L^2(U)$ üzerindeki ya da bunun karmaşık hâli üzerindeki kompakt $G$ operatörünün bir özdeğeridir. @thm:fred-spectrum gereğince yalnızca sonlu sayıda özdeğer için $\frac{1}{\mu + \mu_0} \ge \varepsilon$'dur. Son iddia, $L - \mu$ için @thm:ewk-fredholm teoremidir.
:::

$L = -\Delta$ için $\Sigma$ kümesi, N9'un $\lambda_k$ özdeğerlerinin kümesidir (@thm:psv-eigenfunctions). @fig:ewk-fredholm, $\mu$ istisna olan bir sayıya yaklaştığında çözümün nasıl büyüdüğünü gösteriyor. Bölüm 8, $\Sigma$'yı genel $L$ için inceler.

::: figure fig:ewk-fredholm {fig=n11-ewk-fredholm width=0.95}
$-u'' - \mu u = f$, $u(0) = u(1) = 0$ probleminin çözümünün $L^2(0, 1)$'deki $\lVert u \rVert$ normu, $\frac{\mu}{\pi^2}$'ye karşı, logaritmik ölçekte. (a) $f = x$ için her $\pi^2 k^2$ özdeğerinde bir kutup vardır. (b) $f = 1$ için $\mu = 4\pi^2$'de kutup yoktur, çünkü $\int_0^1 \sin 2\pi x \, dx = 0$'dır.
:::

::: check chk:ewk-fredholm
1. Hangi $m \ge 1$ için $-u'' - 4\pi^2 u = \sin m \pi x$'in $H_0^1(0, 1)$'de bir çözümü vardır?
2. $U$ sınırlı ve $N = \{0\}$ olsun. $N^* = \{0\}$ mıdır?
3. @thm:ewk-fredholm teoreminin ispatı $U$'nun sınırlı olmasını nerede kullanır?
4. Her $f \in L^2(0, 1)$ için $-u'' + 3u' = f$'nin $H_0^1(0, 1)$'de yalnız bir çözümü olduğunu teklikle gösterin.
:::

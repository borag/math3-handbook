---
title: "Weyl integral formülü"
source: content/G12-lie-groups/09-weyl-formulas/02-wint-integration.md
source_hash: "89dec368"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$ üzerindeki bir sınıf fonksiyonunu $T$ üzerindeki değerleri belirler. Demek ki $G$ üzerindeki integrali $T$ üzerinde bir integral olmalıdır. Ama eşlenik sınıflarının büyüklükleri farklıdır. Şu dönüşümü ele alalım:
$$ q \colon G/T \times T \to G , \qquad q(gT, t) = gtg^{-1} , $$
@eq:mtor-q içindeki bu dönüşüm bize büyüklüğü söyler.

## Ağırlık fonksiyonu

$t \in T$ için şöyle koyalım:
$$ J(t) = \prod_{\alpha \in \Phi^+} |1 - e^{-\alpha}(t)|^2 = \prod_{\alpha \in \Phi} (1 - e^{\alpha}(t)) . $$ {#eq:wint-density}
$\overline{e^\alpha(t)} = e^{-\alpha}(t)$ olduğundan iki çarpım aynıdır. @lem:mtor-regular gereğince $J(t) = 0$ ancak ve ancak $t$ tekil ise geçerlidir. $J$'nin toplam kütlesine ve bunun için A9'un payda özdeşliğine ihtiyacımız vardır.

::: lemma lem:wint-denominator (Simit üzerinde payda) {lean="none: the statement uses the Weyl denominator, which this library has not defined yet"}
$w \in W$ için $\det(w) = \pm1$, $w$'nin $i\mathfrak{t}$ üzerindeki determinantı olsun. O zaman $w\rho - \rho$ köklerin bir toplamıdır, dolayısıyla $X^*(T)$'dedir ve
$$ \prod_{\alpha \in \Phi^+} (1 - e^{-\alpha}) = \sum_{w \in W} \det(w)\, e^{w\rho - \rho} \quad \text{şunun üzerinde: } T , \qquad \int_T J(t) \, dt = |W| . $$ {#eq:wint-denominator}
:::

::: proof
$\Phi$ boş ise bütün terimler $1$'dir. Değilse A9'un kök sistemine geçmek için @prop:mtor-roots-a9 önermesini ve @thm:mtor-weyl-roots teoremini kullanırız. $\alpha_i$'nin $s_i$ yansıması $\alpha_i$'yi $-\alpha_i$'ye götürür ve öteki pozitif kökleri permüte eder (@lem:wgrp-simple-permutes). Demek ki $s_i\rho = \rho - \alpha_i$'dir ve bu nedenle $\rho(\alpha_i^\vee) = 1$'dir. $s_i$'ler $W$'yi üretir ve $W$ kökleri permüte eder; dolayısıyla $w\rho - \rho$ her $w$ için köklerin bir toplamıdır.

Birinci eşitlik, $e^{-\rho}$ ile çarpılmış @prop:wchf-denominator önermesidir. A9'un $\varepsilon(w)$ işareti $\det(w)$'dir, çünkü her yansımanın determinantı $-1$'dir. Çarpmadan sonra iki taraf da, $\beta$'ları $\mathbb{Z}\Phi \subseteq X^*(T)$ kök kafesinde olan $e^\beta$'ların bileşimleridir. $e^\beta$'yı $T$ üzerindeki $e^\beta$ fonksiyonuna götüren kural toplamları ve çarpımları korur, dolayısıyla eşitlik $T$ üzerindeki fonksiyonlar için geçerlidir.

$H_\rho \in i\mathfrak{t}$, @eq:mtor-form iç çarpımı için $(H_\rho, H) = \rho(H)$ olan eleman olsun. Bütün $i$'ler için $\rho(\alpha_i^\vee) > 0$ olduğundan bu eleman $C$ odasındadır, dolayısıyla $\rho$'yu yalnızca $w = e$ sabit bırakır (@thm:mtor-weyl-roots). Demek ki $|W|$ tane $w\rho - \rho$ ağırlığı birbirinden farklıdır. Farklı $\mu, \nu$ ağırlıkları için $e^\mu\overline{e^\nu} = e^{\mu - \nu}$'nün $T$ üzerindeki ortalaması $0$, $\mu = \nu$ için $1$'dir. Demek ki toplamın mutlak değerinin karesinin ortalaması $|W|$'dir ve bu kare $J$'dir.
:::

## Formül

$G$ grubu $G/T$ üzerinde etki eder. $d(gT)$, $G/T$ üzerinde, $dg$'nin $G \to G/T$ altındaki görüntüsü olan ölçü olsun. Bu ölçü değişmezdir, toplam kütlesi $1$'dir ve
$$ \int_{G/T} F(gT) \, d(gT) = \int_G F(gT) \, dg . $$ {#eq:wint-quotient}

::: theorem thm:wint-integration (Weyl integral formülü) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
$G$, $T$ maksimal simidi olan bir kompakt bağlantılı Lie grubu olsun. Her sürekli $f \colon G \to \mathbb{C}$ fonksiyonu için
$$ \int_G f(x) \, dx = \frac{1}{|W|}\int_T \Big( \int_{G/T} f(gtg^{-1}) \, d(gT) \Big) \prod_{\alpha \in \Phi^+} |1 - e^{-\alpha}(t)|^2 \, dt . $$ {#eq:wint-integration}
Formül her $f \ge 0$ Borel fonksiyonu ve her $f \in L^1(G)$ için de geçerlidir. $f$ bir sınıf fonksiyonu ise
$$ \int_G f(x) \, dx = \frac{1}{|W|}\int_T f(t)\, J(t) \, dt . $$ {#eq:wint-class}
:::

Bu, **Weyl integral formülü**dür (Weyl integration formula).

::: proof
$G = T$ ise iki taraf da $\int_T f(t) \, dt$'dir. Bu nedenle $T \ne G$ olsun.

*Formlar.* @thm:mtor-conjugacy teoreminin ispatındaki $\mathfrak{g} = \mathfrak{m} \oplus \mathfrak{t}$ parçalanışını ve yönlendirmeleri kullanırız. Bu yönlendirmeler için $\mathfrak{m}$ üzerinde bir ve $\mathfrak{t}$ üzerinde bir hacim elemanı, $\mathfrak{g}$ üzerinde ise bunların çarpımını seçin. Sol ötelemeler bunları en yüksek dereceli değişmez formlara dönüştürür: $G$ üzerinde $\omega_G$, $T$ üzerinde $\omega_T$ ve $G/T$ üzerinde $\omega_{G/T}$. Sonuncusu iyi tanımlıdır, çünkü $s \in T$ için $\operatorname{Ad}(s)|_{\mathfrak{m}}$'nin determinantı $1$'dir. Her forma göre integral almak değişmez bir ölçü verir ve üç toplam kütlenin hepsi pozitiftir. $G$ ve $T$ üzerinde bu ölçüler Haar ölçülerinin katlarıdır. $G/T$ üzerinde $\nu$, toplam kütlesi $1$ olan değişmez bir ölçü olsun. Sürekli $F$ ve her $g \in G$ için $\int F(gx) \, d\nu(x) = \int F \, d\nu$'dür. $g$ üzerinden ortalama alır ve integrallerin sırasını değiştiririz. Her $x$ için $F(gx)$'in ortalaması $\int_G F(gT) \, dg$'dir, dolayısıyla $\nu = d(gT)$'dir.

*Jacobi determinantı.* @eq:mtor-jacobian gereğince $q^*\omega_G$ geri çekmesi, $\omega_{G/T}$ ile $\omega_T$'nin çarpımının, $\operatorname{Ad}(t^{-1}) - 1$'in $\mathfrak{m}$ üzerindeki determinantı ile çarpımıdır. Bunu $\mathfrak{m}_{\mathbb{C}}$ üzerinde hesaplarız. Bu uzay $T$ altında değişmezdir ve $\mathfrak{t}_{\mathbb{C}}$'nin bir tümleyenidir, dolayısıyla $\mathfrak{g}_\alpha$'ların toplamıdır (@eq:mtor-root-spaces). Bunların boyutu $1$'dir (@prop:mtor-roots-a9) ve $\operatorname{Ad}(t^{-1})$, $\mathfrak{g}_\alpha$ üzerinde $e^{-\alpha}(t)$ ile etki eder. Demek ki determinant şudur:
$$ \prod_{\alpha \in \Phi} (e^{-\alpha}(t) - 1) = \prod_{\alpha \in \Phi^+} |e^{-\alpha}(t) - 1|^2 = J(t) . $$

*Derece.* $f$ pürüzsüz olsun. $q$'nun derecesi $|W|$'dir (@eq:mtor-degree), dolayısıyla $q^*(f\omega_G)$'nin integrali, $f\omega_G$'nin integralinin $|W|$ katıdır (@def:drc-degree). Üç toplam kütleyi bir araya toplayan tek bir $c > 0$ sabitiyle bu şunu söyler:
$$ |W|\int_G f(x) \, dx = c\int_T\int_{G/T} f(gtg^{-1})\, J(t) \, d(gT) \, dt . $$
$f = 1$ için sağ taraf @lem:wint-denominator gereğince $c|W|$'dir, dolayısıyla $c = 1$'dir. Her sürekli fonksiyon pürüzsüz fonksiyonların düzgün limitidir ve $f$ az değiştiğinde iki taraf da az değişir. Demek ki formül sürekli $f$ için geçerlidir.

*Borel fonksiyonları.* @eq:wint-integration eşitliğinin sağ tarafı, $f$'nin $G$ üzerindeki sonlu bir Borel ölçüsüne göre integralidir; bu ölçü, $|W|^{-1}J(t) \, d(gT) \, dt$ ölçüsünün $q$ altındaki görüntüsüdür. Sürekli fonksiyonların bu ölçüye göre integralleri Haar ölçüsüne göre olanlarla aynıdır. Demek ki iki ölçü aynıdır (@thm:rmk-riesz) ve formül $f \ge 0$ Borel fonksiyonları ve integrallenebilir $f$ için geçerlidir.

*Sınıf fonksiyonları.* $f$ bir sınıf fonksiyonu ise $f(gtg^{-1}) = f(t)$'dir ve içteki integral $f(t)$'dir.
:::

::: example ex:wint-so3 (Dönmeler ve birim kuaterniyonlar)
*$SO(3)$.* $T$, $z$ ekseni çevresindeki $R(\theta)$ dönmelerinden oluşsun. @ex:mtor-coroots gereğince kökler, $e^\alpha(R(\theta)) = e^{i\theta}$ olmak üzere $\pm\alpha$'dır. Demek ki $J = |1 - e^{-i\theta}|^2 = 2 - 2\cos\theta$ ve $|W| = 2$'dir. Bir sınıf fonksiyonu için
$$ \int_{SO(3)} f = \frac12 \int_{-\pi}^{\pi} f(R(\theta))\,(2 - 2\cos\theta) \, \frac{d\theta}{2\pi} = \int_0^\pi f(R(\theta))\, \frac{1 - \cos\theta}{\pi} \, d\theta , $$
çünkü $R(\theta)$ ile $R(-\theta)$ eşleniktir. Bu, @eq:lhaa-angle içindeki açının yoğunluğudur.

*$SU(2)$.* Burada $e^\alpha(d(t)) = e^{2it}$'dir, dolayısıyla $J = |1 - e^{-2it}|^2 = 4\sin^2t$'dir. @thm:sutw-integration teoremindeki gibi, $[0, \pi]$ üzerinde $\frac2\pi\sin^2t$ yoğunluğunu elde ederiz.
:::

## Rastgele bir üniter matrisin özdeğerleri

::: corollary cor:wint-eigenvalues (Rastgele bir üniter matrisin özdeğerleri) {lean="none: the proof needs the Weyl integration formula, which this library has not stated yet"}
$f$, $U(1)^n$ üzerinde, değişkenleri permüte edildiğinde değişmeyen sürekli bir fonksiyon olsun. $g \in U(n)$ için $f(g)$, $f$'nin, $g$'nin katlılıklarıyla alınan özdeğerlerindeki değeri olsun. O zaman
$$ \int_{U(n)} f(g) \, dg = \frac{1}{n!\,(2\pi)^n}\int_{[0, 2\pi]^n} f(e^{i\theta_1}, \dots, e^{i\theta_n}) \prod_{j<k} |e^{i\theta_j} - e^{i\theta_k}|^2 \, d\theta_1 \cdots d\theta_n . $$ {#eq:wint-eigenvalues}
:::

::: proof
$T$ köşegen simit olsun. $T$ üzerindeki $f$ fonksiyonu süreklidir ve $W = S_n$ onu korur; dolayısıyla @cor:mtor-classes gereğince yalnız bir sürekli sınıf fonksiyonuna genişler ve bu $f(g)$'dir. Pozitif kökler $j < k$ olan $\theta_j - \theta_k$'lerdir ve $|1 - e^{-i(\theta_j - \theta_k)}| = |e^{i\theta_j} - e^{i\theta_k}|$'dir. Şimdi @eq:wint-class formülünü $|W| = n!$ ile kullanın.
:::

Demek ki rastgele bir sırada alınan $(\theta_1, \dots, \theta_n)$ açılarının yoğunluğu $\frac{1}{n!(2\pi)^n}\prod_{j<k} |e^{i\theta_j} - e^{i\theta_k}|^2$'dir. $n = 2$ için bu $\frac{1}{4\pi^2}(1 - \cos(\theta_1 - \theta_2))$'dir, bkz. @fig:wint-density.

::: figure fig:wint-density {fig=g12-wint-density width=0.72}
$U(2)$'nin rastgele bir matrisinin iki açısının, karşılıklı kenarları yapıştırılmış $[0, 2\pi]^2$ karesi üzerindeki yoğunluğu. Yoğunluk $\theta_1 = \theta_2$ köşegeni üzerinde $0$'dır, $\theta_1 = \theta_2 \pm \pi$ için en büyüktür. Noktalar $400$ rastgele matrisin açılarıdır; her matrisin iki açısı rastgele bir sıradadır.
:::

$0 < \varepsilon < \pi$ olsun. $U(2)$'nin rastgele bir matrisinin iki özdeğerinin açıları arasındaki $\psi$ farkının $[-\pi, \pi]$ üzerindeki yoğunluğu $\frac{1}{2\pi}(1 - \cos\psi)$'dir. Demek ki $|\psi| < \varepsilon$ olmasının olasılığı $\frac1\pi(\varepsilon - \sin\varepsilon)$'dir; bu, küçük bir $\varepsilon$ için yaklaşık $\frac{\varepsilon^3}{6\pi}$'dir. İki bağımsız nokta için olasılık $\frac\varepsilon\pi$'dir. Özdeğerlerin birbirini ittiği söylenir (@fig:wint-spacing).

::: figure fig:wint-spacing {fig=g12-wint-spacing width=0.95}
Solda: $U(20)$'nin rastgele bir matrisinin $20$ özdeğeri. Sağda: $20$ bağımsız rastgele nokta. Özdeğerler daha düzenli dağılmıştır.
:::

::: pitfall pit:wint-weight (Kolayca unutulan iki çarpan)
$J$'yi yazmazsanız $G$ üzerindeki ortalamayı değil, $T$ üzerindeki ortalamayı elde edersiniz. $U(2)$ için $|\operatorname{tr} t|^2$'nin $T$ üzerindeki ortalaması $2$'dir, $G$ üzerindeki ise $1$'dir. $\frac{1}{|W|}$'yi yazmazsanız $1$ fonksiyonunun ortalaması $|W|$ olur. Böyle her formülü önce $f = 1$ ile test edin.
:::

::: check chk:wint-integration
1. $SU(3)$ için $J$'yi, $\theta_1 + \theta_2 + \theta_3 = 0$ olan $\theta_1, \theta_2, \theta_3$ açılarıyla yazın.
2. $|\operatorname{tr} g|^4$'ün $U(2)$ üzerindeki ortalamasını $\psi$'nin yoğunluğundan hesaplayın.
3. $G$ bir simit ise @thm:wint-integration ne söyler?
:::

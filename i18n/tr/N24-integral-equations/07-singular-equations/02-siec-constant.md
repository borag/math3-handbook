---
title: Kapalı bir eğri üzerinde sabit katsayılar
source: content/N24-integral-equations/07-singular-equations/02-siec-constant.md
source_hash: "0c2e6811"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Gamma$, Bölüm 6'daki gibi, $C^2$ sınıfından bir kapalı eğri olsun ve $D$ iç bölgesi solunda olsun. $S$, tekil Cauchy operatörü olsun:
$$ (S\varphi)(t) = \frac{1}{\pi i} \operatorname{PV} \int_\Gamma \frac{\varphi(\tau)}{\tau - t} \, d\tau . $$
$a$, $b$ ve $f$, $\Gamma$ üzerinde fonksiyonlar ve $k(t, \tau)$ zayıf tekilliği olan bir çekirdek olsun. $\varphi$ için aşağıdaki biçimde bir denkleme **tekil integral denklemi** (singular integral equation) denir:
$$ a(t) \, \varphi(t) + b(t) \, (S\varphi)(t) + \int_\Gamma k(t, \tau) \, \varphi(\tau) \, d\tau = f(t) . $$ {#eq:siec-equation}
Bu kısımda $a$ ve $b$ sayıdır ve $k = 0$'dır.

## Sabitler neden belirleyicidir

@thm:plem-boundary-values gereğince her yoğunluğun iki parçası vardır. $P_+ = \frac12 (I + S)$ ve $P_- = \frac12 (I - S)$ izdüşümleriyle $\varphi = P_+\varphi + P_-\varphi$'dir; $P_+ \varphi$ ve $-P_-\varphi$, $C\varphi$ Cauchy integralinin içeriden ve dışarıdan limitleridir. $S$, birinci parça üzerinde 1, ikinci parça üzerinde $-1$'dir. Demek ki
$$ a\varphi + bS\varphi = (a + b) P_+\varphi + (a - b) P_-\varphi . $$ {#eq:siec-split}
Denklem, parçalardan birini $a + b$ ile, ötekini $a - b$ ile çarpar. İki sayının hiçbiri 0 değilse bölebiliriz.

::: theorem thm:siec-constant (Sabit katsayılar) {lean="none: the operator S is not in Mathlib; the algebra of the proof is exr:siec-algebra-lean"}
$X$, $0 < \alpha < 1$ ile $C^\alpha(\Gamma)$ ya da $L^2(\Gamma)$ olsun ve $a, b \in \mathbb{C}$ olsun.

1. $a^2 \ne b^2$ ise her $f \in X$ için $a\varphi + bS\varphi = f$ denkleminin $X$'te tam olarak bir çözümü vardır:
$$ \varphi = \frac{af - bSf}{a^2 - b^2} . $$ {#eq:siec-constant-solution}
2. $a = b \ne 0$ olsun. Denklemin $X$'te ancak ve ancak $Sf = f$ ise bir çözümü vardır. O zaman çözümler, $S\psi = -\psi$ olan bütün $\psi \in X$ ile $\varphi = \frac{1}{2a} f + \psi$'dir.
3. $a = -b \ne 0$ olsun. Denklemin $X$'te ancak ve ancak $Sf = -f$ ise bir çözümü vardır. O zaman çözümler, $S\psi = \psi$ olan bütün $\psi \in X$ ile $\varphi = \frac{1}{2a} f + \psi$'dir.

Madde 2 ve 3'te homojen denklemin çözüm uzayı sonsuz boyutludur ve sağ tarafların sonsuz çoklukta bağımsız doğrusal koşulu sağlaması gerekir.
:::

::: proof
$S$ operatörü $X$'i $X$'in içine gönderir, sınırlıdır ve $S^2 = I$'dır. $C^\alpha(\Gamma)$ için bu olgular @thm:plem-privalov ve @thm:plem-boundary-values teoremleridir, $L^2(\Gamma)$ için ise @thm:plem-l2 içindeki madde 1'dir.

*Madde 1.* Sayılar $S$ ile değişmelidir, dolayısıyla
$$ (aI - bS)(aI + bS) = (aI + bS)(aI - bS) = a^2 I - b^2 S^2 = (a^2 - b^2) I . $$ {#eq:siec-product}
$a\varphi + bS\varphi = f$ ise $aI - bS$'yi uygular ve @eq:siec-constant-solution eşitliğini elde ederiz. Tersine, ikinci çarpım bu $\varphi$'nin bir çözüm olduğunu gösterir.

*Madde 2 ve 3.* $a = b \neq 0$ olsun. Denklem $2a P_+\varphi = f$ der. Bir çözümü varsa $f$, $P_+$'nın görüntüsündedir, dolayısıyla $Sf = f$'dir. $Sf = f$ ise $P_+ f = f$'dir ve $\varphi = \frac{1}{2a} f$ bir çözümdür. Ötekilerin ondan farkı, $P_+$ operatörünün çekirdeğinin (sıfır uzayının) bir elemanıdır, yani $S\psi = -\psi$ olan bir $\psi$'dir. $a = -b$ için $P_+$ ile $P_-$'nin yerlerini değiştirin.

*Boyutlar.* $z_0 \in D$ olsun. $\tau^n$, $n \ge 0$, fonksiyonları $S\varphi = \varphi$'yi sağlar, çünkü $D$'de holomorf olan fonksiyonların sınır değerleridir. $(\tau - z_0)^{-n}$, $n \ge 1$, fonksiyonları $S\varphi = -\varphi$'yi sağlar, çünkü dışarıda holomorfturlar ve $\infty$'da limitleri 0'dır. İki aile de doğrusal bağımsızdır. Demek ki $P_+$'nın ve $P_-$'nin görüntüleri sonsuz boyutludur. 2. maddede sıfır uzayı $P_-$'nin görüntüsüdür. $f$ üzerindeki koşul $P_-f = 0$'dır ve $X$'in, $P_+$'nın görüntüsüne göre bölüm uzayı $P_-$'nin görüntüsüne izomorftur. Madde 3, işaretlerin yer değiştirmesiyle aynıdır.
:::

$a^2 = b^2$ ise hem varlık hem teklik, üstelik sonsuz boyutta, bozulur. $a^2 \ne b^2$ ise $aI + bS$'nin aynı biçimde sınırlı bir tersi vardır. Fredholm'ün $\varphi - \lambda K\varphi = f$ denkleminin tersine, istisnai değerlerden oluşan bir dizi yoktur: $S$'nin spektrumunda yalnızca 1 ve $-1$ noktaları vardır ve her biri sonsuz katlı bir özdeğerdir.

::: example ex:siec-constant (İki ve bir)
0, $\Gamma$'nın içinde olsun. Şu denklemi çözelim:
$$ 2\varphi + S\varphi = \tau^2 + \frac1\tau . $$
Burada $\tau^2$ içeriden bir sınır değeri, $\frac1\tau$ ise dışarıdan, $\infty$'daki limiti 0 olan bir sınır değeridir. Demek ki $a + b = 3$ birinci terime, $a - b = 1$ ikinci terime etki eder:
$$ \varphi(\tau) = \frac{\tau^2}{3} + \frac1\tau . $$
@eq:siec-constant-solution formülü aynısını verir: $\frac13 \big( 2\tau^2 + \frac2\tau - \tau^2 + \frac1\tau \big)$. 0'ı çevreleyen her eğri için çözüm aynıdır.
:::

::: example ex:siec-two-signs (Gerçek ve sanal katsayılar)
$a = 1$ ve $b = i$ için $a^2 - b^2 = 2$'dir, dolayısıyla $\varphi + iS\varphi = f$'nin çözümü $\varphi = \frac12 (f - iSf)$'dir. $a$ gerçek ve $b \ne 0$ saf sanal ise $a^2 - b^2 = a^2 + |b|^2 > 0$'dır ve denklem her zaman tek türlü çözülebilir. Gerçek doğru üzerinde de $S^2 = I$'dır (@prop:plem-line) ve aynı formül geçerlidir. Orada, gerçek $a$ ve $c \neq 0$ ile $a\varphi(x) + \frac{c}{\pi} \operatorname{PV} \int_{\mathbb{R}} \frac{\varphi(t)}{t - x} \, dt = f(x)$ denklemi bu durumdadır, çünkü $\frac1\pi = \frac{i}{\pi i}$'dir. Bir aralık üzerinde $S^2$, $I$ değildir ve Kısım 7.5 başka bir yöntem gerektirir.
:::

## Hilbert çekirdeği

Birim çember üzerinde denklemi, parametrenin gerçek fonksiyonlarıyla yazabiliriz. $f \in L^2(-\pi, \pi)$ için $Mf = \frac{1}{2\pi} \int_{-\pi}^\pi f(\sigma) \, d\sigma$, $f$'nin ortalaması olsun ve şöyle koyun:
$$ \mathcal{H}f = i(S - M)f , \qquad (\mathcal{H}f)(s) = \frac{1}{2\pi} \operatorname{PV} \int_{-\pi}^\pi f(\sigma) \cot \frac{\sigma - s}{2} \, d\sigma . $$ {#eq:siec-hilbert-kernel}
İkinci formül @eq:plem-circle-kernel eşitliğidir ve $2\pi$ periyotlu, $C^\alpha$ sınıfından $f$ için geçerlidir. @eq:plem-circle eşitliğinden şunu elde ederiz:
$$ \mathcal{H}e^{ins} = i \operatorname{sgn}(n) \, e^{ins} , \qquad \mathcal{H} \cos ns = -\sin ns , \qquad \mathcal{H} \sin ns = \cos ns \quad (n \ge 1) , \qquad \mathcal{H}1 = 0 . $$ {#eq:siec-hilbert-fourier}
Demek ki $\mathcal{H}$, $L^2(-\pi, \pi)$ üzerinde sınırlı bir operatördür ve $\mathcal{H}^2 = -(I - M)$'dir.

::: example ex:siec-hilbert-equation (Birinci tür denklem)
$L^2(-\pi, \pi)$'de $\mathcal{H}\varphi = f$'yi çözelim. $\mathcal{H}\varphi$'nin ortalaması her zaman 0'dır, dolayısıyla
$$ \int_{-\pi}^\pi f(\sigma) \, d\sigma = 0 $$ {#eq:siec-mean-condition}
koşulu gereklidir. Sağlanıyorsa $\mathcal{H}(-\mathcal{H}f) = f - Mf = f$'dir, dolayısıyla $-\mathcal{H}f$ bir çözümdür. $\mathcal{H}\psi = 0$ ise $\psi = M\psi$ bir sabittir. Demek ki çözümler şunlardır:
$$ \varphi(s) = c - \frac{1}{2\pi} \operatorname{PV} \int_{-\pi}^\pi f(\sigma) \cot \frac{\sigma - s}{2} \, d\sigma , \qquad c \in \mathbb{C} , $$ {#eq:siec-hilbert-inverse}
burada integral, Hölder fonksiyonu olan $f$'ler için @eq:siec-hilbert-kernel içindeki integraldir, genel olarak ise $\mathcal{H}f$ yerine durur. $f$ üzerinde bir koşul ve bir serbest sabit vardır. Bu, sıfır uzayının boyutu 1 olan Fredholm alternatifine benzer. Ama çekirdek tekildir ve başka eğriler üzerinde, başka katsayılarla iki sayının eşit olması gerekmediğini göreceğiz.
:::

::: pitfall pit:siec-first-kind (Birinci tür, ama yine de iyi konulmuş)
$S\varphi = f$ denkleminde integralin dışında bir $a\varphi$ terimi yoktur, dolayısıyla birinci tür bir denklemdir. Kompakt bir operatör için böyle bir denklem kötü konulmuştur: $f$'deki küçük hatalar $\varphi$'yi istenen her miktarda değiştirebilir. $S$ için bu yanlıştır. Çözüm $\varphi = Sf$'dir ve $S$ sınırlıdır. İkinci tür bir denklemde $a\varphi$ teriminin yaptığını burada çekirdeğin güçlü tekilliği yapar.
:::

::: check chk:siec-constant
1. $a\varphi + S\varphi = f$, $L^2(\Gamma)$'da her $f$ için hangi $a$ sayılarıyla tek türlü çözülebilir?
2. 0, $\Gamma$'nın içindeyken $\varphi + iS\varphi = \tau$'yu çözün.
3. $a^2 \ne b^2$ ve $b \neq 0$ olan $aI + bS$ operatörü neden “sayı çarpı $I$ artı kompakt bir operatör” biçiminde değildir?
:::

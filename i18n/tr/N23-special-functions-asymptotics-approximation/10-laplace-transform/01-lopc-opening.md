---
title: Bir tablodan bir teoreme
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/01-lopc-opening.md
source_hash: "1a641adb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir tabloyu geriye doğru okumak

N4, $y(0) = 0$ ile $y' + 2y = 2$ gibi bir denklemi üç hamlede çözer. [[laplace-transform]] denklemi $(s + 2) Y(s) = \frac2s$'ye çevirir. Cebir $Y(s) = \frac1s - \frac{1}{s + 2}$ verir. Sonra bir tabloda $\frac1s$, 1 fonksiyonunun yanında ve $\frac{1}{s + 2}$, $e^{-2t}$'nin yanında durur, dolayısıyla $y(t) = 1 - e^{-2t}$'dir.

Son hamle tabloyu sağdan sola okur. Buna ancak başka hiçbir fonksiyonun dönüşümü aynı değilse izin vardır. $y$'yi $t = 3$ noktasında değiştirirsek $y$'nin hiçbir integrali değişmez, dolayısıyla dönüşüm aynı kalır. Demek ki iki farklı fonksiyonun dönüşümü aynı olabilir. Bu iki fonksiyon bir aralıkta ya da ölçüsü pozitif olan bir kümede de farklı olabilir mi? Ve bir dönüşüm tabloda yoksa fonksiyonunu nasıl buluruz?

Bu bölüm iki soruyu da cevaplar. İntegralin her sonlu noktanın yakınında anlamlı olduğu en geniş fonksiyon sınıfıyla çalışır.

::: definition def:lopc-transform (Yerel integrallenebilir bir fonksiyonun dönüşümü) {lean="none: Mathlib has the Mellin transform as mellin and no Laplace transform as a limit over [0, T]"}
Bir $f \colon [0, \infty) \to \mathbb{C}$ fonksiyonu ölçülebilirse ve her $T > 0$ için $\int_0^T |f(t)| \, dt < \infty$ ise *yerel integrallenebilirdir*. $f$ yerel integrallenebilir olsun ve $s \in \mathbb{C}$ olsun.
$$ F(s) = \mathcal{L}f(s) = \lim_{T \to \infty} \int_0^T e^{-st} f(t) \, dt $$ {#eq:lopc-transform}
limiti $\mathbb{C}$'de varsa dönüşümün $s$'de *yakınsadığını* söyleriz. $\int_0^\infty e^{-t \operatorname{Re} s} |f(t)| \, dt < \infty$ ise dönüşüm $s$'de *mutlak yakınsar*.
:::

Mutlak yakınsaklık yakınsaklığı gerektirir. N4, $|f(t)| \le M e^{\alpha t}$ olan parçalı sürekli bir $f$ ve gerçek $s > \alpha$ ister (@def:lsys-laplace). O zaman dönüşüm mutlak yakınsar ve iki tanım aynı sayıyı verir. $t^{-1/2}$ ya da $\ln t$ gibi fonksiyonlar yenidir, çünkü 0'ın yakınında sınırlı değildirler. @eq:lopc-transform içindeki limit için, yakınsaklığın mutlak olmadığı yerde de, $\int_0^\infty e^{-st} f(t) \, dt$ yazarız.

## Bir yakınsaklık noktası bir yarı düzlem verir

Bir noktada yakınsayan bir kuvvet serisi bir diskte yakınsar. Bir Laplace integralinde diskin yerini bir yarı düzlem alır. Neden aynıdır: orada kısmi toplama yaparız, burada ise kısmi integrasyon.

Dönüşüm $s_0$'da yakınsasın ve şöyle olsun:
$$ \rho(t) = \int_t^\infty e^{-s_0 u} f(u) \, du . $$ {#eq:lopc-rest}
Bu fonksiyon süreklidir, $t \to \infty$ iken 0'a yakınsar ve hemen hemen her yerde $\rho' = -e^{-s_0 t} f(t)$'dir. $w = s - s_0$ ve $0 \le T < T'$ için şunu elde ederiz:
$$ \int_T^{T'} e^{-st} f(t) \, dt = e^{-wT} \rho(T) - e^{-wT'} \rho(T') - w \int_T^{T'} e^{-wt} \rho(t) \, dt . $$ {#eq:lopc-parts}
Burada kısmi integrasyona izin vardır, çünkü $\rho$ ve $e^{-wt}$ fonksiyonları $[T, T']$ üzerinde mutlak süreklidir, dolayısıyla çarpımları da öyledir (gerçek ve sanal kısım için @thm:ldiff-ftc). Formülde yalnızca $\rho$'nun değerleri vardır ve bunlar küçüktür. $f$ fonksiyonunun kendisi yok olmuştur.

$0 < \delta < \frac\pi2$ için $S_\delta$, $s_0$'dan ve $|\operatorname{Arg}(s - s_0)| \le \frac\pi2 - \delta$ olan bütün $s \ne s_0$ noktalarından oluşan kapalı sektör olsun. @fig:lopc-half-plane onu gösteriyor.

::: figure fig:lopc-half-plane {fig=n23-lopc-half-plane width=0.75}
@ex:lopc-abscissa örneğindeki gibi, yakınsaklık apsisi $\sigma_c = 0$ ve mutlak yakınsaklık apsisi $\sigma_a = 1$ olan bir fonksiyon için $s$ düzlemi. Dönüşüm açık ve koyu renkli yarı düzlemde yakınsar, koyu renklide mutlak yakınsar. $S_\delta$ sektörü bir $s_0$ yakınsaklık noktasından sağa doğru açılır. İki kenarı, $s_0$'dan geçen düşey doğruyla $\delta$ açısı yapar.
:::

::: theorem thm:lopc-abscissa (Yakınsaklık yarı düzlemi) {lean="none: Mathlib has no Laplace transform that converges only conditionally"}
$f$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun ve dönüşümü $s_0 \in \mathbb{C}$'de yakınsasın.

1. Dönüşüm $\operatorname{Re} s > \operatorname{Re} s_0$ olan her $s$'de yakınsar. Her $\delta \in (0, \frac\pi2)$ için yakınsaklık $S_\delta$'da düzgündür ve $F$, $S_\delta$ üzerinde süreklidir.
2. $F$, $\operatorname{Re} s > \operatorname{Re} s_0$ yarı düzleminde holomorftur ve orada
$$ F^{(n)}(s) = \int_0^\infty (-t)^n e^{-st} f(t) \, dt \qquad (n = 0, 1, 2, \dots) , $$ {#eq:lopc-derivative}
burada integral, @eq:lopc-transform içindeki gibi bir limittir.
:::

::: proof
*Düzgün yakınsaklık.* $r_T = \sup_{t \ge T} |\rho(t)|$ olsun. O zaman $T \to \infty$ iken $r_T \to 0$'dır. $w = s - s_0 \ne 0$ olan $s \in S_\delta$ için $\operatorname{Re} w \ge |w| \sin \delta > 0$'dır. @eq:lopc-parts içindeki son integral modülce en çok $r_T / \operatorname{Re} w$'dir. Demek ki
$$ \Big| \int_T^{T'} e^{-st} f(t) \, dt \Big| \le 2 r_T + \frac{|w|}{\operatorname{Re} w} \, r_T \le \Big( 2 + \frac{1}{\sin \delta} \Big) r_T . $$ {#eq:lopc-uniform}
$w = 0$ için de sınır geçerlidir. Sağ taraf $s$'ye ya da $T'$'ne bağlı değildir ve 0'a yakınsar. Cauchy ölçütü gereğince $[0, T]$ üzerindeki integraller $S_\delta$'da düzgün yakınsar. $\operatorname{Re} s > \operatorname{Re} s_0$ olan her nokta $S_\delta$'lardan birinde bulunur.

*$[0, T]$ üzerindeki integraller.* $F_T(s) = \int_0^T e^{-st} f(t) \, dt$ olsun. $e^{-st} = \sum_k \frac{(-t)^k}{k!} s^k$ serisi $0 \le t \le T$ için düzgün yakınsar, dolayısıyla her $s$ için $F_T(s) = \sum_k \frac{s^k}{k!} \int_0^T (-t)^k f(t) \, dt$'dir. Demek ki $F_T$ bir tam fonksiyondur. Kuvvet serisinin $n$ kez türevini alır ve üstel seriyi yeniden kullanırız: $F_T^{(n)}(s) = \int_0^T (-t)^n e^{-st} f(t) \, dt$. Özel olarak $F_T$ süreklidir, dolayısıyla $S_\delta$ üzerindeki düzgün limiti $F$ de süreklidir.

*Limit.* $\operatorname{Re} s > \operatorname{Re} s_0$ yarı düzleminin kompakt bir alt kümesi $S_\delta$'lardan birinin içindedir. Demek ki $T \to \infty$ iken $F_T \to F$ yerel düzgün yakınsaklığı vardır. Weierstrass teoremi (@thm:cif-weierstrass) gereğince $F$ holomorftur ve her $n$ için $F_T^{(n)}(s) \to F^{(n)}(s)$'dir. Bu, @eq:lopc-derivative eşitliğidir.
:::

$T = 0$ ve $T' \to \infty$ ile @eq:lopc-parts, $F$ için mutlak yakınsayan bir integral içeren bir formül olur. Onu şununla yazarız:
$$ \Phi(t) = \int_0^t e^{-s_0 u} f(u) \, du = \rho(0) - \rho(t) . $$ {#eq:lopc-phi}
$w \int_0^\infty e^{-wt} \rho(0) \, dt = \rho(0)$ olduğundan
$$ F(s) = (s - s_0) \int_0^\infty e^{-(s - s_0) t} \, \Phi(t) \, dt \qquad (\operatorname{Re} s > \operatorname{Re} s_0) . $$ {#eq:lopc-by-parts}
$\Phi$ fonksiyonu sürekli ve sınırlıdır. Demek ki kötü yakınsayan bir dönüşümün yerine çoğu kez sınırlı ve sürekli bir fonksiyonun dönüşümünü koyabiliriz.

::: remark rem:lopc-bounded (Sınırlı integraller yeter)
Yalnızca, dönüşümün yakınsaması gerekmeyen bir $s_0$ için @eq:lopc-phi içindeki $\Phi$'nin sınırlı olduğunu varsayalım. $-\rho$ yerine $\Phi$ ile kısmi integrasyon $\int_0^T e^{-st} f(t) \, dt = e^{-wT} \Phi(T) + w \int_0^T e^{-wt} \Phi(t) \, dt$ verir. $\operatorname{Re} w > 0$ için bu, $T \to \infty$ iken yakınsar. Demek ki dönüşüm $\operatorname{Re} s > \operatorname{Re} s_0$ için yakınsar ve @eq:lopc-by-parts geçerlidir.
:::

## İki apsis

$\sigma_c$, dönüşümün $s$'de yakınsadığı bütün $s$'ler için $\operatorname{Re} s$ sayılarının infimumu olsun; böyle bir $s$ yoksa $\sigma_c = \infty$'dur. Teorem gereğince dönüşüm $\operatorname{Re} s > \sigma_c$ için yakınsar ve $\operatorname{Re} s < \sigma_c$ için ıraksar. $\sigma_c \in [-\infty, \infty]$ sayısı **Laplace dönüşümünün yakınsaklık apsisi** (abscissa of convergence) adını taşır. $\operatorname{Re} s = \sigma_c$ doğrusu üzerinde, bir kuvvet serisinin yakınsaklık çemberi üzerinde olduğu gibi, her şey olabilir.

Mutlak yakınsaklık yalnızca $\operatorname{Re} s$'ye bağlıdır ve $s_0$'dan $\operatorname{Re} s \ge \operatorname{Re} s_0$ olan bütün $s$'lere geçer. *Mutlak yakınsaklık apsisi* $\sigma_a$, bu $s$'lerin gerçek kısımlarının infimumudur. Demek ki $\sigma_c \le \sigma_a$'dır. Bir kuvvet serisinde iki sayı eşit olurdu. Bir Laplace integralinde farklı olabilirler.

::: example ex:lopc-abscissa (İki yarı düzlem)
$f(t) = e^t \cos(e^t)$ olsun. Bu fonksiyon büyürken gittikçe daha hızlı salınır. $\sigma_c = 0$ ve $\sigma_a = 1$ olduğunu öne sürüyoruz.

$u = e^t$ değişken değiştirmesi şunu verir:
$$ \int_0^T e^{-st} f(t) \, dt = \int_1^{e^T} u^{-s} \cos u \, du . $$ {#eq:lopc-example-u}

*Mutlak yakınsaklık.* $\sigma = \operatorname{Re} s$ olsun. $\int_1^\infty u^{-\sigma} |\cos u| \, du$ integrali $\sigma > 1$ için sonludur. $\sigma = 1$ için $|\cos u| \ge \cos^2 u = \frac12 (1 + \cos 2u)$ eşitsizliğini kullanırız. $\frac{1}{2u}$'nun $[1, \infty)$ üzerindeki integrali sonsuzdur ve $\int_1^U \frac{\cos 2u}{u} \, du$ sınırlı kalır. Demek ki integral $\sigma = 1$ için sonsuzdur ve $\sigma_a = 1$'dir.

*Yakınsaklık.* Kısmi integrasyon yaparız:
$$ \int_1^U u^{-s} \cos u \, du = U^{-s} \sin U - \sin 1 + s \int_1^U u^{-s-1} \sin u \, du . $$ {#eq:lopc-example-parts}
$\sigma > 0$ için birinci terim 0'a yakınsar ve sağdaki integral mutlak yakınsar. Demek ki dönüşüm $\sigma > 0$ için yakınsar. Şimdi $s = iy$ olsun. İkinci bir kısmi integrasyon, sağdaki integralin $U \to \infty$ iken hâlâ yakınsadığını gösterir. Ama $U^{-iy} \sin U$'nun limiti yoktur: $U = k\pi$ için 0'dır ve $U = (k + \frac12) \pi$ için modülü 1'dir. Demek ki dönüşüm $\operatorname{Re} s = 0$ doğrusunun her noktasında ıraksar ve $\sigma_c = 0$'dır.

Yine de $F$'nin bu doğru üzerinde hiçbir tekilliği yoktur. @eq:lopc-example-parts eşitliğinin sağ tarafı $U = \infty$ ile $F(s) = -\sin 1 + s \int_1^\infty u^{-s-1} \sin u \, du$'dur. $\cos u$ yerine $\sin u$ ile @eq:lopc-example-u gereğince bu integral bir dönüşümdür ve $\sigma > -1$ için yakınsar. Demek ki $F$'nin $\operatorname{Re} s > -1$'e ve daha çok adımdan sonra $\mathbb{C}$'nin tamamına holomorf bir devamı vardır. Örneğin altı basamağa kadar $F(1) = \int_1^\infty \frac{\cos u}{u} \, du = -0.337404$'tür.
:::

::: pitfall pit:lopc-no-singularity (Yakınsaklık doğrusunda tekil bir nokta bulunması gerekmez)
Bir kuvvet serisinin yakınsaklık çemberi üzerinde her zaman toplamın tekil bir noktası vardır. Bir Laplace integrali için bu, @ex:lopc-abscissa örneğinin gösterdiği gibi yanlıştır. Demek ki $\sigma_c$'yi $F$'nin formülünden okuyamayız. Tekil bir noktanın gerçek kısmının en büyük değeri, $\sigma_c$ için yalnızca bir alt sınırdır.
:::

::: check chk:lopc-opening
1. $f(t) = e^{3t}$, $f(t) = e^{-t^2}$ ve $f(t) = e^{t^2}$ için $\sigma_c$ ve $\sigma_a$'yı bulun.
2. $f$'nin dönüşümü $s_0 = 2 + 5i$'de yakınsıyor. $3$, $2$, $1 + 5i$ noktalarından hangilerinde yakınsamak zorundadır?
3. $f(t) = \frac{\sin t}{t}$'nin dönüşümü 0'da yakınsar, ama mutlak yakınsamaz. Bu durumda $s_0 = 0$ için @eq:lopc-by-parts nedir ve $s \to 0+$ iken $F(s)$ hakkında ne söyler?
:::

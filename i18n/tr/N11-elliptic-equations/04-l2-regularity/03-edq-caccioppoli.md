---
title: "Caccioppoli eşitsizliği"
source: content/N11-elliptic-equations/04-l2-regularity/03-edq-caccioppoli.md
source_hash: "a7b7ef44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Enerjiyi büyüklük sınırlar

$\frac1k \sin(k x_1)$ fonksiyonunun büyüklüğü en çok $\frac1k$, gradyanının büyüklüğü ise $1$'dir. Genel olarak $u$'nun hiçbir sınırı $\nabla u$'nun bir sınırını vermez. Eliptik bir denklemin çözümleri için, daha küçük bir yuvarı kabul edersek, böyle bir sınır vardır.

::: proposition prop:edq-caccioppoli (Caccioppoli eşitsizliği)
$A$, $B_R = B_R(x_0)$ yuvarı üzerinde @eq:ewk-elliptic koşulunu sağlasın, $f \in L^2(B_R)$ olsun ve $u \in H^1(B_R)$, $B_R$'de $-\operatorname{div}(A \nabla u) = f$'nin bir zayıf çözümü olsun. O zaman $0 < \rho < R$ ve her $m \in \mathbb{R}$ sabiti için
$$ \int_{B_\rho} |\nabla u|^2 \, dx \le \frac{C}{(R - \rho)^2} \int_{B_R} |u - m|^2 \, dx + (R - \rho)^2 \int_{B_R} f^2 \, dx , \qquad C = \frac{16 a_1^2 + 1}{a_0^2} . $$ {#eq:edq-caccioppoli}
$f = 0$ ise sağdaki birinci integral yalnızca $B_R \setminus B_\rho$ üzerinden alınabilir.
:::

::: proof
$\zeta \in C_c^\infty(B_R)$ bir *kesme fonksiyonu* olsun: $B_\rho$ üzerinde $\zeta = 1$, $0 \le \zeta \le 1$ ve $|\nabla \zeta| \le \frac{2}{R - \rho}$ (@fig:edq-cutoff). $w = u - m$ koyun ve denklemi $v = \zeta^2 w \in H_0^1(B_R)$ ile test edin. $\nabla v = \zeta^2 \nabla u + 2 \zeta w \nabla \zeta$ olduğundan
$$ \int \zeta^2 A \nabla u \cdot \nabla u \, dx = -2 \int \zeta w \, A \nabla u \cdot \nabla \zeta \, dx + \int f \zeta^2 w \, dx . $$ {#eq:edq-tested}
Sol taraf en az $a_0 \int \zeta^2 |\nabla u|^2 \, dx$'tir. Sağdaki birinci terimde $s = \zeta |\nabla u|$ ve $t = a_1 |w| \, |\nabla \zeta|$ ile $2st \le \frac{a_0}{2} s^2 + \frac{2}{a_0} t^2$ kullanırız. $s^2$'li parça sol tarafa geçer. $\frac{2}{a_0}$ ile çarpar ve şunu elde ederiz:
$$ \int \zeta^2 |\nabla u|^2 \, dx \le \frac{4 a_1^2}{a_0^2} \int w^2 |\nabla \zeta|^2 \, dx + \frac{2}{a_0} \int |f| \, \zeta^2 |w| \, dx . $$
$\zeta$'nın gradyanı $B_R \setminus B_\rho$ dışında $0$'dır ve $|\nabla \zeta|^2 \le \frac{4}{(R - \rho)^2}$'dir. Son terim için $\frac{2}{a_0} |f| |w| \le (R - \rho)^2 f^2 + \frac{w^2}{a_0^2 (R - \rho)^2}$ kullanın.
:::

Bu, **Caccioppoli eşitsizliği**dir (Caccioppoli's inequality). Poincaré eşitsizliğinin tersine çevrilmişidir: orada gradyan fonksiyonu sınırlar, burada fonksiyon gradyanı sınırlar. $A$'nın hiçbir pürüzsüzlüğünü gerektirmez ve Bölüm 9, De Giorgi teoremini onun üzerine kurar.

::: figure fig:edq-cutoff {fig=n11-edq-cutoff width=0.95}
İki yuvar arasındaki kesme fonksiyonu. (a) $B_\rho$'da $\zeta = 1$, $B_R$ dışında $\zeta = 0$'dır ve $\nabla \zeta \ne 0$ olan biricik yer gölgeli halkadır. (b) Merkezden geçen bir kesit. Pürüzsüz bir fonksiyon $R - \rho$ genişliğinde $1$'den $0$'a iner ve eğimi en çok $\frac{2}{R - \rho}$'dur.
:::

::: example ex:edq-harmonic-waves (Hızlı dalgalar büyümek zorundadır)
$k > 0$ için $u = e^{k x_2} \sin(k x_1)$ fonksiyonu $\mathbb{R}^2$'de harmoniktir. İstediğimiz kadar hızlı salınır. $B_r$ ve $B_{2r}$ için eşitsizlik şunu verir:
$$ \int_{B_r} |\nabla u|^2 \, dx \le \frac{17}{r^2} \int_{B_{2r}} u^2 \, dx , $$
ve burada $|\nabla u|^2 = k^2 e^{2k x_2}$'dir. Büyük $k$ için sol taraf, sağ tarafta bulunmayan $k^2$ çarpanını içerir. Çelişki yoktur, çünkü $u$, küçük yuvarın tepesinden büyük yuvarın tepesine giderken $e^{kr}$ katına çıkar. Bir harmonik fonksiyon hem hızlı salınıp hem aynı büyüklükte kalamaz.
:::

::: example ex:edq-compactness (Çözümlerin limitleri)
$u_j$'ler, $\lVert u_j \rVert \le 1$ ile, $U$'da $-\operatorname{div}(A \nabla u_j) = 0$'ın zayıf çözümleri olsun ve $\bar B_{2r} \subset U$ olsun. @eq:edq-caccioppoli gereğince $u_j$'ler $H^1(B_r)$'de sınırlıdır. Demek ki @thm:esm-rellich-kondrachov ve @thm:wtop-reflexive-ball gereğince bir alt dizi $L^2(B_r)$'de ve zayıf olarak $H^1(B_r)$'de yakınsar. Limit yine $B_r$'de bir zayıf çözümdür. Harmonik fonksiyonlar için bu, N9'un ortalama değer özelliğinden elde ettiği kompaktlıktır.
:::

::: pitfall pit:edq-same-ball (İki tarafta aynı yuvar)
$(R - \rho)^{-2}$ çarpanı gereklidir. Birim disk üzerinde $u_k = r^k \cos k\theta$ harmonik fonksiyonları $\int u_k^2 \, dx = \frac{\pi}{2k + 2}$ ve $\int |\nabla u_k|^2 \, dx = \pi k$ eşitliklerini sağlar. $2k(k + 1)$ oranı sınırlı değildir. Sınırın yakınında, $u$ bir sınır koşulu sağlamadıkça, $u$'nun büyüklüğü enerjiyi denetlemez.
:::

::: check chk:edq-caccioppoli
1. $v = \zeta^2 (u - m)$ neden izin verilen bir test fonksiyonudur ve $v = u - m$'ye neden izin yoktur?
2. @eq:edq-caccioppoli eşitsizliğinin sağ tarafını en küçük yapan $m$ sabiti hangisidir?
3. “Dikkat” kutusundaki $|\nabla u_k|^2$'nin integralini kısmi integrasyonla kontrol edin.
:::

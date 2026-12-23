---
title: "Kesim noktaları kümesi"
source: content/G8-riemannian-geometry/07-second-variation/05-svar-cut.md
source_hash: "63474e86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $M$ tam ve bağlantılıdır ve $p \in M$'dir. Bir $\xi \in T_pM$ birim vektörü için $\gamma_\xi(t) = \exp_p(t\xi)$ olsun ve $S_p$, $T_pM$'nin birim küresi olsun. $\gamma_\xi$'nin, yalnızca yakındaki eğriler arasında değil, bütün eğriler arasında nereye kadar en kısa olduğunu soruyoruz.

## Kesim noktaları

$\gamma_\xi$, $p$'den $\gamma_\xi(t)$'ye en kısaysa, daha önceki her noktaya kadar da en kısadır. @thm:rgeo-locally-shortest gereğince küçük $t$ için en kısadır.

::: definition def:svar-cut-point (Kesim noktası ve kesim noktaları kümesi)
$\xi$ yönündeki *kesim uzaklığı* şudur:
$$ c(\xi) = \sup \{t > 0 : d(p, \gamma_\xi(t)) = t\} \in (0, \infty] . $$ {#eq:svar-cut-distance}
$c(\xi) < \infty$ ise $\gamma_\xi(c(\xi))$ noktasına, $\gamma_\xi$ için, **jeodezik boyunca kesim noktası** (cut point along a geodesic) denir. $p$'nin bütün kesim noktalarının $\operatorname{Cut}(p)$ kümesine $p$'nin **kesim noktaları kümesi** (cut locus) denir.
:::

Süreklilik gereğince $d(p, \gamma_\xi(c(\xi))) = c(\xi)$'dir. Demek ki jeodezik kesim noktasına kadar hâlâ en kısadır, ondan sonra değildir.

::: theorem thm:svar-cut-characterization (Kesim noktaları)
$\xi \in S_p$, $\gamma = \gamma_\xi$ ve $0 < t_0 < \infty$ olsun.

1. $t_0 = c(\xi)$ ise ya $\gamma(t_0)$, $\gamma$ boyunca $p$'ye eşleniktir ya da $p$'den $\gamma(t_0)$'a, $\gamma$'dan farklı ikinci bir en kısa jeodezik vardır. İkisi birden de geçerli olabilir.
2. $\gamma(t_0)$, $\gamma$ boyunca $p$'ye eşlenikse ya da $p$'den $\gamma(t_0)$'a, uzunluğu $t_0$ olan ve $\gamma$'dan farklı bir jeodezik varsa $c(\xi) \le t_0$'dır.
:::

::: proof
1. $t_k > t_0$ ile $t_k \to t_0$ olsun ve $r_k = d(p, \gamma(t_k)) < t_k$ olsun. @thm:hori-hopf-rinow gereğince $\exp_p(r_k \xi_k) = \gamma(t_k)$ olan $\xi_k \in S_p$ vardır. $\xi_k \to \zeta$ olan bir alt diziye geçin. $r_k \to d(p, \gamma(t_0)) = t_0$ olduğundan $\exp_p(t_0 \zeta) = \gamma(t_0)$ elde ederiz. $\zeta \ne \xi$ ise $\gamma_\zeta$ ikinci bir en kısa jeodeziktir. $\zeta = \xi$ ise $r_k \xi_k$ ve $t_k \xi$'nin ikisi de $t_0 \xi$'ye gider. $\exp_p$ altındaki görüntüleri aynıdır ve $r_k < t_k$ olduğundan farklıdırlar. Demek ki $\exp_p$, $t_0 \xi$'nin yakınında birebir değildir. @thm:bder-inverse-function gereğince oradaki türevi tersinir değildir ve @thm:jac-conjugate-critical gereğince $\gamma(t_0)$, $p$'ye eşleniktir.

2. $\gamma(t_0)$ eşlenikse, @thm:svar-jacobi gereğince $\gamma$ hiçbir $t > t_0$'a kadar en kısa değildir. Şimdi $\sigma \ne \gamma$, $p$'den $\gamma(t_0)$'a uzunluğu $t_0$ olan bir jeodezik olsun. $t > t_0$ için $\sigma$ boyunca, sonra $\gamma$ boyunca $\gamma(t)$'ye gidin. Bu eğrinin uzunluğu $t$'dir ve $\gamma(t_0)$'da bir köşesi vardır, çünkü ortak bir hız vektörü olan iki jeodezik eşittir. @cor:rgeo-shortest-is-geodesic gereğince en kısa değildir. Dolayısıyla $d(p, \gamma(t)) < t$'dir.
:::

Demek ki $c(\xi)$, iki olaydan birinin ilk gerçekleştiği andır. İlk eşlenik noktaya uzaklıktan büyük değildir. $K \le 0$ ise yalnızca ikinci olay gerçekleşebilir (@prop:jac-nonpositive). Bağıntı simetriktir: $q$, $p$'nin bir kesim noktasıysa $p$ de $q$'nun bir kesim noktasıdır (@exr:svar-cut-symmetric).

::: example ex:svar-cut-examples (Dört kesim noktaları kümesi)
*$S^n$ küresi, $n \ge 2$.* Burada $c = \pi$ ve $\operatorname{Cut}(p) = \{-p\}$'dir. Orada iki olay da gerçekleşir.

*$\mathbb{R}^2/\mathbb{Z}^2$ kare simidi.* $0$'dan uzaklık $d(0, [x]) = \min_{m \in \mathbb{Z}^2} |x - m|$'dir. Demek ki $\gamma_\xi$, $t\xi$ başka bir kafes noktasına daha yakın olmadığı sürece en kısadır; bu, $t \max(|\xi_1|, |\xi_2|) \le \frac12$ demektir. Kesim noktaları kümesi, $[-\frac12, \frac12]^2$ karesinin sınırının görüntüsüdür ve tek bir ortak noktası olan iki çemberden oluşur (@fig:svar-cut-torus). Ortak $(\frac12, \frac12)$ noktası dört en kısa jeodeziğin, öbür her nokta ise iki en kısa jeodeziğin ucudur. Eşlenik nokta yoktur.

*Karmaşık projektif uzay.* $\mathbb{C}P^n$'de @eq:rgeo-cpn içindeki jeodezikler için $d([z], \gamma(t)) = \arccos|\cos t|$'dir ve bu, ancak ve ancak $t \le \frac{\pi}{2}$ ise $t$'dir (@ex:rgeo-cpn). Demek ki her yönde $c = \frac{\pi}{2}$'dir. Kesim noktaları kümesi, $\langle z, w \rangle_{\mathbb{C}} = 0$ olan bütün $[w]$'lerin kümesidir ve bu bir $\mathbb{C}P^{n-1}$'dir. Onun her $[w]$ noktasına, yönleri $e^{is} w$ olan ve bir çember oluşturan en kısa jeodezikler götürür. Noktalar aynı zamanda eşleniktir (@ex:jac-cpn).

*@sec:svar-sharp kısmındaki paraboloit.* En alçak noktasının kesim noktaları kümesi boştur, çünkü meridyenler bütün zamanlar için en kısadır.
:::

::: figure fig:svar-cut-torus {fig=g8-svar-cut-torus width=0.95}
(a) Simidin $p = 0$ çevresindeki kare hücresi. Kesim noktaları kümesi hücrenin sınırıdır; orada karşılıklı kenarlar yapıştırılmıştır. $a$ noktasına iki, $q$ köşesine dört en kısa jeodezik götürür. (b) Yönün fonksiyonu olarak kesim uzaklığı. Eksenler üzerindeki $\frac12$'den köşegenler üzerindeki $\frac{1}{\sqrt2} = 0.707$'ye gider.
:::

## Kesim bölgesi

::: lemma lem:svar-cut-continuous (Kesim uzaklığı süreklidir)
$c \colon S_p \to (0, \infty]$ fonksiyonu süreklidir.
:::

::: proof
$\xi_k \to \xi$ olsun. $c(\xi_k)$'nin bir $T \in [0, \infty]$ limiti olan alt dizilere bakmak yeter. @thm:rgeo-locally-shortest gereğince $T \ge \operatorname{inj}(p) > 0$'dır.

*$T \le c(\xi)$.* Her sonlu $t < T$ için, büyük $k$'lerde $d(p, \exp_p(t\xi_k)) = t$'dir. Limitte $d(p, \exp_p(t\xi)) = t$'dir. Dolayısıyla $c(\xi) \ge t$'dir.

*$T \ge c(\xi)$.* $T < c(\xi)$ olduğunu varsayalım ve $t_k = c(\xi_k) \to T$ olsun. @thm:svar-cut-characterization gereğince, iki özellikten birini taşıyan bir alt diziye geçebiliriz. Ya $\exp_p$'nin $t_k \xi_k$'lerdeki türevlerinin hiçbiri tersinir değildir. O zaman $T\xi$'deki türev tersinir değildir ve teorem gereğince $c(\xi) \le T$'dir. Ya da $S_p$'de $\exp_p(t_k \zeta_k) = \exp_p(t_k \xi_k)$ olan $\zeta_k \ne \xi_k$ vardır. $\zeta_k \to \zeta$ olduğunu varsayabiliriz. $\zeta \ne \xi$ ise $\gamma_\zeta$ ve $\gamma_\xi$, $T$ uzunluğundan sonra karşılaşır ve $c(\xi) \le T$'dir. $\zeta = \xi$ ise $\exp_p$, $T\xi$'nin yakınında birebir değildir, dolayısıyla oradaki türevi tersinir değildir ve yine $c(\xi) \le T$'dir. Her durum bir çelişkidir.
:::

::: theorem thm:svar-cut-domain (Kesim bölgesi)
$M$ tam ve bağlantılı, $p \in M$ ve $\Omega_p = \{t\xi : \xi \in S_p, \; 0 \le t < c(\xi)\} \subseteq T_pM$ olsun.

1. $\Omega_p$ açıktır ve $0$ çevresinde yıldız biçimlidir ve $\exp_p$, $\Omega_p$'den $M \setminus \operatorname{Cut}(p)$ üzerine bir difeomorfizmadır. Demek ki $M \setminus \operatorname{Cut}(p)$, $\mathbb{R}^n$'ye difeomorftur.
2. $\operatorname{Cut}(p)$ kapalıdır ve ölçüsü $0$'dır.
3. $M$ ancak ve ancak bütün $\xi$'ler için $c(\xi) < \infty$ ise kompakttır. O zaman $\bar\Omega_p$ kapanışı kapalı bir yuvara homeomorftur. $\exp_p$ dönüşümü $\bar\Omega_p$'yi $M$ üzerine ve sınırını $\operatorname{Cut}(p)$ üzerine götürür.
:::

::: proof
1. @lem:svar-cut-continuous gereğince $\Omega_p$ açıktır. Tanım gereğince yıldız biçimlidir.

*Örten.* $q \in M$ ve $r = d(p, q)$ olsun. @thm:hori-hopf-rinow gereğince bir $\xi \in S_p$ için $q = \exp_p(r\xi)$ ve $r \le c(\xi)$'dir. $r < c(\xi)$ ise $q \in \exp_p(\Omega_p)$'dir. $r = c(\xi)$ ise $q \in \operatorname{Cut}(p)$'dir.

*Birebir ve kesim noktaları kümesinden ayrık.* $t\xi \in \Omega_p$ olsun ve $s \le c(\zeta)$ ile $\exp_p(t\xi) = \exp_p(s\zeta)$ olsun. İki jeodezik de en kısadır, dolayısıyla $s = t$'dir. $t > 0$ ve $\zeta \ne \xi$ ise @thm:svar-cut-characterization teoreminin 2\. maddesi gereğince $c(\xi) \le t$'dir; bu yanlıştır. Dolayısıyla $s\zeta = t\xi$'dir. Özel olarak $s < c(\zeta)$'dır ve nokta $\operatorname{Cut}(p)$'de değildir.

*Yerel difeomorfizma.* $0 < t < c(\xi)$ için, aynı teorem gereğince $\gamma_\xi(t)$ noktası $p$'ye eşlenik değildir. Dolayısıyla $d\exp_p$, $\Omega_p$ üzerinde tersinirdir. Son iddia @lem:rgeo-star-shaped lemmasıdır.

2. 1 gereğince $\operatorname{Cut}(p)$'nin tümleyeni açıktır. $T_pM$'nin kutupsal koordinatlarında $\{c(\xi)\xi : c(\xi) < \infty\}$ kümesi, $S_p$'nin açık bir alt kümesi üzerindeki sürekli bir fonksiyonun grafiğidir, dolayısıyla ölçüsü $0$'dır. Aynı boyutlu uzaylar arasındaki pürüzsüz $\exp_p$ dönüşümü onu ölçüsü $0$ olan bir kümeye götürür.

3. $M$ kompakt ise $c \le \operatorname{diam} M$'dir. Tersine, $c$ sonlu olsun. Kompakt $S_p$ üzerinde süreklidir, dolayısıyla bir $\rho$ maksimumu vardır. 1 gereğince $\rho$ yarıçaplı kompakt yuvar $M$ üzerine gider. $t\xi \mapsto \frac{t}{c(\xi)} \xi$ dönüşümü, $\bar\Omega_p = \{t\xi : t \le c(\xi)\}$'den kapalı birim yuvara bir homeomorfizmadır. Gerisi 1 ve $\operatorname{Cut}(p)$'nin tanımıdır.
:::

Demek ki kompakt bir manifold, sınır küresinin noktaları birbirine yapıştırılmış kapalı bir yuvardır ve $M$'nin bütün topolojisi bu yapıştırmadadır. Simit için yuvar, karedir. $\operatorname{Cut}(p)$'nin ölçüsü $0$ olduğundan $M$ üzerindeki bir integral, @def:jac-density içindeki yoğunlukla $\Omega_p$ üzerindeki bir integraldir. Teorem injektiflik yarıçapını da verir: $\operatorname{Cut}(p) \ne \emptyset$ ise $\operatorname{inj}(p) = \min_\xi c(\xi) = d(p, \operatorname{Cut}(p))$'dir. Bir $B_\rho(0) \subseteq \Omega_p$ yuvarı üzerinde $\exp_p$ dönüşümü, görüntüsü üzerine bir difeomorfizmadır. Tersine, $B_\rho(0)$ üzerinde böyleyse @thm:rgeo-locally-shortest gereğince $c \ge \rho$'dur.

## En yakın kesim noktası

::: lemma lem:svar-klingenberg (Klingenberg)
$q \in \operatorname{Cut}(p)$ ve $d(p, q) = d(p, \operatorname{Cut}(p)) = \ell$ olsun ve $q$'nun, $p$'den $q$'ya hiçbir en kısa jeodezik boyunca $p$'ye eşlenik olmadığını varsayalım. O zaman $p$'den $q$'ya tam olarak iki $\gamma_1, \gamma_2 \colon [0, \ell] \to M$ birim hızlı en kısa jeodeziği vardır ve $\gamma_1'(\ell) = -\gamma_2'(\ell)$'dir.
:::

::: proof
*Plan: iki en kısa jeodezik karşı karşıya buluşmuyorsa $q$'yu, ikisi de kısalacak biçimde hareket ettirebiliriz. O zaman fazla yakın olan bir noktaya iki jeodezik vardır.*

@thm:svar-cut-characterization gereğince en az iki tane vardır. $\gamma_i = \gamma_{\xi_i}$ bunların farklı ikisi olsun ve $\gamma_1'(\ell) \ne -\gamma_2'(\ell)$ olduğunu varsayalım. $u = -\gamma_1'(\ell) - \gamma_2'(\ell) \in T_qM$ olsun. O zaman $i = 1, 2$ için $\langle u, \gamma_i'(\ell) \rangle = -1 - \langle \gamma_1'(\ell), \gamma_2'(\ell) \rangle < 0$'dır. $q$, $\gamma_i$ boyunca eşlenik olmadığından $\exp_p$ dönüşümü, $\ell\xi_i$'nin bir $U_i$ komşuluğundan $q$'nun bir komşuluğu üzerine bir difeomorfizmadır. $U_1$ ve $U_2$'yi ayrık alın. Küçük $s \ge 0$ için $q(s) = \exp_q(su)$ olsun ve $\sigma_i(s) \in U_i$, $\exp_p \sigma_i(s) = q(s)$ olan vektör olsun. Gauss lemması gereğince $|\sigma_i(s)|$'nin $s = 0$'daki türevi $\langle \sigma_i'(0), \xi_i \rangle = \langle u, \gamma_i'(\ell) \rangle < 0$'dır. Demek ki küçük $s > 0$ için $\sigma_1(s) \ne \sigma_2(s)$ vektörlerinin ikisi de $\ell$'den kısadır ve görüntüleri aynıdır. Ama $\exp_p$, $B_\ell(0) \subseteq \Omega_p$ üzerinde birebirdir. Bu bir çelişkidir. Demek ki $p$'den $q$'ya herhangi iki en kısa jeodeziğin $q$'daki hız vektörleri zıttır ve yalnızca iki tane vardır.
:::

$\gamma_1$ boyunca $p$'den $q$'ya gidin ve $\gamma_2$ boyunca dönün. Bu, uzunluğu $2\ell$ olan ve $q$'da köşesi olmayan bir jeodezik ilmektir. $p$'de bir köşesi olabilir. $\ell = \operatorname{inj}(M)$ ise köşe yoktur: o zaman $p \in \operatorname{Cut}(q)$'nun $q$'ya uzaklığı $\ell \le \operatorname{inj}(q)$'dur, dolayısıyla $p$, $q$'nun bir en yakın kesim noktasıdır ve lemma $p$ ile $q$'nun yerleri değiştirilerek uygulanır (@exr:jac-conjugate-symmetric). Öyleyse $\operatorname{inj}(p) = \operatorname{inj}(M)$ olsun ve $q$, $p$'nin bir en yakın kesim noktası olsun. O zaman ya $q$, bir en kısa jeodezik boyunca $p$'ye eşleniktir ya da $p$ ve $q$, uzunluğu $2\operatorname{inj}(M)$ olan bir kapalı jeodeziğin karşılıklı noktalarıdır. Bölüm 9 bunu kullanır.

::: check chk:svar-cut
1. $\mathbb{R}^n$'de ve $\mathbb{H}^n$'de $c(\xi)$ ve $\operatorname{Cut}(p)$ nedir?
2. $\mathbb{R}^2/\mathbb{Z}^2$ simidi üzerinde $q = (\frac12, 0)$ olsun. @lem:svar-klingenberg hangi iki jeodeziği verir ve bunlar hangi ilmeği oluşturur?
3. Klingenberg lemması $S^n$'ye ve $\mathbb{C}P^n$'ye neden uygulanmaz?
:::

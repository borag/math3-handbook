---
title: "İnjektiflik yarıçapı ve eğrilik"
source: content/G8-riemannian-geometry/09-comparison-theorems/06-rtop-klingenberg.md
source_hash: "7f62e7da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $K \le 1$ üst sınırı, $\pi$ uzaklığından önce eşlenik noktaları önler. Kısa kapalı jeodezikleri önlemez: ince bir düz simit için $K = 0$'dır ve injektiflik yarıçapı küçüktür. Boyut çift sayı ise pozitif eğrilik bunları dışlar.

## İnjektiflik yarıçapına ulaşılır

::: lemma lem:rtop-attained (En yakın kesim noktası)
$M$ kompakt ve bağlantılı olsun. $d(p, q) = \operatorname{inj}(p) = \operatorname{inj}(M)$ olan $p$ ve $q \in \operatorname{Cut}(p)$ noktaları vardır.
:::

::: proof
$i_0 = \operatorname{inj}(M)$ olsun; bu pozitif ve sonludur (@prop:rgeo-injectivity-compact). $\operatorname{inj}(p_j) \to i_0$ olan $p_j$ noktalarını ve $p_j$'de kesim uzaklığı $t_j = \operatorname{inj}(p_j)$ olan $\xi_j$ birim vektörlerini seçin (@thm:svar-cut-domain, @lem:svar-cut-continuous). $p_j \to p$ ve $\xi_j \to \xi$ olan bir alt diziye geçin. $c(\xi) \le i_0$ olduğunu gösteriyoruz. O zaman $i_0 \le \operatorname{inj}(p) \le c(\xi) \le i_0$'dır ve $q = \exp_p(i_0 \xi)$ aranan noktadır.

@thm:svar-cut-characterization gereğince, iki özellikten birini taşıyan bir alt diziye geçebiliriz. Ya hiçbir $j$ için $d\exp_{p_j}$, $t_j \xi_j$'de tersinir değildir. O zaman $d\exp_p$, $i_0 \xi$'de tersinir değildir ve $c(\xi) \le i_0$'dır. Ya da $p_j$'de $\exp_{p_j}(t_j \zeta_j) = \exp_{p_j}(t_j \xi_j)$ olan $\zeta_j \ne \xi_j$ birim vektörleri vardır. $\zeta_j \to \zeta$ olduğunu varsayabiliriz. $\zeta \ne \xi$ ise $p$'den $\exp_p(i_0\xi)$'ye uzunluğu $i_0$ olan iki jeodezik gider ve $c(\xi) \le i_0$'dır. $\zeta = \xi$ ise $TM$'den $M \times M$'ye giden $F(x, v) = (x, \exp_x v)$ dönüşümü $(p, i_0 \xi)$'nin yakınında birebir değildir. Dolayısıyla oradaki türevi tersinir değildir (@thm:bder-inverse-function). Yerel koordinatlarda bu türevin matrisinin köşegeninde $1$ ve $d(\exp_p)_{i_0 \xi}$ blokları, köşegenin üstünde ise $0$ vardır. Demek ki $d(\exp_p)_{i_0 \xi}$ tersinir değildir ve yine $c(\xi) \le i_0$'dır.
:::

## Boyutun çift sayı olması

::: theorem thm:rtop-klingenberg (Klingenberg)
$M$, boyutu çift sayı olan, $0 < K \le 1$ olan, kompakt, bağlantılı ve yönlendirilmiş bir Riemann manifoldu olsun. O zaman $\operatorname{inj}(M) \ge \pi$'dir.
:::

$0 < K \le b$ ise metriği $b$ ile çarpın. Sonuç $\operatorname{inj}(M) \ge \pi/\sqrt{b}$'dir.

::: proof
*Plan: iddia yanlışsa, bir kapalı jeodeziğin karşılıklı noktaları arasında yalnızca iki en kısa jeodezik vardır. Onun yakınındaki daha kısa ilmekler bir üçüncüsünü üretir.*

*Bir kapalı jeodezik.* $i_0 = \operatorname{inj}(M) < \pi$ olduğunu varsayalım ve $p$ ile $q$, @lem:rtop-attained içindeki gibi olsun. @cor:rtop-conjugate-distance gereğince, uzunluğu $i_0$ olan bir jeodezik boyunca hiçbir nokta bir başkasına eşlenik değildir. Dolayısıyla @lem:svar-klingenberg gereğince $p$'den $q$'ya tam olarak iki en kısa jeodezik vardır ve $q$'daki hız vektörleri zıttır. $p \in \operatorname{Cut}(q)$ ve $d(p, q) = i_0 \le \operatorname{inj}(q)$ olduğundan lemma, $p$ ile $q$'nun yerleri değiştirildiğinde de geçerlidir. Demek ki iki jeodezik, $c(0) = p$ ve $c(i_0) = q$ olan birim hızlı bir $c \colon [0, 2i_0] \to M$ kapalı jeodeziği oluşturur.

*Daha kısa ilmekler.* $P$, $c$'nin çevresinde paralel taşıma ve $Q$, onun $c'(0)^\perp$'ye kısıtlaması olsun. $M$ yönlendirilmiş olduğundan $\det Q = \det P = 1$'dir. $n - 1$ boyutu tek sayıdır, dolayısıyla @thm:svar-synge ispatındaki gibi $1$, $Q$'nun bir özdeğeridir. Demek ki $c$ boyunca kapanan paralel bir $E \perp c'$ birim alanı vardır. $c_s(t) = \exp(sE(t))$ olsun. @lem:svar-synge gereğince küçük $s > 0$ için $L(c_s) < 2i_0$'dır (@fig:rtop-klingenberg).

*En uzak nokta.* $x_s = c_s(0)$ olsun ve $y_s = c_s(t_s)$, $c_s$'nin $x_s$'ye en büyük $r_s$ uzaklığındaki bir noktası olsun. İlmeğin $x_s$'den $y_s$'ye iki parçası vardır, dolayısıyla $0 < r_s \le \frac12 L(c_s) < i_0 \le \operatorname{inj}(x_s)$'dir. Böylece $x_s$'den $y_s$'ye yalnız bir $\sigma_s$ birim hızlı en kısa jeodeziği vardır ve $d(x_s, \cdot)$, $y_s$'nin yakınında pürüzsüzdür ve oradaki gradyanı $\sigma_s'(r_s)$'dir. $c_s$'ye kısıtlamasının $t_s$'de bir maksimumu vardır ve $0 < t_s < 2i_0$'dır. Dolayısıyla $\sigma_s'(r_s) \perp c_s'(t_s)$'dir.

*Limit.* $t_s \to t_*$ olan ve $\sigma_s'(0)$ vektörlerinin bir $\xi \in T_pM$ birim vektörüne yakınsadığı bir dizi boyunca $s \to 0$ olsun. $t \mapsto d(x_s, c_s(t))$ fonksiyonları $d(p, c(t)) = \min(t, 2i_0 - t)$'ye düzgün yakınsar. Demek ki $t_*$ bu fonksiyonun maksimumudur, yani $t_* = i_0$'dır ve $r_s \to i_0$'dır. Bu nedenle $0 \le t \le i_0$ için $\sigma(t) = \exp_p(t\xi)$, $p$'den $q$'ya, uzunluğu $i_0 = d(p, q)$ olan bir jeodeziktir ve $\sigma'(i_0) \perp c'(i_0)$'dır. Ama $p$'den $q$'ya giden iki en kısa jeodeziğin $q$'daki hız vektörleri $\pm c'(i_0)$'dır. Demek ki $\sigma$ bir üçüncüsüdür; bu bir çelişkidir.
:::

::: figure fig:rtop-klingenberg {fig=g8-rtop-klingenberg width=1.0}
Yarı eksenleri $1$, $1$, $0.6$ olan sferoit üzerinde en uzak noktalar. (a) $c$ ekvatoru ve $s = 0.2$, $0.4$ ve $0.6$ için $c_s$ ilmekleri. $x_s$'den ilmeğin en uzak $y_s$ noktasına giden en kısa jeodezik ilmekle bir dik açıyla karşılaşır. (b) Yüzeyde $x_s$'den $c_s(t)$'ye uzaklık. En yüksek eğri $s = 0$, en alçak eğri $s = 0.6$ içindir. Her birinin maksimumu $t = \pi$'dedir. $s \to 0$ için jeodezikler, uzunluğu $2.5527$ olan bir yarım meridyene gider. Demek ki ekvatorun $\pi$ uzunluğundaki yarıları en kısa değildir.
:::

::: example ex:rtop-injectivity (Varsayımlar)
*Sınır keskindir.* $S^n$ üzerinde $\operatorname{inj} = \pi$'dir. $\mathbb{C}P^n$'nin $1 \le K \le 4$ olan metriği için $\operatorname{inj} = \frac{\pi}{2}$'dir (@ex:rgeo-cpn). $4$ ile çarpıldığında bu metrik için $\frac14 \le K \le 1$ ve $\operatorname{inj} = \pi$'dir.

*Yönlendirilebilirlik.* $K = 1$ olan $\mathbb{R}P^2$ düzlemi için $\operatorname{inj} = \frac{\pi}{2}$'dir. Uzunluğu $\pi$ olan kapalı jeodeziği yönü ters çevirir, dolayısıyla $Q = -1$'dir ve hiçbir paralel normal alan kapanmaz.

*Boyutun çift sayı olması.* $(z, w) \mapsto (e^{2\pi i/m} z, e^{2\pi i/m} w)$ ile üretilen $m$ mertebeli grup $S^3$ üzerinde etki eder. Bölüm uzayı için $K = 1$'dir, bölüm uzayı yönlendirilebilirdir ve uzunluğu $\frac{2\pi}{m}$ olan kapalı jeodezikleri vardır. Demek ki injektiflik yarıçapı en çok $\frac{\pi}{m}$'dir.
:::

## Boyutun tek sayı olması

Boyut tek sayı ise $M$'nin basit bağlantılı olduğunu varsaymamız gerekir ve bu bile yetmez. Berger, her $\varepsilon \in (0, 1]$ için, $S^3$ üzerinde $\varepsilon^2 \le K \le 4 - 3\varepsilon^2$ olan ve uzunluğu $2\pi\varepsilon$ olan kapalı jeodezikleri bulunan metrikler buldu [@abreschmeyer1997, Kısım 1]. $\varepsilon \to 0$ iken injektiflik yarıçapı $0$'a gider, oysa $0 < K \le 4$'tür. $K$ için bir alt sınır yardım eder. Klingenberg aşağıdakini başka yöntemlerle ispatladı [@klingenberg1961]. *$M$, $\frac14 < K \le 1$ olan kompakt ve basit bağlantılı bir Riemann manifoldu olsun. O zaman $\operatorname{inj}(M) \ge \pi$'dir.* Bu ifadeyi ispatsız ve yalnızca tek sayı olan $n$ için kullanıyoruz. [@abreschmeyer1997, Teorem 1.6] derlemesi onu ifade eder ve ispatı betimler.

::: check chk:rtop-klingenberg
1. $M$, $0 < K \le 4$ olan kompakt, bağlantılı ve yönlendirilmiş bir yüzey olsun. İnjektiflik yarıçapı ve çapı için birer alt sınır bulun.
2. @thm:rtop-klingenberg ispatı $K > 0$'ı nerede, $K \le 1$'i nerede kullanır?
3. Üçüncü jeodezik neden yine $c$'nin bir yarısı olamaz?
:::

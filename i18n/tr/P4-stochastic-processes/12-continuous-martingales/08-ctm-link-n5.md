---
title: "Bağlantı: N5'te Brown yolları boyunca harmonik fonksiyonlar"
source: content/P4-stochastic-processes/12-continuous-martingales/08-ctm-link-n5.md
source_hash: "4d8d2f53"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Brown hareketini N5'in harmonik fonksiyonlarıyla karşılaştırır. Sonraki hiçbir şey buna bağlı değildir.

## Brown hareketiyle Dirichlet problemi {#sec:ctm-kakutani-link link=N5}

$U$ düzlemde sınırlı bir bölge olsun ve $f$, $\partial U$ üzerinde sürekli olsun. Dirichlet problemi, $\bar U$ üzerinde sürekli, $U$ üzerinde harmonik ve $\partial U$ üzerinde $f$'ye eşit olan bir fonksiyon ister (@def:harm-dirichlet-problem). $\tau = \inf\{t \ge 0 : B_t \notin U\}$ olsun. 1944'te Shizuo Kakutani problemi şu fonksiyona bağladı:
$$ u(z) = \mathbb{E}_z[f(B_\tau)] , \qquad z \in U , $$ {#eq:ctm-kakutani}
yani $f$'nin, yolun $U$'dan çıktığı noktadaki ortalamasına [@kakutani1944]. $U$ bir diskin içinde kaldığından @ex:ctm-ball gereğince $\mathbb{E}_z[\tau] < \infty$'dur.

*Bir çözüm $u$ olmak zorundadır.* $v$, Dirichlet problemini çözsün. Büyük $n$ için $\tau_n$, $B$'nin $\partial U$'ya uzaklığının en çok $\frac1n$ olduğu ilk zaman olsun. $v$, uzaklığı daha büyük olan $U$ noktalarının yakınında kompakt destekli bir $C^2$ fonksiyonuyla çakışır, dolayısıyla @thm:ctm-dynkin, $v(z) = \mathbb{E}_z[v(B_{\tau_n})]$ verir. $\tau_n$'ler artarak, $B_S \in \partial U$ olan bir $S \le \tau$ zamanına yakınsar, dolayısıyla $S = \tau$'dur. $v$, $\bar U$ üzerinde sınırlı ve sürekli olduğundan limit $v(z) = \mathbb{E}_z[f(B_\tau)] = u(z)$'dir. Bu, biricikliğin ikinci bir ispatıdır (@cor:harm-uniqueness). Birim disk için bir çözüm vardır (@thm:harm-dirichlet-disc). Demek ki $re^{i\theta}$ başlangıcından $e^{it}$ çıkış noktasının yoğunluğu, $P_r$ Poisson çekirdeği olmak üzere, $\frac{1}{2\pi} P_r(\theta - t)$'dir (@def:harm-poisson-kernel).

*$u$ fonksiyonu $U$ üzerinde her zaman harmoniktir.* Sınırlıdır ve ölçülebilirdir. $\bar D(z, r) \subseteq U$ olsun ve $\sigma$, çember üzerindeki ilk zaman olsun. $\sigma$'daki güçlü Markov özelliği gereğince $u(z) = \mathbb{E}_z[u(B_\sigma)]$ olur. $B_\sigma$'nın dağılımı çember üzerinde düzgündür, çünkü $z$ çevresindeki dönmeler yolun dağılımını değiştirmez (@prop:bmc-rotation). Demek ki $u$, bütün bu çemberler üzerinde @eq:harm-mean eşitliğini sağlar. Yarıçaplar üzerinden ortalama alınınca $u(z)$, $u$'nun disk üzerindeki ortalaması da olur. Yarıçapları aynı, merkezleri yakın iki disk küçük bir alan kadar farklıdır, dolayısıyla $u$ süreklidir. @thm:harm-mean-value-converse gereğince harmoniktir.

*Sınır değerleri tutmayabilir.* $U = \{0 < \lvert z \rvert < 1\}$, $f(0) = 1$ ve birim çember üzerinde $f = 0$ olsun. @prop:ctm-recurrence gereğince yol hemen hemen kesin olarak $0$'ı hiç ziyaret etmez. Demek ki $U$ üzerinde $u = 0$'dır ve $u(z)$, $f(0)$'a yakınsamaz. Birinci kısım gereğince bu Dirichlet probleminin çözümü yoktur. $\zeta$'dan başlayan bir yol $U$'dan hemen hemen kesin olarak istenildiği kadar küçük $t > 0$ anlarında çıkıyorsa değerler $\zeta \in \partial U$ noktasında doğrudur. Böyle bir noktaya düzenli denir. O zaman $U$'da $z \to \zeta$ iken $u(z) \to f(\zeta)$ olur. Bunu burada ispatlamıyoruz; bir noktanın, $U$'nun dışında kalan küçük bir üçgenin tepesiyse düzenli olduğunu da ispatlamıyoruz. İkisi de Mörters ve Peres'in kitabının 8.1 numaralı kısmındadır [@morters2010].

Bağlantı iki yönde de işler. $v$, çıkış zamanı $\sigma$ olan bir $D$ diski için $\bar D$'nin yakınında harmonikse @thm:ctm-dynkin gereğince $v(B_{\sigma \wedge t})$ bir martingaldir. $v$ açık bir küme üzerinde sürekliyse ve bu, kümenin içindeki bütün kapalı diskler için geçerliyse $v$'nin ortalama değer özelliği vardır ve $v$ harmoniktir. Demek ki açık bir küme üzerinde harmonik fonksiyonlar, her diskten çıkışa kadar, Brown yolları boyunca martingal olan sürekli fonksiyonlardır. N5'teki maksimum ilkesi, bir ortalamanın en büyük değerden büyük olmadığını söyler.

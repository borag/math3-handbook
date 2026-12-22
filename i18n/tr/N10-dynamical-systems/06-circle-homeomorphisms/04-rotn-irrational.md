---
title: İrrasyonel dönme sayıları
source: content/N10-dynamical-systems/06-circle-homeomorphisms/04-rotn-irrational.md
source_hash: "e01ecae8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\rho$ dönme sayısı irrasyonel olduğunda periyodik nokta yoktur ve @prop:rotn-order önermesi, her yörüngenin çember üzerinde $R_\rho$ dönmesinin bir yörüngesi gibi dizildiğini söyler. Poincaré şu sonuca vardı: dönüşüm, bazı yayları noktaya çökertebilen monoton bir koordinat değişimiyle görülen dönmedir. Bu kısım onun teoremini ispatlar ve Denjoy'nın ardından çökmenin gerçekten olabileceğini gösterir.

## Bir yörüngenin sıralanışı

@fig:rotn-order içindeki resim, Arnold ailesinin bir üyesinin bir yörüngesini, aynı dönme sayısına sahip dönme altında $0$ noktasının yörüngesiyle karşılaştırıyor. Noktaların aralıkları farklıdır ama çember üzerinde aynı sırayla dizilirler.

::: figure fig:rotn-order {fig=n10-rotn-order panels=2 width=1.0}
(a) $K = 0.9$ ve $\omega = 0.6084$ için $f_{\omega, K}$ altında $0$ noktasının yörüngesinin ilk $12$ noktası $x_0, \ldots, x_{11}$. $\omega$ değeri, dönme sayısı dört basamağa kadar $\rho = (\sqrt5 - 1)/2 = 0.6180$ olacak biçimde ikiye bölme yöntemiyle bulunmuştur. (b) $R_\rho$ altında $0$ noktasının yörüngesinin ilk $12$ noktası $j\rho \bmod 1$. Her noktanın yanında $j$ indisi yazılıdır. $0$ noktasından başlayarak çemberin çevresinde okuyunca indisler iki panelde de aynı sırayla gelir.
:::

## Poincaré sınıflandırması

::: theorem thm:rotn-poincare (Poincaré sınıflandırması)
$f$, dönme sayısı irrasyonel bir $\rho$ sayısı olan bir çember homeomorfizması olsun.

1. Derecesi $1$ olan, yükseltmesi azalmayan ve $h \circ f = R_\rho \circ h$ koşulunu sağlayan sürekli bir $h \colon \mathbb{S} \to \mathbb{S}$ dönüşümü vardır. Yani $f$, $R_\rho$ dönmesine yarı eşleniktir.
2. $f$'nin bir yörüngesi yoğunsa $h$ bir homeomorfizmadır ve $f$, $R_\rho$ ile eşleniktir.
3. $\Omega = \omega(x)$ kümesi her $x \in \mathbb{S}$ için aynıdır. Ya bütün çemberdir ya da yalıtılmış noktası ve içi olmayan kapalı bir kümedir, yani bir Cantor kümesidir.
:::

::: proof
1. $\rho(F) = \rho$ olan bir $F$ yükseltmesi ve bir $x \in \mathbb{R}$ noktası seçin. $A = \{ F^n(x) + m : n, m \in \mathbb{Z} \}$ ve $B = \{ n\rho + m : n, m \in \mathbb{Z} \}$ olsun. @prop:rotn-order gereğince $H(F^n(x) + m) = n\rho + m$ kuralı, $A$ kümesinden $B$ kümesine iyi tanımlı, artan, birebir ve örten bir dönüşümdür. $R_\rho$ altında $0$ noktasının yörüngesi @thm:orb-irrational-rotation gereğince yoğun olduğu için $B$, $\mathbb{R}$ içinde yoğundur. $H$'yi $\mathbb{R}$'ye şöyle genişletin:
$$ H(y) = \sup \{ H(a) : a \in A, \ a \le y \} . $$
O zaman $H$ azalmayandır ve $A + 1 = A$ olduğundan $H(y + 1) = H(y) + 1$ olur. $H$'nin bir $y$ noktasında $H(y^-) < H(y^+)$ olacak biçimde sıçradığını varsayın. Bu iki değer arasındaki açık aralık $B$'nin sonsuz sayıda noktasını içerir, dolayısıyla $b = H(a) \ne H(y)$ olan bir nokta içerir. $a < y$ ise $b \le H(y^-)$, $a > y$ ise $b \ge H(y^+)$ olur. İkisi de yanlıştır. Yani $H$ süreklidir. $F(A) = A$ ve $a \in A$ için $H(F(a)) = H(a) + \rho$ olduğundan
$$ H(F(y)) = \sup \{ H(F(a)) : a \in A, \ F(a) \le F(y) \} = \sup \{ H(a) : a \le y \} + \rho = H(y) + \rho . $$
Böylece $H \circ F = H + \rho$ olur ve @lem:rotn-lift ispatındaki argümanla $H$, $h \circ f = R_\rho \circ h$ koşulunu sağlayan bir $h$ dönüşümünün yükseltmesidir.
2. $\pi(x)$ noktasının yörüngesi yoğunsa $A$, $\mathbb{R}$ içinde yoğundur. $y < y'$ için bunların arasında $a < a'$ olan $A$ elemanları vardır ve $H(y) \le H(a) < H(a') \le H(y')$ olur. Yani $H$ kesin artandır ve $h$ bir homeomorfizmadır. Başka bir yörünge, örneğin $\pi(x')$ yörüngesi yoğunsa aynı ispat $x$ yerine $x'$ ile geçerlidir.
3. İspatın ana hatları, aşağıdaki gezgin aralık kavramıyla birlikte @exr:rotn-poincare-limit alıştırmasında verilmiştir.
:::

$H$ azalmayan olduğundan yarı eşlenikliğin her $h^{-1}(t)$ lifi bir nokta ya da kapalı bir yaydır. $J = h^{-1}(t)$ bir yay olsun. Görüntüleri $f^n(J) = h^{-1}(t + n\rho)$, $R_\rho$'nun bir yörüngesindeki farklı $t + n\rho$ noktalarının üzerinde yer alır, dolayısıyla ikişer ikişer ayrıktır.

::: definition def:rotn-wandering-interval (Gezgin aralık)
Bir $f$ çember homeomorfizması için, $f^n(I)$ yayları, $n \in \mathbb{Z}$, ikişer ikişer ayrıksa, $I \subseteq \mathbb{S}$ açık yayına $f$ için **gezgin aralık** (wandering interval) denir.
:::

Yani yay olan her lifin içi bir gezgin aralıktır. Tersine, bir $I$ gezgin aralığı hiçbir yoğun yörüngeyle iki kez kesişmez. Bu yüzden noktalarının yoğun yörüngesi yoktur ve 3. maddedeki $\Omega$ kümesi, bütün gezgin aralıkların birleşiminin tümleyenidir. Ya gezgin aralık yoktur: o zaman her yörünge yoğundur ve $f$, $R_\rho$ ile eşleniktir. Ya da en az bir gezgin aralık vardır: o zaman $\Omega$ bir Cantor kümesidir, hiçbir yörünge yoğun değildir ve $h$ her gezgin aralığı bir noktaya çökertir. İkinci durumda $\Omega$'nın noktalarının yörüngeleri $\Omega$ içinde yoğundur ve öbür yörüngeler boşluklardan geçerek $\Omega$'ya yaklaşır.

Dönme sayısı rasyonel olan bir dönüşümde de çeken bir çevrim ile iten bir çevrim arasındaki yaylar gezgin aralık içerebilir. Kavram en çok $\rho$ irrasyonel olduğunda önem taşır.

## Denjoy örneği

İkinci durum gerçekten olabilir mi? Denjoy evet diye yanıtladı ve bir dönmenin bir yörüngesini şişiren bir yapı kurdu. İrrasyonel bir $\alpha$ ile $L = \sum_n \ell_n < 1$ olan pozitif $\ell_n$ sayılarını, $n \in \mathbb{Z}$, seçin. Çemberi $0$ noktasının yörüngesindeki her $n\alpha$ noktasında kesin ve oraya uzunluğu $\ell_n$ olan bir $I_n$ yayı ekleyin. Sonra sonucu yeni yayların dışında $1 - L$ çarpanıyla küçültün, böylece uzunluğu yine $1$ olan bir çember elde edin. $n\alpha$ noktasını $(n + 1)\alpha$ noktasına götüren dönme, her $I_n$ yayını $I_{n+1}$ yayına götüren bir dönüşüm verir.

::: proposition prop:rotn-denjoy-example (Denjoy örneği)
Her irrasyonel $\alpha$ için, $\rho(f) = \alpha$ olan ve gezgin aralığı bulunan bir $f$ çember homeomorfizması vardır. Onun $\Omega$ kümesi bir Cantor kümesidir. $|n| \to \infty$ iken $\ell_{n+1}/\ell_n \to 1$ ise $f$, bir $C^1$ difeomorfizması olarak seçilebilir.
:::

::: proof
$\theta \in [0, 1)$ için
$$ g(\theta) = (1 - L) \theta + \sum \{ \ell_n : 0 \le \{ n\alpha \} < \theta \} , $$
olsun. Burada $\{ \cdot \}$ kesirli kısımdır. $g$ fonksiyonu kesin artandır ve $\theta = \{ n\alpha \}$ noktasında $\ell_n$ kadar sıçrar: $g(\theta^-)$ değerinden sağdan alınan $g(\theta^-) + \ell_n$ değerine geçer. $I_n$, bu iki değer arasındaki açık aralık olsun. $I_n$ yayları ayrıktır ve toplam uzunlukları $L$'dir. $f$'yi, $g$'nin görüntüsünün kapanışı olan $C$ üzerinde, argümanlar $1$ modülünde alınarak $f(g(\theta)) = g(\theta + \alpha)$ ile tanımlayın. Her $I_n$ üzerinde ise $f$, $I_n$'i $I_{n+1}$'in üzerine götüren artan afin dönüşüm olsun. $f$ artandır ve örtendir, dolayısıyla bir çember homeomorfizmasıdır. $f^k(I_n) = I_{n+k}$ olduğundan her $I_n$ bir gezgin aralıktır.

$\theta \mapsto g(\theta)$ dönüşümünün tersi, her $\overline{I_n}$ üzerinde sabit olan, azalmayan sürekli bir $h$ dönüşümüdür ve $h \circ f = R_\alpha \circ h$ sağlanır. Böylece, derecesi $1$ olan ve yalnızca monoton olan bir dönüşüm için @prop:rotn-conjugacy ispatındaki argümanla (@exr:rotn-semiconjugate-rho) $\rho(f) = \rho(R_\alpha) = \alpha$ olur. $\Omega$ kümesi $I_n$'lerin birleşiminin tümleyenidir. $R_\alpha$ altında $0$ noktasının yörüngesi yoğun olduğundan bu kümenin içi yoktur. $C^1$ sürümü için $I_n$ üzerindeki afin dönüşümler, türevi iki uçta $1$ olan ve içeride $\ell_{n+1}/\ell_n$ değerine yakın olan difeomorfizmalarla değiştirilir. $\ell_{n+1}/\ell_n \to 1$ koşulu, türevi $\Omega$'nın noktalarında sürekli yapar. Ayrıntıları atlıyoruz, bunlar [@denjoy1932] içindedir.
:::

$\ell_n = c/((|n| + 2)(|n| + 3))$ uzunlukları, yeterince küçük bir $c > 0$ için bu koşulu sağlar. @fig:rotn-denjoy içindeki resim yapıyı $\alpha = (\sqrt5 - 1)/2$ altın oranı için gösteriyor. @fig:rotn-semiconjugacy içindeki resim ise yarı eşlenikliği, yani eklenen her yay üzerinde düz bir basamağı olan bir fonksiyon olan $h$'yi gösteriyor. Bu fonksiyon N3'teki Cantor fonksiyonuna benzer (@prop:bv-cantor-function).

::: figure fig:rotn-denjoy {fig=n10-rotn-denjoy panels=2 width=1.0}
$\alpha = (\sqrt5 - 1)/2$ için Denjoy yapısı. $\ell_n = c/((|n| + 2)(|n| + 3))$ ve $c = \frac35$ alınmıştır, böylece $L = \frac12$ olur. (a) $|n| \le 8$ için $I_n$ yayları çember üzerinde kalın yaylar olarak çizilmiştir. $|n| \le 4$ olanlar $n$ ile etiketlenmiştir. Dönüşüm $I_n$'i $I_{n+1}$'in üzerine götürür. (b) $f$ dönüşümünün $[0, 1)$ üzerindeki grafiği. $|n| \le 40$ olan yaylar için her $I_n$ üzerinde eğimi $\ell_{n+1}/\ell_n$ olan afin parçalar görülür.
:::

::: figure fig:rotn-semiconjugacy {fig=n10-rotn-semiconjugacy panels=1 width=0.6}
@fig:rotn-denjoy içindeki Denjoy örneğinin $h \circ f = R_\alpha \circ h$ eşitliğini sağlayan $h$ yarı eşlenikliği. Her gezgin aralık $I_n$ üzerinde $\{ n\alpha \}$ değerinde sabittir ve yalnızca $\Omega$ Cantor kümesi üzerinde artar. Basamaklar $|n| \le 40$ için çizilmiştir ve $[0, 1]$ uzunluğunun $\frac12 - \frac{2c}{43} = 0.47$ kadarını kaplar.
:::

Denjoy örneği çok daha fazla pürüzsüzleştirilemez. @sec:rotn-denjoy kısmında, dönme sayısı irrasyonel olan bir $C^2$ difeomorfizmasının gezgin aralığı olmadığı gösterilir.

::: check chk:rotn-irrational
1. $\rho = \sqrt2 - 1$ olan bir çember homeomorfizmasında $f^5(x) = x$ olan bir $x$ noktası olabilir mi?
2. $f$, $\rho$ irrasyonel olmak üzere $R_\rho$ dönmesiyle eşlenik olsun. $f$'nin her yörüngesi neden yoğundur?
3. Denjoy örneğinde, $I_0$ içindeki bir $x$ noktası için $\omega(x)$ nedir?
:::

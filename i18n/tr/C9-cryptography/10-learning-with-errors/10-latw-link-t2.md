---
title: Sayı teorisinde kafesler
source: content/C9-cryptography/10-learning-with-errors/10-latw-link-t2.md
source_hash: "21cbc0ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## T2'deki sayıların geometrisi {#sec:latw-link-geometry link=T2}

Bu kısım, bölümü T2'ye bağlar ve kitabın geri kalanı bu kısma dayanmaz. Kısım 10.2, Blichfeldt lemmasını ve Minkowski teoremini sözle ifade etti. T2 onları ispatlar ve sayı teorisinde kullanır. Burada iki kitabı karşılaştırıyor ve T2'nin kullanımlarından birini Kısım 10.3'ün algoritmalarından geçiriyoruz.

T2, $\mathbb{R}^n$'deki bir kafese [[euclidean-lattice|Öklid kafesi]] der (@def:geon-lattice) ve tabanını bir $B$ matrisinin sütunları olarak yazar. @def:geon-covolume ile verilen $\operatorname{covol}(\Lambda) = \lvert \det B \rvert$ [[lattice-covolume|eş hacmi]], bu bölümün, taban satırlarda olmak üzere, $\det L$ olarak yazdığı sayıdır. İki gösterim bir devrikle ayrılır; bu, ne kafesi ne de determinantın mutlak değerini değiştirir.

T2, [[blichfeldt-lemma|Blichfeldt lemması]]nı (@lem:geon-blichfeldt), @fig:latw-blichfeldt içindeki argümanla ispatlar: kümeyi kafesin hücreleriyle parçalara kesin ve parçaları bir hücreye taşıyın. Sonra lemmayı $\frac12 C$'ye uygulayarak [[minkowski-convex-body-theorem|Minkowski dışbükey cisim teoremi]]ni (@thm:geon-minkowski) ispatlar. Kompakt bir küme için zayıf $v(C) \ge 2^n \operatorname{covol}(\Lambda)$ eşitsizliği yeter (@cor:geon-compact). $\lvert x_i \rvert \le (\det L)^{1/n}$ küpü kompakt, dışbükey ve simetriktir ve hacmi $2^n \det L$'dir. Demek ki @cor:geon-compact, küpün içinde, uzunluğu en çok $\sqrt n\, (\det L)^{1/n}$ olan, sıfırdan farklı bir kafes vektörü verir. Bu, @cor:latw-shortest sonucudur ve @exr:latw-shortest bu ispatı ister.

T2, Minkowski teoremini sayı teorisi için kullanır. Kullanımlarından biri, her $p \equiv 1 \pmod 4$ asalının iki karenin toplamı olduğudur (@prop:geon-squares). İspat, bu bölümün örnek kafesiyle aynı türden bir kafes yapar. $r^2 \equiv -1 \pmod p$ olsun ve şunu koyun:
$$ L_p = \{ (x, y) \in \mathbb{Z}^2 : y \equiv r x \pmod p \} , $$
Bu kafesin tabanı $(1, r)$, $(0, p)$'dir ve $\det L_p = p$'dir. $(x, y) \in L_p$ için $x^2 + y^2 \equiv x^2 (1 + r^2) \equiv 0 \pmod p$ olur. $x^2 + y^2 < 2p$ diskinin alanı $2\pi p > 4p$'dir, bu yüzden disk $L_p$'nin sıfırdan farklı bir noktasını içerir. Uzunluğunun karesi $p$'nin $(0, 2p)$ içindeki bir katıdır, bu yüzden $p$'dir.

İspat noktanın var olduğunu gösterir, ama nasıl bulunacağını söylemez. Kısım 10.3 söyler. $\delta = 0.99$ ile $L_p$ üzerinde @alg:latw-lll algoritmasını çalıştırın. Kısım 10.3'teki olgu 2 gereğince $\lambda_1(L_p) \ge \min(\lvert b_1 \rvert, \lvert b_2^* \rvert)$'dir. Sondaki yer değiştirme koşulu $\lvert b_2^* \rvert^2 \ge (\delta - \mu_{21}^2) \lvert b_1 \rvert^2 \ge 0.74 \lvert b_1 \rvert^2$ verir. Demek ki $\lvert b_1 \rvert^2 \le \lambda_1(L_p)^2/0.74 < 2p$'dir ve çıktının ilk vektörü bir çözümdür.

::: example ex:latw-two-squares (Kafes indirgemesiyle iki kare)
$144 = 5 \cdot 29 - 1$ olduğundan $p = 29$ ve $r = 12$ olsun. Taban $b_1 = (1, 12)$, $b_2 = (0, 29)$'dur. O zaman $\mu_{21} = 348/145 = 2.4$'tür, bu yüzden $b_2 := b_2 - 2 b_1 = (-2, 5)$ olur. Şimdi $\mu_{21} = 58/145 = 0.4$ ve $\lvert b_2^* \rvert^2 = 29 - 0.16 \cdot 145 = 5.8$'dir ve bu $(0.99 - 0.16) \cdot 145$'ten küçüktür. Demek ki vektörler yer değiştirir. $b_1 = (-2, 5)$ ve $b_2 = (1, 12)$ ile $\mu_{21} = 58/29 = 2$'dir, bu yüzden $b_2 := (5, 2)$ olur. Şimdi $\mu_{21} = 0$'dır ve algoritma durur. $(-2, 5)$, $(5, 2)$ çıktısı ortogonaldir ve $29 = 2^2 + 5^2$'dir.
:::

Büyük bir $p$ asalı için iki adım da hızlıdır. $-1$'in $p$ modülünde bir karekökü, kare olmayan herhangi bir $a$ için $a^{(p-1)/4} \bmod p$'dir ve bütün $a$'ların yarısı kare değildir. Düzlemdeki indirgemenin adım sayısı, Öklid algoritmasında olduğu gibi, $\log p$ gibi büyür. $10^{999}$'un üstündeki ilk $p \equiv 1 \pmod 4$ asalı için kısa bir Python programı iki kareyi $658$ indirgeme adımından sonra, bir dizüstü bilgisayarda altı saniyeden kısa sürede buldu. İki boyutta sayıların geometrisi yapıcıdır. Yüzlerce boyutta aynı soru, yani Minkowski teoreminin vaat ettiği vektörü bulmak, bu bölümün şifrelerinin dayandığı problemdir.

T2 ayrıca Blichfeldt lemmasını ve Minkowski teoremini Mathlib'e bağlar; @exr:latw-lean bunu örnek kafes için kullanır.

::: check chk:latw-link-t2
1. T2, örnek kafes için hangi sayıya $\operatorname{covol}(\Lambda)$ der ve devrik almak onu neden değiştirmez?
2. $p = 13$ ve $r = 5$ için $L_p$'nin en kısa vektörünü bulun ve $13$'ü iki karenin toplamı olarak yazın.
3. $\delta = \frac34$ ise, yani yalnızca $\lvert b_1 \rvert^2 \le 2\lambda_1^2$ biliniyorsa, $\delta = 0.99$ ile yapılan argüman neden başarısız olur?
:::

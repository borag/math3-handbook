---
title: İnce tabakalar
source: content/N20-geometric-measure-theory/09-federer-fleming/01-fefl-opening.md
source_hash: "809cd9ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tel çerçeve birçok yüzeyi sınırlar. Hangisinin alanı en küçüktür? Doğrudan yöntem, alanları en büyük alt sınıra yaklaşan $T_j$ yüzeylerini alır ve bir limit arar. Bölüm 8 bir limit verir: kütleler için bir sınır, zayıf yakınsayan bir alt dizi için yeterlidir. Peki limit hâlâ bir yüzey midir?

::: example ex:fefl-segments (Çözülüp dağılan doğru parçaları)
$k \ge 1$ için birim karede $k$ paralel doğru parçası alın ve her birine $\frac1k$ katlılığını verin:
$$ T_k = \frac1k \sum_{j=1}^k [\![(0, \tfrac jk), (1, \tfrac jk)]\!] , \qquad T_k(\omega) = \int_0^1 \Big( \frac1k \sum_{j=1}^k \omega_1(x, \tfrac jk) \Big) dx $$ {#eq:fefl-segments}
burada $\omega = \omega_1 \, dx + \omega_2 \, dy$. İntegralin içindeki toplam bir Riemann toplamıdır. Bu yüzden $T_k(\omega) \to \int_{[0, 1]^2} \omega_1 \, dx \, dy$ olur ve limit, @ex:curr-spread içindeki $T$ akışıdır. Bütün kütleler sınırlıdır: her $k$ için $\mathbf{M}(T_k) = 1$ ve $\mathbf{M}(\partial T_k) = 2$, ayrıca $\mathbf{M}(T) = 1$ ve $\mathbf{M}(\partial T) = 2$. Hiçbir şey kaybolmaz, yine de limit bir eğri değildir. Kütlesi kareye yayılmıştır ve hiçbir $1$-doğrultulabilir küme onu taşımaz.

*Dilimler.* $T_k$'yi $x \in (0, 1)$ üzerindeki düşey doğru boyunca, $f(x, y) = x$ fonksiyonuyla kesin. Dilim $\frac1k \sum_j [\![(x, \frac jk)]\!]$ olur, yani katlılığı $\frac1k$ olan $k$ noktanın toplamıdır. Limitte noktalar doğruyu doldurur ve $T$'nin dilimi $\{x\} \times [0, 1]$ üzerindeki Lebesgue ölçüsüdür.
:::

Şimdi katlılıkların tam sayı olmasını isteyin. Her doğru parçasının katlılığı $1$ ise kütleler $k$ olur ve bir sınır yoktur. Tam sayıların işe yaramasının nedeni budur. Katlılıkları tam sayı ve kütlesi en çok $C$ olan bir noktalar toplamının en çok $C$ noktası vardır. Böyle toplamlar çözülüp dağılamaz: yakınsadıklarında limit yine en çok $C$ noktanın bir toplamıdır (@lem:fefl-point-sums). Bir integral akımın dilimleri bu türden toplamlardır. Bu yüzden kütle için bir sınır hemen her dilimi denetler, dilimler de akımı denetler.

Bölümün planı şudur:

- @sec:fefl-deformation bir akımı bir ızgaranın yüzlerine iter. $m$ boyutunda ızgaranın bir yuvar içinde yalnızca sonlu sayıda yüzü vardır, bu yüzden tam sayı katlılıklar sonlu sayıda seçenek bırakır. @sec:fefl-isoperimetric devirleri doldurur ve zayıf yakınsamanın düz yakınsama olduğunu ispatlar.
- @sec:fefl-slices-bv ve @sec:fefl-rectifiable-slices bir normal akımı bütün koordinat izdüşümleriyle keser. Dilimler, katlılıkları tam sayı olan noktaların sonlu toplamlarıysa akım doğrultulabilirdir.
- @sec:fefl-compactness parçaları birleştirir: integral akımların sınırlı bir dizisinin, limiti bir integral akım olan bir alt dizisi vardır.
- @sec:fefl-plateau en küçük kütleli yüzeyi bulur, @sec:fefl-calibrations verilen yüzeyler için başka hiçbir yüzeyin daha küçük kütleli olmadığını ispatlar ve @sec:fefl-computing bir ızgara üzerinde hesap yapar.

Bu bölümde, başka bir şey söylemedikçe, her akım $\mathbb{R}^n$ üzerinde kompakt destekli bir akımdır. *Normal*, @def:curr-normal anlamında normal demektir. *Doğrultulabilir* akımların ve *integral* akımların katlılıkları, @def:curr-rectifiable ve @def:curr-integral tanımlarındaki gibi, tam sayıdır. $c$ harfi yalnızca $n$ ve $m$'ye bağlı olan bir sabiti gösterir ve satırdan satıra değişebilir.

::: check chk:fefl-opening
1. $T_k'$, @ex:fefl-segments içindeki $k$ doğru parçasından oluşan ve katlılığı $\frac1{\sqrt k}$ olan akım olsun. $\mathbf{M}(T_k')$ ve $\frac{1}{\sqrt k} T_k'$'nin limiti nedir?
2. $T_k$'nin dilimlerini $f(x, y) = y$ ile alın. $\frac1k$'nin katı olmayan bir $r$ yüksekliği için ne elde edersiniz?
3. Katlılıkları tam sayı olan bir noktalar toplamının kütlesi $5$'tir. Bu toplamın kaç farklı noktası olabilir?
:::

---
title: Birinci Dahlquist engeli
source: content/C1-numerical-analysis/11-multistep-methods/06-lmm-first-barrier.md
source_hash: "bb2423e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$k$ adımlı bir yöntemin $2k + 1$ serbest katsayısı vardır ve $p$ mertebesi $p + 1$ doğrusal koşul ister (@thm:lmm-order-conditions). Bu yüzden $2k$ mertebeli kapalı yöntemler ve $2k - 1$ mertebeli açık yöntemler vardır. $k = 2$ için açık yöntem, @prop:lmm-unstable-example önermesindeki işe yaramaz yöntemdir. Bu bir rastlantı değildir.

## Engel

::: theorem thm:lmm-first-barrier (Birinci Dahlquist engeli) {lean="none: the proof needs a power series at the point 1 and the root condition, and it is long"}
Sıfır kararlı, doğrusal $k$ adımlı bir yöntemin $p$ mertebesi şu eşitsizlikleri sağlar:
$$ p \le k + 2 \ \text{ eğer } k \text{ çift ise} , \qquad p \le k + 1 \ \text{ eğer } k \text{ tek ise} , \qquad p \le k \ \text{ eğer yöntem açık ise} . $$
:::

Bu sınıra **birinci Dahlquist engeli** (first Dahlquist barrier) denir [@dahlquist1956]. Engel, katsayı sayımının izin verdiği mertebeyi yarıya indirir. @fig:lmm-barrier içindeki resim iki sınırı karşılaştırır ve bu bölümün yöntemlerini yerleştirir. Adams-Bashforth yöntemleri açık yöntem sınırı olan $p = k$ değerine ulaşır. $k$ adımlı Adams-Moulton yöntemlerinin mertebesi $k + 1$'dir; bu, $k$ tek sayı iken sınırdır. Milne-Simpson yönteminde $k = 2$ ve $p = 4$'tür; bu, $k$ çift sayı iken sınırdır.

::: figure fig:lmm-barrier {fig=c1-lmm-barrier width=0.8}
$k$ adımlı bir yöntemin en yüksek $p$ mertebesinin $k$'ye göre grafiği. Kararlılık aranmazsa sınır $2k$'dir (gri kesikli çizgi). Sıfır kararlı yöntemler için birinci Dahlquist engeli (siyah basamaklı çizgi) tek $k$ için $k + 1$, çift $k$ için $k + 2$'dir; açık yöntemler için $k$'dir (alt çizgi). Noktalar: $p = k$ üzerinde Adams-Bashforth ve BDF (BDF $k = 6$'ya kadar), $p = k + 1$ üzerinde Adams-Moulton, $(2, 4)$ noktasında Milne-Simpson ve açık yöntem sınırının üstünde yer alan 3. mertebeden kararsız açık yöntem (içi boş halka).
:::

## Bir ve iki adım için ispat

*Bir adım.* Tutarlılık $\rho(\zeta) = \zeta - 1$ verir, yani $\alpha = (-1, 1)$. @eq:lmm-constants gereğince $C_1 = 1 - \beta_0 - \beta_1$, $C_2 = \frac{1}{2} - \beta_1$ ve $C_3 = \frac{1}{6} - \frac{1}{2} \beta_1$ olur. 2. mertebe $\beta_1 = \frac{1}{2}$ ister ve bu durumda $C_3 = -\frac{1}{12} \ne 0$'dır. Böylece $p \le 2 = k + 1$ olur ve yamuk yöntemi bu sınıra ulaşır. Açık bir yöntemde $\beta_1 = 0$ olduğundan $C_2 = \frac{1}{2}$ ve $p \le 1$ olur.

*İki adım.* Tutarlılık $\rho(1) = 0$ verir, yani bir gerçek $a$ için $\rho(\zeta) = (\zeta - 1)(\zeta - a)$ ve $\alpha = (a, -1 - a, 1)$ olur. Kök koşulu ancak ve ancak $-1 \le a < 1$ ise sağlanır. $C_1 = C_2 = C_3 = 0$ koşulları $\beta_0, \beta_1, \beta_2$ bakımından doğrusaldır ve çözümleri şöyledir:
$$ \beta_2 = \frac{5 + a}{12} , \qquad \beta_1 = \frac{2 (1 - a)}{3} , \qquad \beta_0 = -\frac{1 + 5a}{12} , $$
bunu @eq:lmm-constants içine koyarak kontrol edebilirsiniz. Demek ki her $a$ için mertebesi en az 3 olan tek bir yöntem vardır. Bu yöntem için
$$ C_4 = \frac{-(1 + a) + 16}{24} - \frac{\beta_1 + 8 \beta_2}{6} = \frac{15 - a}{24} - \frac{16}{24} = -\frac{1 + a}{24} . $$
Dolayısıyla mertebe ancak ve ancak $a = -1$ ise 4'tür. Bu, Milne-Simpson yöntemidir ve onun için $C_5 = -\frac{1}{90} \ne 0$'dır. Sıfır kararlı her 2 adımlı yöntemin mertebesi en çok 4 $= k + 2$'dir. Açık bir yöntemde $\beta_2 = 0$ koşulu $a = -5$ olmasını zorunlu kılar ve bu yöntem sıfır kararlı değildir (@exr:lmm-explicit-two). $\square$

## Genel ispatın fikri

Genel ispat birim diski bir yarı düzleme taşır. $\zeta = (1 + z)/(1 - z)$ alın; bu dönüşüm $\lvert \zeta \rvert < 1$ kümesini $\operatorname{Re} z < 0$ kümesine, $\zeta = 1$ noktasını $z = 0$ noktasına taşır. Ayrıca şunları tanımlayın:
$$ r(z) = \Big( \frac{1 - z}{2} \Big)^{k} \rho \Big( \frac{1 + z}{1 - z} \Big) , \qquad s(z) = \Big( \frac{1 - z}{2} \Big)^{k} \sigma \Big( \frac{1 + z}{1 - z} \Big) . $$
İkisi de derecesi en çok $k$ olan polinomlardır. Yöntemin mertebesi ancak ve ancak $\rho(e^{h}) - h \sigma(e^{h}) = O(h^{p + 1})$ ise $p$'dir; bu, @eq:lmm-expansion bağıntısında $y = e^{t}$ alınarak bulunur ve yeni değişkende şöyle yazılır:
$$ \frac{r(z)}{\log \frac{1 + z}{1 - z}} - s(z) = O(z^{p}) . $$
Sıfır kararlılık $r$'nin köklerini kapalı sol yarı düzleme koyar. Bu yüzden $r$'nin bütün katsayıları aynı işaretlidir ve $\rho(1) = 0$ olduğundan $r(0) = 0$'dır. $z / \log \frac{1 + z}{1 - z}$ ifadesinin kuvvet serisi $\frac{1}{2} - \mu_2 z^{2} - \mu_4 z^{4} - \dots$ biçimindedir ve bütün $\mu_{2j} > 0$'dır. Bu durumda sol taraftaki $z^{p}$ katsayısı aynı işaretli terimlerin toplamıdır ve engelin ötesindeki $p$ değerleri için sıfır olamaz [@hairer1993, Kısım III.3]. Aynı ispat, mertebesi $k + 2$ olan bir yöntemde $\rho$'nun bütün köklerinin birim çember üzerinde olduğunu da gösterir.

## Engel üzerindeki yöntemler

En yüksek $k + 2$ mertebesine ulaşan bir yöntem bunun bedelini çember üzerindeki köklerle öder. Milne-Simpson yönteminin parazit kökü $-1$'dir. $y' = \lambda y$ denkleminde yöntem $\rho$ yerine $\rho(\zeta) - h \lambda \sigma(\zeta)$ olur ve bu kök yaklaşık $-1 + h \lambda / 3$ noktasına kayar. $\lambda < 0$ için büyüklüğü 1'in üstündedir; parazit çözüm $e^{\lvert \lambda \rvert t/3}$ gibi büyürken kesin çözüm $e^{\lambda t}$ azalır. Yöntem yakınsaktır, bu yüzden sabit bir aralıkta etki $h \to 0$ iken kaybolur, ama uzun aralıklarda baskın çıkar. Buna [zayıf kararsızlık]{.idx} denir. Açık orta nokta kuralı da aynı davranışı gösterir (@exr:lmm-leapfrog). Kodlar azalan problemlerde bu tür yöntemleri kullanmaz.

## Geriye doğru türev formülleri

BDF$k$ yönteminin mertebesi $k$'dir, yani engelin altındadır ve gücü başka yerdedir (Bölüm 12). Ama yalnızca küçük $k$ için sıfır kararlıdır.

::: proposition prop:lmm-bdf-zero-stable (BDF yönteminin sıfır kararlılığı) {lean="none: the proof needs the roots of six polynomials for k at most 6 and a different argument for k at least 7, and it is long"}
BDF$k$, $k \le 6$ için sıfır kararlıdır, $k \ge 7$ için sıfır kararlı değildir.
:::

::: proof
$k \le 6$ için $\rho$'nun köklerini kesin katsayılardan hesaplarız. 1 kökü basittir ve diğer köklerin en büyük büyüklüğü $k = 2, \dots, 6$ için sırasıyla $\frac{1}{3}$, $0.426$, $0.561$, $0.709$ ve $0.863$'tür; her durumda 1'e kadar geniş bir pay vardır. $k = 7$ ve $8$ için aynı hesap, büyüklükleri $1.022$ ve $1.184$ olan kökler bulur. Bütün $k \ge 7$ için iddia Cryer'in bir teoremidir [@cryer1972].
:::

@fig:lmm-bdf-roots içindeki resim, en büyük parazit kökü $k$'ye göre gösterir. Örneğin BDF3 için $\rho(\zeta) = (\zeta - 1)(\zeta^{2} - \frac{7}{11} \zeta + \frac{2}{11})$ olur ve iki karmaşık kökün büyüklüğü $\sqrt{2/11} \approx 0.426$'dır. Katı problemler için yazılan kodların 5. ya da 6. mertebede durmasının nedeni budur.

::: figure fig:lmm-bdf-roots {fig=c1-lmm-bdf-roots width=0.75}
BDF1-BDF8 için, 1 dışındaki $\rho$ köklerinin en büyük büyüklüğünün adım sayısı $k$'ye göre grafiği. Değerler BDF1 için 0'dan BDF6 için $0.863$'e yükselir ve $k = 7$'de $1.022$ ile birim çemberi (kesikli çizgi) aşar; $k = 7$ ve $8$ noktaları vurgulu gösterilmiştir.
:::

::: check chk:lmm-first-barrier
1. Sıfır kararlı, 3 adımlı bir açık yöntemin ve bir kapalı yöntemin en yüksek mertebesi kaçtır?
2. Yukarıdaki iki adımlı ailede hangi $a$ değeri 2 adımlı Adams-Moulton yöntemini verir?
3. Sıfır kararlı, 3 adımlı bir yöntemin mertebesi 5 olabilir mi?
:::

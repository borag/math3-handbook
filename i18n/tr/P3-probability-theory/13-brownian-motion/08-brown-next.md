---
title: Sonraki adım
source: content/P3-probability-theory/13-brownian-motion/08-brown-next.md
source_hash: "5acebde1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:brown-scaling-walks kısmı, yeniden ölçeklenmiş yürüyüşlerin limitte Brown hareketinin sonlu boyutlu dağılımlarına sahip olduğunu gösterdi. @sec:brown-martingales kısmı, bunların maksimumlarının limitte $\lvert B_1 \rvert$ dağılımına sahip olduğunu gösterdi. İkisi de bütün yol hakkındaki tek bir teoremin gölgesidir. $\widetilde{W}_n$, $S_k / \sqrt{n}$ yürüyüşünün $k/n$ zamanlarındaki değerlerinin doğru parçalarıyla birleştirilmiş hâli olsun. Böylece $\widetilde{W}_n$, düzgün metrikle $C[0, 1]$ uzayında bir rastgele elemandır.

::: proposition prop:brown-donsker (Donsker değişmezlik ilkesi)
$\xi_1, \xi_2, \ldots$ bağımsız ve aynı dağılımlı olsun, beklenen değerleri $0$, varyansları $1$ olsun. O zaman $\widetilde{W}_n$'nin $C[0, 1]$ üzerindeki dağılımları, $C[0, 1]$ üzerindeki Wiener ölçüsüne zayıf yakınsar.
:::

Bunu ispatsız veriyoruz [@donsker1951; @billingsley1999, Teorem 8.2]. İspat, @prop:brown-walk-fdd önermesine sıkılığı ekler: $\widetilde{W}_n$'nin yolları, $n$'ye göre düzgün biçimde, çok fazla salınmamalıdır. Sonra Prokhorov teoremi (@thm:wconv-prokhorov) limiti verir. P4 bunu ispatlar.

Teorem, yürüyüş sonuçlarını Brown sonuçlarına ve tersine çevirir. $w \mapsto \max_{t \le 1} w(t)$ dönüşümü $C[0, 1]$ üzerinde süreklidir. Bu yüzden sürekli dönüşüm teoremi (@thm:wconv-mapping) gereğince $\max_{t \le 1} \widetilde{W}_n(t) = M_n / \sqrt{n}$, dağılımda $\max_{t \le 1} B_t$ değerine yakınsar. @eq:brown-walk-max-limit ile bu, @prop:brown-maximum önermesini $t = 1$ için ispatlar. Adın anlamı şudur: yürüyüşün bir fonksiyonelinin limiti, adımların dağılımına bağlı değildir. Bu yüzden onu, yansıma ilkesinin kesin olduğu basit yürüyüş için hesaplayabilir ve beklenen değeri $0$, varyansı $1$ olan herhangi bir adım dizisi için kullanabiliriz.

## Bölümün kullanıldığı yerler

- P4 Stokastik Süreçler, Brown hareketini başka yollarla da inşa eder ve güçlü Markov özelliğini, Blumenthal yasasını, yinelenmiş logaritma yasasını ve Donsker teoremini ispatlar. Sürekli zamanlı martingalleri, Lévy süreçlerini ve difüzyonları ele alır.
- Stokastik analiz @thm:brown-quadratic-variation ile başlar. Itô integrali $\int_0^t H_s \, dB_s$, artımların kareleri toplamı $t$ olduğu için bir $L^2$ limiti olarak vardır. Itô formülündeki $\frac12 f''(B_t) \, dt$ ek terimi de aynı nedenden gelir.
- P7 Matematiksel İstatistik, @sec:brown-simulation kısmındaki $B_t - tB_1$ Brown köprüsünü kullanır. $n$ örneğin ampirik dağılım fonksiyonu, merkezlenip $\sqrt{n}$ ile çarpılınca bir köprüye yakınsar. Kolmogorov-Smirnov testi, bu köprünün maksimumunun dağılımını kullanır.
- P8 Yüksek Boyutlu Olasılık, Gauss süreçlerinin supremumlarını inceler. @prop:brown-gaussian-tail ve @thm:brown-levy-construction ispatındaki sınır, çadırların tek bir düzeyi için bunu yapmıştı.
- N16 Ergodik Teori, @thm:brown-invariance teoremindeki, Wiener ölçüsünü koruyan kaydırmayı kullanır.

## Dönüm noktası yeniden

Bu cildin dönüm noktası, martingallerin düzgün integrallenebilirlikle yakınsamasıdır (@thm:mconv-ui). Brown hareketi, bir martingalin yakınsadığı ama $L^1$'de yakınsamadığı açık bir örnek verir. $\theta \ne 0$ sabit olsun ve $X_t = \exp(\theta B_t - \theta^2 t / 2)$ olsun. @prop:brown-martingales gereğince $X$ pozitif bir martingaldir ve her $t$ için $\mathbb{E} X_t = 1$'dir. @prop:brown-lln gereğince
$$ \theta B_t - \frac{\theta^2 t}{2} = t \Big( \theta \frac{B_t}{t} - \frac{\theta^2}{2} \Big) \to -\infty , $$
yani hemen hemen kesin olarak $X_t \to 0$ olur. Tam sayı zamanlarında $(X_n)$ pozitif bir martingaldir. @prop:mconv-supermartingale, böyle bir martingalin hemen hemen kesin yakınsadığını söyler ve burada limit $0$'dır. Limitin beklenen değeri $1$ değil $0$'dır, yani yakınsama $L^1$'de değildir. @thm:mconv-ui gereğince $(X_n)$ ailesi düzgün integrallenebilir değildir. $X_t$'nin kütlesinin çoğu, $B_t$'nin $\theta t$ civarında olduğu nadir yollarda durur. Orada $X_t$ değeri $e^{\theta^2 t / 2}$ kadar büyüktür.

@prop:brown-exit içindeki çıkış problemi, teoremin öbür yüzünü kullandı. Orada durdurulmuş $B_{\tau \wedge N}$ martingali sınırlıydı, dolayısıyla düzgün integrallenebilirdi ve isteğe bağlı durdurma $\tau$ için geçerliydi.

::: check chk:brown-next
1. $w \mapsto w(1)$ dönüşümü $C[0, 1]$ üzerinde sürekli midir? Donsker teoremi $\widetilde{W}_n(1)$ için ne söyler?
2. $\theta = 1$ için $\mathbb{P}(X_t \ge 1)$ değerini $\Phi$ cinsinden bulun ve $t \to \infty$ iken limitini bulun.
3. $w \mapsto \int_0^1 w(t) \, dt$ dönüşümü $C[0, 1]$ üzerinde sürekli midir? $\int_0^1 \widetilde{W}_n(t) \, dt$ ifadesinin limit dağılımı nedir?
:::

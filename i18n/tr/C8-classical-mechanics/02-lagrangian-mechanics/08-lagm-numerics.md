---
title: "Bir Lagranjiyen sistemi hesaplamak"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/08-lagm-numerics.md
source_hash: "358f2585"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sarkacın hareketi için bir formül vardır. Çift sarkaç için hesap yaparız ve enerji bize hesabın ne kadar iyi olduğunu söyler. Bu kısmın bütün programları `examples/C8/lagrange` Go paketindedir.

## Çift sarkaç

Bir Runge-Kutta yöntemini kullanmak için @prop:lagm-second-order-field önermesinin vektör alanı gerekir. Bu yüzden @eq:lagm-double-equations denklemlerini, @eq:lagm-double-matrix matrisinin tersiyle ivmelere göre çözeriz.

::: algorithm alg:lagm-double-pendulum (Çift sarkaç)
1. girdi: $y_0 = (\theta_1, \theta_2, v_1, v_2)$ başlangıcı, $h > 0$ adımı ve $N$ adım sayısı
2. $Z(\theta_1, \theta_2, v_1, v_2)$ alanını 3-6. adımlarla tanımlayın:
3. $\quad$ $s = \sin(\theta_1 - \theta_2)$ ve $c = \cos(\theta_1 - \theta_2)$ koyun
4. $\quad$ $r_1 = -sv_2^2 - 2\sin\theta_1$ ve $r_2 = sv_1^2 - \sin\theta_2$ koyun
5. $\quad$ $D = 2 - c^2$, $a_1 = (r_1 - cr_2)/D$ ve $a_2 = (2r_2 - cr_1)/D$ koyun
6. $\quad$ $(v_1, v_2, a_1, a_2)$'yi döndürün
7. $k = 0, \dots, N - 1$ için: $y' = Z(y)$ için @alg:foe-rk4 algoritmasının bir adımıyla $y_k$'den $y_{k+1}$'i hesaplayın
8. $y_0, \dots, y_N$'yi ve en büyük $\lvert E(y_k) - E(y_0)\rvert$'ı döndürün
:::

Burada $E = v_1^2 + \frac12v_2^2 + v_1v_2\cos(\theta_1 - \theta_2) - 2\cos\theta_1 - \cos\theta_2$, @ex:lagm-natural-energy örneğinin enerjisidir. 3-6. adımlar şu koddur; `y` önce iki açıyı, sonra iki hızı tutar.

```go file=examples/C8/lagrange/lagrange.go region=double
s, c := math.Sincos(y[0] - y[1])
r1 := -s*y[3]*y[3] - 2*math.Sin(y[0])
r2 := s*y[2]*y[2] - math.Sin(y[1])
d := 2 - c*c
return State{y[2], y[3], (r1 - c*r2) / d, (2*r2 - c*r1) / d}
```

::: example ex:lagm-energy-error (Enerji adımı denetler)
@fig:lagm-opening içindeki gibi, $\theta_1 = 2.5$, $\theta_2 = 2$'de durgun hâlden başlayın. $0 \le t \le 10$ üzerinde enerjinin en büyük hatası şudur:

| adım $h$ | $0.02$ | $0.01$ | $0.005$ |
| --- | --- | --- | --- |
| en büyük $\lvert E(t) - E(0)\rvert$ | $1.66 \times 10^{-5}$ | $1.11 \times 10^{-6}$ | $7.22 \times 10^{-8}$ |

Adımı yarıya indirmek hatayı $14.9$'a ve $15.4$'e böler; bunlar $2^4 = 16$'ya yakındır. Bu, yöntemin $4$ olan mertebesinin öngördüğüdür (@prop:dep-rk4-order). Alandaki yanlış bir işaret, küçülmeyen bir hata bırakırdı. @fig:lagm-energy-error hatayı zamana karşı gösteriyor.
:::

::: figure fig:lagm-energy-error {fig=c8-lagm-energy-error width=0.95}
Runge-Kutta yönteminin üç adımı için, çift sarkacın $t$ zamanına kadarki en büyük enerji hatası, 10'un kuvvetleri ölçeğinde. Adımın her yarıya inişi bütün eğriyi $16$'ya yakın bir çarpanla aşağı taşır.
:::

## Artık

Enerji bir sayıdır ve yanlış bir eğri onu koruyabilir. İkinci test, hesaplanan eğriyi Lagrange denklemlerine koyar. Yalnızca $L$ fonksiyonunu gerektirir, elle çıkarılmış denklemler gerektirmez, dolayısıyla denklemlerdeki yanlışları da bulur.

::: algorithm alg:lagm-residual (Lagrange denklemlerinin artığı)
1. girdi: bir $L(q, v)$ fonksiyonu, bir eğrinin, $h$ adımlı anlardaki $q_0, \dots, q_N$ noktaları ve küçük bir $\varepsilon > 0$
2. $k = 0, \dots, N - 1$ için:
3. $\quad$ $\bar{q}_k = \frac12(q_k + q_{k+1})$ ve $v_k = (q_{k+1} - q_k)/h$ koyun
4. $\quad$ $(\bar{q}_k, v_k)$'de $P_k \approx \partial L/\partial v$ ve $G_k \approx \partial L/\partial q$'yu $\varepsilon$ ile merkezî farklarla hesaplayın
5. $\quad$ $k \ge 1$ ise $r_k = (P_k - P_{k-1})/h - \frac12(G_k + G_{k-1})$ koyun
6. bütün $r_k$'lerin en büyük $\lvert r_k^i\rvert$ elemanını döndürün
:::

```go file=examples/C8/lagrange/lagrange.go region=residual
m, v := make([]float64, n), make([]float64, n)
for i := range m {
    m[i] = (q[k][i] + q[k+1][i]) / 2
    v[i] = (q[k+1][i] - q[k][i]) / h
}
now := append(partials(l, m, v, m, eps), partials(l, m, v, v, eps)...)
for i := 0; k > 0 && i < n; i++ {
    r := (now[n+i]-before[n+i])/h - (now[i]+before[i])/2
    worst = math.Max(worst, math.Abs(r))
}
before = now
```

Bütün farklar ve ortalamalar merkezîdir. Demek ki pürüzsüz bir eğri için $r_k$, @eq:lagm-lagrange denkleminin $t_k$'deki sol tarafı eksi sağ tarafından $O(h^2)$ artı $\varepsilon$'lu farkların hatası kadar ayrılır. Genliği $\pi/2$ olan kesin sarkaç hareketi için, $h = 10^{-3}$ ve $\varepsilon = 10^{-4}$ ile artık $1.3 \times 10^{-7}$'dir. $\frac{\pi}{2}\cos t$ eğrisi bir hareket değildir ve artığı $0.57$'dir. Hesaplanan çift sarkaç için artık $h = 0.01$'de $0.0079$, $h = 0.005$'te ise bunun dörtte biri olan $0.0020$'dir.

## Birbirinden ayrılan iki hareket

::: example ex:lagm-chaos ($10^{-8}$ büyüklüğünde bir fark)
İkinci bir çift sarkacı $\theta_1 = 2.5 + 10^{-8}$, $\theta_2 = 2$'de durgun hâlden başlatın. @fig:lagm-chaos iki hareketi de gösteriyor. Uzun süre onları birbirinden ayıramazsınız, ama uzaklıkları her zaman biriminde kabaca sabit bir çarpanla büyür. $t = 20.5$'te $10^{-2}$'yi, yani başlangıçtakinin bir milyon katını geçer. Az sonra iki sarkacın ortak hiçbir yanı kalmaz. $0.01$, $0.005$ ve $0.001$ adımları $0.01$ duyarlıkla aynı zamanı verir.
:::

::: figure fig:lagm-chaos {fig=c8-lagm-chaos width=1.0}
Başlangıçları $\theta_1$'de $10^{-8}$ kadar farklı olan iki çift sarkaç. (a) İkisinin $\theta_2$ açısı, zamana karşı. (b) İki açı çiftinin uzaklığı, 10'un kuvvetleri ölçeğinde. Kesikli çizgi $10^{-2}$'dir.
:::

Bu, @def:dep-sensitive tanımının betimlediği davranıştır: her başlangıcın yakınında, hareketleri sabit bir uzaklığa ulaşan başlangıçlar vardır. Resim bir ispat değil, bir deneydir. Neyi hesaplayabileceğimizi de sınırlar. $10^{-16}$ dolayındaki bir yuvarlama hatası aynı biçimde büyür, dolayısıyla bir süre sonra hesaplanan hareket, yazdığınız başlangıcın hareketi değildir. $\theta_1 = \theta_2 = 1$'de durgun hâlden başlayınca iki hareket birlikte kalır: uzaklık $t = 40$'ta hâlâ $10^{-2}$'nin altındadır. Demek ki bir sistemde düzenli ve düzensiz hareketler yan yana bulunur. Bu cildin son bölümleri buna geri döner.

::: pitfall pit:lagm-energy-check (Küçük bir enerji hatası küçük bir hata demek değildir)
@ex:lagm-chaos örneğinin hesabında enerji hatası, iki hareket ayrıldıktan sonra da çok küçük kalır. İkisi de enerjiyi korur ve en çok biri istediğiniz harekettir. Enerji, yöntemin adımını test eder. Enerji yüzeyi üzerindeki konumu test etmez.
:::

::: check chk:lagm-numerics
1. @alg:lagm-double-pendulum algoritmasının 5. adımını kontrol edin: $(a_1, a_2)$'nin @eq:lagm-double-equations denklemlerini çözdüğünü gösterin.
2. $L = \frac12v^2$ için @alg:lagm-residual, $q_0, q_1, q_2$ üç noktasından ne hesaplar?
3. @ex:lagm-chaos örneğinde uzaklık $20.5$ sürede $10^{-8}$'den $10^{-2}$'ye büyür. Bu gidişle $10^{-16}$'lık bir hata $10^{-2}$'ye ne zaman ulaşırdı?
:::

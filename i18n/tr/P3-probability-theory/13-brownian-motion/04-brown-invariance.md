---
title: Ölçekleme ve diğer simetriler
source: content/P3-probability-theory/13-brownian-motion/04-brown-invariance.md
source_hash: "eba0e5e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Brown yolunun yalnızca $[0, \frac1{16}]$ penceresindeki parçasını alın, zamanı $16$ kat, uzayı $\sqrt{16} = 4$ kat uzatın. @fig:brown-scaling bunu numpy tohumu $4$ ile yapar. Uzatılan parça, $[0, 1]$ üzerinde yeni bir Brown yolu gibi görünür: hangi panelin yakınlaştırma olduğunu söyleyen hiçbir özellik yoktur.

::: figure fig:brown-scaling {fig=p3-brown-scaling width=1.0 panels=2}
Brown ölçeklemesi, numpy tohumu $4$ ile. (a) $[0, 1]$ üzerinde, Lévy inşasıyla $16$ düzeyinde üretilen ve $2^{-10}$ inceliğinde çizilen bir $B$ yolu; $[0, \frac1{16}]$ penceresi gölgelidir. (b) $[0, 1]$ üzerinde yeniden ölçeklenmiş $4 B_{t/16}$ kopyası. Çizilen iki yolun da artımlarının kareleri toplamı $1$'den $0.15$'ten az farklıdır; @sec:brown-paths kısmı bunu $[0, 1]$ üzerindeki her Brown yolu için öngörür.
:::

İlk araç, $B_t$ için bir büyük sayılar yasasıdır. Yolun maksimumu için bir sınır da verir ve bu sınırı sonra yeniden kullanırız.

::: proposition prop:brown-lln (Büyük sayılar yasası)
$B$ bir Brown hareketi olsun. O zaman her $T > 0$ için
$$ \mathbb{E}\Big[\sup_{s \le T} B_s^2\Big] \le 4T , $$ {#eq:brown-doob}
ve $t \to \infty$ iken hemen hemen kesin olarak $B_t / t \to 0$ olur.
:::

::: proof
$j$'yi sabitleyin. $B(kT 2^{-j})$, $k = 0, \ldots, 2^j$, değerleri bir martingal oluşturur, çünkü artımları bağımsızdır ve ortalamaları $0$'dır. Doob $L^2$ eşitsizliği (@thm:mart-doob-lp, $p = 2$ ile) $\mathbb{E}\big[\max_k B(kT 2^{-j})^2\big] \le 4 \, \mathbb{E}[B_T^2] = 4T$ eşitsizliğini verir. $j$ büyüdükçe maksimum artar ve yolların sürekliliği nedeniyle limiti $\sup_{s \le T} B_s^2$ olur. Monoton yakınsaklık teoremi (N6, @thm:mct-monotone) @eq:brown-doob eşitsizliğini verir.

$B_n - B_{n-1}$ artımları bağımsız $N(0, 1)$ değişkenleridir, bu yüzden güçlü yasa (@thm:slaw-kolmogorov) gereğince hemen hemen kesin olarak $B_n / n \to 0$ olur. $R_n = \sup_{0 \le s \le 1} \lvert B_{n+s} - B_n \rvert$ olsun. $(B_{n+s} - B_n)_{s \ge 0}$ süreci, dağılımları $N(0, \cdot)$ olan bağımsız artımlara sahiptir, bu yüzden @prop:brown-increments gereğince bir Brown hareketidir. @eq:brown-doob eşitsizliğinden $\mathbb{E} R_n^2 \le 4$ bulunur. $\varepsilon > 0$ için Chebyshev eşitsizliği $\mathbb{P}(R_n > \varepsilon n) \le 4 / (\varepsilon^2 n^2)$ verir ve bu sayıların toplamı sonludur. Borel ve Cantelli lemması gereğince hemen hemen kesin olarak $R_n / n \to 0$ olur. $n \le t < n + 1$ için
$$ \Big\lvert \frac{B_t}{t} \Big\rvert \le \frac{\lvert B_n \rvert + R_n}{n} \to 0 . $$
:::

## Değişmezlik teoremi

::: theorem thm:brown-invariance (Brown hareketinin değişmezliği)
$B$ bir Brown hareketi olsun. O zaman aşağıdakilerin her biri bir Brown hareketidir.

1. Simetri: $(-B_t)_{t \ge 0}$.
2. Ölçekleme: her $c > 0$ için $(c^{-1/2} B_{ct})_{t \ge 0}$.
3. Kaydırma: her $s \ge 0$ için $(B_{s+t} - B_s)_{t \ge 0}$. Bu süreç $\mathcal{F}_s = \sigma(B_u : u \le s)$'den bağımsızdır.
4. Zaman terslemesi: $X_0 = 0$ ve $t > 0$ için $X_t = t B_{1/t}$.
:::

::: proof
Her durumda yeni aile, $B$'nin sonlu sayıda zamandaki değerlerinin doğrusal bir görüntüsüdür, bu yüzden ortalaması $0$ olan bir Gauss sürecidir. Kovaryansları ve yolları kontrol ederiz.

1. Kovaryans değişmez ve yollar süreklidir.
2. $c^{-1} \min(cs, ct) = \min(s, t)$ ve yollar süreklidir.
3. $\min(s + t, s + u) - s - s + s = \min(t, u)$ ve yollar süreklidir. $u \le s$ ve $t \ge 0$ için $\operatorname{Cov}(B_u, B_{s+t} - B_s) = u - u = 0$ olur. Bu yüzden $u_1, \ldots, u_m \le s$ ve $t_1, \ldots, t_l$ için $(B_{u_i})$ ve $(B_{s + t_j} - B_s)$ vektörleri @prop:lind-uncorrelated-independent gereğince bağımsızdır. Bu tür sonlu ailelerin olayları, $\mathcal{F}_s$'yi ve kaydırılmış sürecin σ-cebirini üreten π-sistemleri oluşturur. @thm:indep-pi-system bağımsızlığı verir.
4. $s, t > 0$ için $st \min(1/s, 1/t) = st / \max(s, t) = \min(s, t)$. Yol $t > 0$ için süreklidir. $0$ noktasında $u = 1/t$ alın: o zaman $X_t = B_u / u$ olur ve @prop:brown-lln gereğince $t \to 0$ iken hemen hemen kesin olarak $0$'a yakınsar.
:::

Teoremin 2. maddesine **Brown ölçeklemesi** (Brownian scaling) denir; @fig:brown-scaling içindeki resmin arkasındaki olgu budur. Uzun zamanlarla ilgili soruları $[0, 1]$ üzerindeki sorulara çevirir. Örneğin $M_t = \max_{s \le t} B_s$ olsun. O zaman $M_t = \sqrt{t} \max_{s \le 1} t^{-1/2} B_{ts}$ olur ve son maksimum, $[0, 1]$ üzerindeki bir Brown hareketinin maksimumudur. Böylece
$$ \mathbb{P}(M_t \ge a) = \mathbb{P}\big(M_1 \ge a / \sqrt{t}\big) . $$ {#eq:brown-max-scaling}
Aynı biçimde, $a > 0$ düzeyine ilk varış zamanı $\tau_a = \inf\{t : B_t = a\}$, $a^2 \tau_1$ ile aynı dağılıma sahiptir. İki kat uzaktaki bir düzeye ulaşmak dört kat uzun sürer.

Teoremin 3. maddesi, yolun her sabit $s$ zamanında yeniden başladığını söyler. Bu, zayıf Markov özelliğidir ve Mathlib'de `IsPreBrownianReal.indepFun_shift` olarak vardır. Durma zamanlarındaki güçlü Markov özelliği daha çok emek ister ve P4'e aittir.

Zaman terslemesi, $B$'nin $t = 0$ yakınındaki davranışını $t = \infty$ yakınındaki davranışına ve tersine taşır. Böylece küçük zamanlarla ilgili soruların yanıtı sıfır-bir türündendir.

::: proposition prop:brown-blumenthal (Blumenthal sıfır-bir yasası)
$\mathcal{F}_{0+} = \bigcap_{t > 0} \sigma(B_s : s \le t)$ olsun. $\mathcal{F}_{0+}$ içindeki her olayın olasılığı $0$ ya da $1$'dir.
:::

Bunu burada ispatlamıyoruz. İspat, $0+$ zamanında Markov özelliğini kullanır ve P4'tedir [@morters2010, Teorem 2.7]. Bağımsız değişkenlerle ilgili Kolmogorov sıfır-bir yasasıyla (@thm:indep-kolmogorov-01) karşılaştırın.

İşte bir kullanım. $\tau = \inf\{t > 0 : B_t > 0\}$ olsun. Her $t > 0$ için $\mathbb{P}(\tau \le t) \ge \mathbb{P}(B_t > 0) = \frac12$ olur. Böylece $\mathbb{P}(\tau = 0) = \lim_n \mathbb{P}(\tau \le 1/n) \ge \frac12$ olur. $\{\tau = 0\}$ olayı $\mathcal{F}_{0+}$ içindedir, bu yüzden olasılığı $1$'dir. Simetri gereğince yol, $0$'a istenildiği kadar yakın zamanlarda negatiftir de. Pozitif ve negatif bir değer arasında yolun bir sıfırı vardır, bu yüzden $B$'nin her $(0, \varepsilon)$ aralığında hemen hemen kesin olarak sonsuz sayıda sıfırı vardır.

::: check chk:brown-invariance
1. $2 B_{t/4}$ dağılımını ve $B_{9} - B_{5}$ dağılımını bulun.
2. @eq:brown-max-scaling eşitliğini kullanarak $\mathbb{P}(M_4 \ge 2)$ ile $\mathbb{P}(M_1 \ge 1)$ değerlerini karşılaştırın.
3. $(B_{2t} - B_t)_{t \ge 0}$ bir Brown hareketi midir? $\operatorname{Var}(B_{2t} - B_t)$ değerini ve $s$ ile $t$ zamanlarındaki kovaryansını bulun.
:::

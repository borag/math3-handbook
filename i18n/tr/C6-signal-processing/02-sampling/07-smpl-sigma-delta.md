---
title: "Tek bir bit yeter"
source: content/C6-signal-processing/02-sampling/07-smpl-sigma-delta.md
source_hash: "84e58715"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bitlik bir niceleyici yalnızca iki değer bilir: $1$ ve $-1$. Yine de örnek başına tek bit kullanan iyi dönüştürücüler vardır. Bunlar büyük bir çarpanla aşırı örnekleme yapar ve hatalarını hatırlarlar.

## Hatayı ileri taşımak

Bir arkadaşınıza her gün $0.4$ madenî para borçlanıyorsunuz ve elinizde yalnızca bölünmemiş madenî paralar var. Borç en az $0$ ise bir para ödersiniz, değilse bir parayı geri alırsınız. Hiçbir gün hesap tam tutmaz, ama borç hiçbir zaman büyük olmaz, dolayısıyla birçok gün üzerinden ortalama $0.4$'tür. Bir [[sigma-delta-modulation|sigma-delta dönüştürücü]] bir sinyalin örnekleriyle aynı şeyi yapar.

::: definition def:smpl-sigma-delta (Sigma-delta dönüştürücü)
$x$, $|x[n]| \le 1$ olan gerçek bir sinyal olsun. Ondan $q[n] \in \{1, -1\}$ bitlerini, durum denen ve sürekli güncellenen bir $u[n]$ hatasıyla, aşağıdaki kurala göre üreten yönteme **sigma-delta modülasyonu** (sigma-delta modulation) denir:
$$ q[n] = \begin{cases} 1 & \text{eğer } u[n-1] + x[n] \ge 0 , \\ -1 & \text{eğer } u[n-1] + x[n] < 0 , \end{cases} \qquad u[n] = u[n-1] + x[n] - q[n] . $$ {#eq:smpl-sigma-delta}
:::

::: lean def:smpl-sigma-delta
:::

::: example ex:smpl-sigma-delta-constant (0.4 sabiti)
Bütün $n$'ler için $x[n] = 0.4$ ve durum $u[0] = 0$ olsun. İlk on adım şunlardır:

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $q[n]$ | 1 | -1 | 1 | 1 | 1 | -1 | 1 | 1 | -1 | 1 |
| $u[n]$ | -0.6 | 0.8 | 0.2 | -0.4 | -1 | 0.4 | -0.2 | -0.8 | 0.6 | 0 |

Bitlerin ortalaması $\frac{7 - 3}{10} = 0.4$, yani tam olarak girdidir. Durum yine $0$'dır, dolayısıyla bundan sonra on bit yinelenir.
:::

Durum $[-1, 1]$'den hiç çıkmadı. Bu bir rastlantı değildir.

::: lemma lem:smpl-sigma-delta-state (Durum küçük kalır)
Bütün $n$ tam sayıları için $|x[n]| \le 1$ ve $|u[0]| \le 1$ olsun.

1. $n = 1, 2, 3, \dots$ için @eq:smpl-sigma-delta kuralı, bütün $n \ge 0$'lar için $|u[n]| \le 1$ verir.
2. Bütün $n \le 0$'lar için de, $|u[n]| \le 1$ ve $u[n] = u[n-1] + x[n] - q[n]$ olan $q[n]$ bitleri ve $u[n]$ durumları vardır.
:::

::: lean lem:smpl-sigma-delta-state
:::

$0 \le u[n-1] + x[n] \le 2$ ise $1$ çıkarırız, $-2 \le u[n-1] + x[n] < 0$ ise $1$ ekleriz. İkisi de $[-1, 1]$'e düşer. Madde 2 için kuralı zamanda geriye doğru çalıştırırız. @exr:smpl-sigma-delta-state ispatı ister.

## Bitleri filtrelemek

$x[n] - q[n] = u[n] - u[n-1]$ farklarını $L$ örneklik bir blok üzerinden toplayın. Durumlar çiftler hâlinde birbirini götürür ve toplamın büyüklüğü en çok $2$'dir. Demek ki bitlerin ortalaması sinyalin ortalamasından en çok $\frac2L$ kadar farklıdır. Alçak geçiren bir filtre pürüzsüz bir ortalamadır ve aynı işi yapar. Bir sonraki teorem, @prop:smpl-fast-kernel önermesindeki gibi bir çekirdek kullanır.

::: theorem thm:smpl-sigma-delta (Filtrelenmiş bitlerin hatası) {lean="none: the error bound for the filtered bits needs the sampling formula with a smooth kernel and a summation by parts against the bounded state, which has no short proof from Mathlib"}
$g_1$, $\mathbb{R}$ üzerinde sürekli türevlenebilir bir fonksiyon olsun; $g_1$ ve $g_1'$ integrallenebilir, $|\xi| \le \frac12$ için $\hat g_1(\xi) = 1$ ve $|\xi| \ge \frac32$ için $\hat g_1(\xi) = 0$ olsun. $f$ gerçek, sürekli ve $[-\frac W2, \frac W2]$'ye bant sınırlı olsun ve $\lambda \ge 2$ ile $F = \lambda W$ olsun. $x[n] = f(\frac nF)$ örnekleri $|x[n]| \le 1$ koşulunu sağlasın; $q[n]$ bitleri ve $u[n]$ durumları bütün $n \in \mathbb{Z}$'ler için @lem:smpl-sigma-delta-state lemmasındaki gibi olsun. O zaman her gerçek $t$ için şu geçerlidir:
$$ \Big| f(t) - \frac1\lambda \sum_n q[n]\, g_1\Big( Wt - \frac n\lambda \Big) \Big| \le \frac C\lambda \quad \text{şununla: } C = \int_{-\infty}^{\infty} |g_1'(s)| \, ds . $$ {#eq:smpl-sigma-delta-error}
:::

::: proof
$g(t) = W g_1(Wt)$ olsun. O zaman $\hat g(\xi) = \hat g_1(\frac \xi W)$, $|\xi| \le \frac W2$ için $1$ ve $|\xi| \ge \frac{3W}{2}$ için $0$'dır. $\lambda \ge 2$ olduğundan $F - \frac W2 \ge \frac{3W}{2}$'dir, dolayısıyla $g$, @prop:smpl-fast-kernel için bir çekirdektir. $G_n = g_1(Wt - \frac n\lambda)$ yazın. O zaman @eq:smpl-kernel-series, $f(t) = \frac1\lambda \sum_n x[n]\, G_n$ olduğunu söyler.

$I_n$, $Wt - \frac{n+1}{\lambda}$ ile $Wt - \frac n\lambda$ arasındaki aralık olsun. $G_n$'yi $g_1$'in $I_n$ üzerindeki ortalamasıyla karşılaştırın. Bu, $\sum_n |G_n| \le \lambda \int |g_1| + \int |g_1'| < \infty$ verir, dolayısıyla aşağıdaki seriler mutlak yakınsar. @eq:smpl-sigma-delta gereğince hata, $\frac1\lambda \sum_n (u[n] - u[n-1])\, G_n$'nin büyüklüğüdür. $u[n-1]\, G_n$'nin toplamında indisi bir kaydırın. O zaman hata, $\frac1\lambda \sum_n u[n]\, (G_n - G_{n+1})$'in büyüklüğüdür. Şimdi $|u[n]| \le 1$'dir ve $|G_n - G_{n+1}|$ en çok $|g_1'|$'nün $I_n$ üzerindeki integralidir. Bu aralıklar doğruyu bir kez örter, dolayısıyla integrallerin toplamı $C$'dir.
:::

Sabit çekirdeğe bağlıdır, başka hiçbir şeye bağlı değildir. $g_1(s) = 2 \operatorname{sinc}(2s) \operatorname{sinc}(s)$ çekirdeğini kullanıyoruz; bu, $W = 1$ ve $F = 2$ için @prop:smpl-fast-kernel önermesinin 2. maddesidir. $g_1$ ve $g_1'$'nün ikisi de $\frac{1}{s^2}$ gibi azalır, dolayısıyla integrallenebilirdir. Sayısal bir integral $C = 5.298$ verir.

::: algorithm alg:smpl-sigma-delta (Bitlere dönüştürme ve geri dönüş)
1. girdi: Nyquist hızının $\lambda \ge 2$ katında alınmış, $|x[n]| \le 1$ olan $x[n]$ örnekleri ve $|u| \le 1$ olan bir $u$ durumu.
2. Sırayla her $n$ için $v = u + x[n]$ değerini hesaplayın, $q[n]$ onun işareti olsun ($v = 0$ için $1$) ve $u$'nun yerine $v - q[n]$ koyun.
3. $t$ zamanındaki sinyali elde etmek için $q[n]\, g_1(Wt - \frac n\lambda)$ sayılarını toplayın ve $\lambda$'ya bölün.
4. çıktı: bitler ve hatası en çok $\frac C\lambda$ artı toplamın dışarıda bırakılan parçası olan değerler.
:::

```go file=examples/C6/sampling/sigmadelta.go region=sigmadelta
q = make([]float64, len(f))
u = make([]float64, len(f))
state := u0
for n, x := range f {
    v := state + x
    q[n] = 1
    if v < 0 {
        q[n] = -1
    }
    state = v - q[n]
    u[n] = state
}
return q, u
```

@fig:smpl-sigma-delta içindeki resim yöntemi, $[-\frac12, \frac12]$'ye bant sınırlı olan ve $|f| < 0.82$ sağlayan $f(t) = 0.8 \operatorname{sinc}(t) - 0.5 \operatorname{sinc}(t - 2)$ fonksiyonu üzerinde gösterir. Programımız onu $[-30, 30]$ üzerinde $\lambda$ hızında örnekler, $t = -30$'da $0$ durumuyla başlar ve $[-4, 4]$ üzerindeki en büyük hatayı ölçer:

| $\lambda$ | 8 | 16 | 32 | 64 | 128 |
| --- | --- | --- | --- | --- | --- |
| en büyük hata | 0.2126 | 0.0832 | 0.0264 | 0.0081 | 0.0051 |
| $C/\lambda$ sınırı | 0.6623 | 0.3311 | 0.1656 | 0.0828 | 0.0414 |

Hatalar sınırın epeyce altındadır, çünkü durumlar sık sık işaret değiştirir ve hatanın büyük bölümü birbirini götürür.

::: figure fig:smpl-sigma-delta {fig=c6-smpl-sigma-delta width=0.95}
(a) $f$ fonksiyonu ve $\lambda = 16$'daki örneklerinin, $1$ ve $-1$'de noktalar olarak çizilmiş bitleri. (b) Fonksiyon (kesikli) ve filtrelenmiş bitler (düz).
:::

## Belleğin kazandırdığı

@thm:smpl-dither teoremindeki gibi beyaz gürültü, enerjisini $\frac F2$'ye kadar bütün frekanslara eşit yayar. Bir filtre bunların $\frac1\lambda$ kadarını tutar, dolayısıyla gürültünün genliği $\frac{1}{\sqrt\lambda}$ gibi azalır. Sigma-delta dönüştürücü tek bitle $\frac1\lambda$'ya ulaşır. $u[n] - u[n-1]$ hatasının spektrumu, $u$'nunki çarpı $1 - e^{-i\omega}$'dır; bu çarpan, sinyalin bulunduğu alçak frekanslarda küçüktür. İkinci bir durum $(1 - e^{-i\omega})^2$ çarpanını ve $\lambda^{-2}$ mertebesinde bir hatayı verir (@exr:smpl-second-order).

::: pitfall pit:smpl-idle-tones
Bir sigma-delta dönüştürücünün hatası rastgele değildir. $0.4$ sabiti için bitler $10$ adım sonra yinelenir, dolayısıyla $\frac{F}{10}$'da bir ton içerirler. Başka sabitler, filtrenin gidermediği alçak frekanslarda tonlar verir.
:::

::: check chk:smpl-sigma-delta
1. $u[0] = 0$ ile $\frac12$ sabiti için ilk sekiz biti hesaplayın. Ortalamaları nedir?
2. Bütün $n$'ler için $x[n] = 1.1$ ise lemma neden bozulur?
:::

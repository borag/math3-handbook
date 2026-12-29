---
title: Gama fonksiyonunun hesaplanması
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/09-gmfn-computing.md
source_hash: "96704c3b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Programlara karmaşık noktalarda, 15 doğru basamakla ve kısa sürede $\Gamma$ gerekir. Bu kısımda üç yöntem vardır. Burada $n$, *iş* miktarıdır: çarpanların, terimlerin veya düğümlerin sayısı.

## Sınırlar ve öteleme

**A. Gauss kesri.** @eq:gz-gauss gereğince kutup olmayan her $z$ için $L_n(z) \to \Gamma(z)$'dir. Gerçek $x > 0$ için @exr:gmfn-gauss-error alıştırması $\Gamma(x) = L_n(x) \big( 1 + \frac{x(x + 1)}{2n} + O(n^{-2}) \big)$ olduğunu gösterir. Demek ki hata yalnızca $\frac1n$ mertebesindedir. Bir basamak daha elde etmek için on kat iş gerekir.

**B. Bir öteleme ve bir kuvvet serisi.** $\operatorname{Log} \Gamma$ fonksiyonunun $c$ tam sayısında, yarıçapı $c$ olan @eq:gmfn-taylor-integer kuvvet serisi vardır. $c$, $w$'ye göre büyükse seri hızlı yakınsar. Her $z$'yi @eq:gmfn-log-gamma-shift ile $m$ adım sağa taşıyabiliriz. $z \in \mathbb{C} \setminus (-\infty, 0]$, $m + \operatorname{Re} z > 0$ olan bir $m \ge 0$ tam sayısı, $c = m + \lceil \operatorname{Re} z \rceil$ ve $w = z + m - c$ için
$$ \operatorname{Log} \Gamma(z) = \operatorname{Log} \Gamma(c + w) - \sum_{j=0}^{m-1} \operatorname{Log}(z + j) . $$ {#eq:gmfn-shift-method}
Burada $-1 < \operatorname{Re} w \le 0$ ve $\operatorname{Im} w = \operatorname{Im} z$'dir. Seri için $|w| < c$ gerekir. $k$ numaralı terimi $T_k(c) = \sum_{j \ge c} j^{-k}$ sayısını içerir. $k \ge 2$ ve $c \ge 2$ için, $x^{-k}$'nin $(c - 1, \infty)$ üzerindeki integraliyle bir karşılaştırma şunu verir:
$$ T_k(c) \le \frac{(c - 1)^{1-k}}{k - 1} , \qquad \Big| \sum_{k > K} \frac{(-1)^k w^k}{k} T_k(c) \Big| \le \frac{c - 1}{K^2} \cdot \frac{q^{K+1}}{1 - q} \quad \text{şu koşulla: } q = \frac{|w|}{c - 1} < 1 . $$ {#eq:gmfn-shift-error}
$m$ ve $K$, $\frac n2$ büyüklüğündeyken $q$ sayısı $\frac{|w|}{n}$ mertebesindedir, dolayısıyla hata her geometrik diziden daha hızlı azalır. $T_k(c)$ sayıları $w$'ye bağlı değildir. Bir program onları bir kez hesaplar.

::: algorithm alg:gmfn-shift (Bir öteleme ve bir kuvvet serisiyle Log Γ)
**Girdi:** $z \in \mathbb{C} \setminus (-\infty, 0]$ ve $m + \operatorname{Re} z > 0$ olan $m \ge 0$, $K \ge 2$ tam sayıları; adım 1'deki $c$ ve $w$ sayıları için $c \ge 2$ ve $|w| < c - 1$ olmalıdır.

**Çıktı:** $\operatorname{Log} \Gamma(z)$'nin, hatası @eq:gmfn-shift-error içinde verilen bir yaklaşık değeri.

1. $c = m + \lceil \operatorname{Re} z \rceil$ ve $w = z + m - c$ olsun.
2. $s = \ln (c - 1)! + (H_{c-1} - \gamma) w$ olsun.
3. $k = 2, \dots, K$ için $s$'ye $\frac{(-1)^k w^k}{k} T_k(c)$ ekleyin.
4. $j = 0, \dots, m - 1$ için $s$'den $\operatorname{Log}(z + j)$ çıkarın.
5. $s$ döndürün.
:::

```go file=examples/N23/gammafn/gammafn.go region=shift
c := m + int(math.Ceil(real(z)))
w := z + complex(float64(m-c), 0)
sum, harmonic := complex(0, 0), 0.0
for j := 1; j < c; j++ {
    sum += complex(math.Log(float64(j)), 0)
    harmonic += 1 / float64(j)
}
sum += complex(harmonic-Euler, 0) * w
power := w
for k := 2; k <= K; k++ {
    power *= -w
    sum -= power * complex(tail(k, c)/float64(k), 0)
}
for j := 0; j < m; j++ {
    sum -= cmplx.Log(z + complex(float64(j), 0))
}
return sum
```

Seriyi terim terim türevlersek aynı program $\psi(z)$'yi verir. Bu, paketin `Digamma` fonksiyonudur.

## Kontur

**C. Bir parabol üzerinde yamuk kuralı.** @eq:gmfn-parabola integralinin integrandı holomorftur ve $e^{-\mu u^2}$ gibi azalır. Onun yerine, çift bir $n$ sayısı için $n$ tane $u_k = (k + \frac12) h$, $-\frac n2 \le k < \frac n2$ düğümü üzerinden, adımı $h$ olan bir toplam koyarız:
$$ \frac{1}{\Gamma(z)} \approx \frac{h \, \mu^{1-z}}{\pi} \sum_{k=-n/2}^{n/2-1} e^{\mu (1 + iu_k)^2} (1 + iu_k)^{1 - 2z} . $$ {#eq:gmfn-contour-rule}

```go file=examples/N23/gammafn/gammafn.go region=contour
sum := complex(0, 0)
for k := -n / 2; k < n/2; k++ {
    s := complex(1, (float64(k)+0.5)*h)
    sum += cmplx.Exp(complex(mu, 0)*s*s) * cmplx.Pow(s, 1-2*z)
}
return cmplx.Pow(complex(mu, 0), 1-z) * sum * complex(h/math.Pi, 0)
```

Toplamın iki parametresi vardır. Sabit bir $\mu$ ve küçük bir $h$ için kural doğru sonuç verir, ama düğümler $e^{\mu(1 - u^2)}$'nin küçük olduğu noktalara ulaşmalıdır. Gerçek eksene yakın $z$ için $\mu = \frac{\pi n}{24}$ ve $h = \frac6n$ iyi bir seçimdir. O zaman son düğüm $u = 3$'e yakındır ve orada üstel çarpanın modülü $e^{-8\mu} = e^{-\pi n/3}$'tür. $n = 24$ için bu, $\mu = \pi$ ve $h = \frac14$ demektir ve kural $1/\Gamma(\frac12)$'yi $7.1 \cdot 10^{-12}$ hatayla verir. Karmaşık $z$ için başka değerler daha iyidir. $z = 2 + 3i$ ve 24 düğüm için bu iki değer $2.2 \cdot 10^{-7}$ mutlak hatasını verir, $\mu = 5.45$ ve $h = 0.185$ ise $8.0 \cdot 10^{-12}$ verir. Ağırlıkları eşit olan bir kuralın burada neden bu kadar doğru sonuç verdiği @sec:eums-trapezoid kısmının konusudur. Schmelzer ve Trefethen bu türden birkaç konturu karşılaştırır [@schmelzertrefethen2007].

Tablo, $\Gamma(2 + 3i) = -0.0823952727 + 0.0917742874 \, i$ değerinin, üç yöntem için çift duyarlıkta hesaplanmış bağıl hatasını gösterir. B yöntemi için $m = K = \frac n2$'dir. Yaklaşık $10^{-14}$'ün altındaki sayılar başlıca yuvarlama hatalarıdır ve programdan programa değişir. @fig:gmfn-errors aynı karşılaştırmayı 4'ten 40'a kadar olan çift $n$ sayıları için gösterir.

| $n$ | A: Gauss kesri | B: öteleme ve seri | C: kontur |
| --- | --- | --- | --- |
| 8 | $8.7 \cdot 10^{-1}$ | $1.2 \cdot 10^{-2}$ | $1.4 \cdot 10^{-1}$ |
| 16 | $4.6 \cdot 10^{-1}$ | $3.9 \cdot 10^{-6}$ | $7.2 \cdot 10^{-5}$ |
| 24 | $3.1 \cdot 10^{-1}$ | $2.6 \cdot 10^{-10}$ | $2.7 \cdot 10^{-8}$ |
| 32 | $2.4 \cdot 10^{-1}$ | $4.9 \cdot 10^{-15}$ | $8.6 \cdot 10^{-12}$ |
| 1000 | $7.6 \cdot 10^{-3}$ | | |

::: figure fig:gmfn-errors {fig=n23-gmfn-errors width=0.72}
Gauss kesri (A), kuvvet serili öteleme (B) ve kontur kuralı (C) için $\Gamma(2 + 3i)$'nin bağıl hatasının $\log_{10}$'u, $n$ iş miktarına karşı. Kesikli doğru, çift duyarlıklı bir bilgisayarın $10^{-16}$ yuvarlama hatasıdır.
:::

Her yöntemin kendi yeri vardır. A yöntemi sabit gerektirmez ve $0 < x \le 1$ için iki tarafta da ispatlanmış sınırları vardır. B yöntemi logaritmayı verir, dolayısıyla $\Gamma(z)$'nin bir bilgisayar sayısı için çok büyük veya çok küçük olduğu yerde de çalışır. C yöntemi sabitlerden oluşan bir tablo gerektirmez ve başka fonksiyonlar için az değişir. Sıradaki örnek böyle bir değişikliği gösterir.

::: example ex:gmfn-erfc-contour (Aynı kontur üzerinde tamamlayıcı hata fonksiyonu)
$x \ge 0$ için
$$ e^{x^2} \operatorname{erfc}(x) = \frac{1}{2\pi i} \int_H \frac{e^t}{\sqrt t \, (\sqrt t + x)} \, dt , $$ {#eq:gmfn-erfc-contour}
burada $H$, $0 < \delta < \frac\pi2$ olan bir $H_{r,\delta}$ Hankel konturu, $\sqrt t$ ise esas kareköktür. $\operatorname{Re} \sqrt t > 0$ olduğundan payda 0 değildir.

*İspat.* $G(x)$ sağ taraf olsun. $|\sqrt t + x| \ge \operatorname{Re} \sqrt t$ integrallenebilir bir sınır verdiğinden $G$, $x > 0$ için türevlenebilir ve $x \ge 0$ için süreklidir (@thm:mct-parameter-continuity ve @thm:mct-parameter-derivative). Birincisi, $G(0) = \frac{1}{2\pi i} \int_H \frac{e^t}{t} \, dt = \frac{1}{\Gamma(1)} = 1$'dir. İkincisi, $\frac{1}{\sqrt t + x}$'in $t$'ye göre türevi $-\frac{1}{2 \sqrt t (\sqrt t + x)^2}$'dir. Demek ki bir kısmi integrasyon şunu verir:
$$ G'(x) = -\frac{1}{2\pi i} \int_H \frac{e^t \, dt}{\sqrt t \, (\sqrt t + x)^2} = -\frac{2}{2\pi i} \int_H \frac{e^t}{\sqrt t + x} \, dt . $$
$\frac{1}{\sqrt t + x} = \frac{1}{\sqrt t} - \frac{x}{\sqrt t (\sqrt t + x)}$ ve $\frac{1}{\Gamma(1/2)} = \frac{1}{\sqrt\pi}$ ile bu, $G' = 2xG - \frac{2}{\sqrt\pi}$'dir. $e^{x^2} \operatorname{erfc}(x)$ fonksiyonu aynı denklemi sağlar ve 0'daki değeri 1'dir. Demek ki ikisi eşittir.

@eq:gmfn-erfc-contour eşitliğinin integrandı yarıklı düzlemde holomorftur. $\operatorname{Re} \sqrt t > 0$ ve $x \ge 0$ olduğundan $|\sqrt t + x| \ge |\sqrt t|$'dir, dolayısıyla integrandın modülü en çok $|e^t| / |t|$'dir. Buna göre @thm:gmfn-hankel ispatındaki yaylar üzerindeki integraller önceki gibi 0'a yakınsar ve $H$'nin yerine @ex:gmfn-parabola örneğindeki gibi bir parabol koyabiliriz. $t = \mu (1 + iu)^2$ parabolü üzerinde $\sqrt t = \sqrt\mu \, (1 + iu)$'dur ve integral $\frac{\sqrt\mu}{\pi} \int \frac{e^{\mu(1 + iu)^2}}{\sqrt\mu (1 + iu) + x} \, du$ biçimini alır. 32 düğümlü yamuk kuralı $\operatorname{erfc}(3) = 2.20904969986 \cdot 10^{-5}$ ve $\operatorname{erfc}(6) = 2.15197367125 \cdot 10^{-17}$ verir. $1 - \operatorname{erf}(6)$ bir bilgisayarda $0$ olduğu hâlde burada hiçbir basamak yitirilmez.
:::

::: pitfall pit:gmfn-log-branch (Log Γ, Γ'nın logaritması değildir)
Karmaşık düzlemde $\ln \Gamma$ için bir program $\operatorname{Log}(\Gamma(z))$'yi değil, $\operatorname{Log} \Gamma(z)$'yi döndürmelidir. $z = 1 + 5i$ için iki sayının farkı $2\pi i$'dir (@eq:gmfn-two-logs). Gerçek kısımlar eşittir ve $\exp$ ikisi için de aynı sayıyı verir. Demek ki yalnızca $\Gamma(z)$'ye bakan bir test hata bulmaz. Ama $\operatorname{Log} \Gamma(z) + \operatorname{Log} \Gamma(w) - \operatorname{Log} \Gamma(z + w)$ gibi bir toplam o zaman $2\pi i$'nin bir katı kadar yanlıştır ve $\Gamma(z)$'nin bir kuvveti, üzerinde $\Gamma(z)$'nin negatif olduğu bir eğri boyunca sıçrar. Bir programı, sanal kısmı büyük olan bir noktada @eq:gmfn-log-gamma-shift ile test edin.
:::

Paketin testleri kontur kuralını $z = \frac12$'de ve $z = 2 + 3i$'de kontrol eder. Birinci nokta yetmez, çünkü orada integrandda $(1 + iu)^0$ kuvveti vardır.

::: check chk:gmfn-computing
1. $z = \frac12$'de $10^{-6}$ bağıl hatası için A yöntemine kaç çarpan gerekir?
2. $z = 2 + 3i$ ile B yönteminde hangi $m$, $|w|/c = \frac{3}{10}$ verir?
3. $z$ gerçekse @eq:gmfn-contour-rule içinde $k$ ve $-k - 1$ düğümlerinin eşlenik terimler verdiğini gösterin. Bu nasıl yardımcı olur?
:::

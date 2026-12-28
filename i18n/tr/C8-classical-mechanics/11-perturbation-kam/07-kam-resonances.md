---
title: "Rezonanslar ve kaos"
source: content/C8-classical-mechanics/11-perturbation-kam/07-kam-resonances.md
source_hash: "05e8efbb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

KAM teoremi varlığını koruyan torlardan söz eder. Burada torların kırıldığı yerlere bakıyoruz. Her rezonansın yakınında sistem bir sarkaç gibi görünür ve sarkaç hasarın ne kadar büyük olduğunu gösterir.

## Bir sarkaç olarak rezonans

Bir $z \in \mathbb{Z}^n$, $z \ne 0$ vektörü için $\langle z, \nu(I_*)\rangle = 0$ olsun. $I_*$'ın yakınında $\psi = \langle z, \varphi\rangle$ açısı yavaştır. Açıların öteki bileşimleri hızlıdır ve ortalama alınınca $H_1$'in yalnızca $\psi$'ye bağlı terimleri kalır. Bunların en büyüğünü tutarız.

::: proposition prop:kam-resonance-pendulum (Bir rezonansın yakınında)
$\langle z, \nu(I_*)\rangle = 0$ olsun, $c \ne 0$ olsun ve şunlar alınsın:
$$ \bar H(\varphi, I) = H_0(I) + \varepsilon c\cos\langle z, \varphi\rangle , \qquad a = \Bigl\langle z, \frac{\partial^2H_0}{\partial I^2}(I_*)z\Bigr\rangle \ne 0 . $$ {#eq:kam-resonant}

1. $I = I_* + Jz$ doğrusu değişmezdir. Üzerinde $\psi = \langle z, \varphi\rangle$ ve $J$, şu fonksiyonla Hamilton denklemlerini sağlar:
$$ \mathcal{K}(\psi, J) = H_0(I_* + Jz) + \varepsilon c\cos\psi = H_0(I_*) + \tfrac12aJ^2 + \varepsilon c\cos\psi + O(J^3) . $$ {#eq:kam-pendulum}

2. Küçük $\varepsilon > 0$ için $J = 0$, $\cos\psi = -\operatorname{sign}(ac)$ noktası bir merkezdir. Etrafındaki küçük salınımların frekansı $\sqrt{\varepsilon\lvert ac\rvert}$'dir.
3. Küçük $\varepsilon > 0$ için eyer noktasından geçen ayırıcı eğri merkezi çevreler ve $J$'ye göre en büyük genişliği şudur:
$$ 4\sqrt{\varepsilon\Bigl\lvert\frac ca\Bigr\rvert} + O(\varepsilon) . $$ {#eq:kam-width}
:::

::: lean prop:kam-resonance-pendulum
:::

Bunu @exr:kam-resonance-pendulum alıştırmasında ispatlarsınız. Pertürbasyonun büyüklüğü $\varepsilon$ olduğu hâlde genişlik $\sqrt\varepsilon$ mertebesindedir. Demek ki bir rezonans, torları @eq:kam-trivial sınırından beklenenden çok daha kalın bir katmanda yok eder. Katmandaki hareket yavaştır: periyodu $1/\sqrt\varepsilon$ mertebesindedir.

Analitik bir $H_1$ için $c = c_z$ katsayıları $\lvert z\rvert$ ile üstel olarak azalır. Demek ki yüksek rezonansların katmanları incedir ve toplam büyüklükleri küçüktür. Bu, @thm:kam-kam teoreminin 2. iddiasıyla uyuşur.

::: example ex:kam-rotor-resonances (Rotorun adaları)
@eq:kam-rotor-hamiltonian içindeki darbelerin Fourier serisi $\sum_m\delta(t - m) = 1 + 2\sum_{m \ge 1}\cos 2\pi mt$'dir. Demek ki
$$ H = \frac{p^2}2 + K\sum_{m \in \mathbb{Z}}\cos(q - 2\pi mt) . $$ {#eq:kam-rotor-fourier}
Her terim, $a = 1$ ve $\varepsilon c = K$ ile, $p = 2\pi m$'de bir rezonanstır. Önerme $4\sqrt K$ genişliğini öngörür. Ana adayı $q = \pi$ doğrusu üzerinde ölçeriz:

| $K$ | 0.1 | 0.3 | 0.5 | 0.7 |
| --- | --- | --- | --- | --- |
| yörüngelerden genişlik | 1.25 | 2.13 | 2.69 | yaklaşık 3 |
| $4\sqrt K$ | 1.26 | 2.19 | 2.83 | 3.35 |

Formül küçük $K$ için iyidir. Daha büyük $K$ için kaotik bir katman adanın kenarını yer.
:::

@fig:kam-islands yörüngeleri sarkaçla karşılaştırıyor.

::: figure fig:kam-islands {fig=c8-kam-islands width=0.95}
Darbeli rotorun ana adası. (a) $K = 0.3$ için yörüngeler ve sarkacın $p = 0$'daki ve $p = 2\pi$'deki ayırıcı eğrileri (vurgulu). (b) $q = \pi$ doğrusu üzerinde yörüngelerden bulunan genişlik (noktalar) ve $4\sqrt K$ öngörüsü (vurgulu). Kesikli doğru, komşu rezonansların $2\pi$ uzaklığını gösterir.
:::

## Örtüşme

Chirikov, ayrı sarkaçların ne zaman ayrı olmaktan çıktığını sordu [@chirikov1979]. Rotorun rezonansları arasındaki uzaklık $2\pi$'dir. Adaları, sarkaç resminde, şu olduğunda birbirine değer:
$$ 4\sqrt K = 2\pi , \qquad K = \frac{\pi^2}4 \approx 2.47 . $$ {#eq:kam-chirikov}
Bu değerin ötesinde bir yörünge bir rezonanstan ötekine geçebilir. Bu bir kuraldır, bir teorem değildir. Gerçek değer $0.97$'nin yakınındadır, dolayısıyla kural düzen konusunda fazla iyimserdir. $p = \pi$'deki gibi, ana rezonanslar arasındaki rezonansları ve ayırıcı eğrilerdeki kaotik katmanları göz ardı eder. Gücü, başka hiçbir şeyin vermediği yerde hızlı bir tahmin vermesidir.

## Pürüzsüz bir potansiyelde kaos

Gerçek sistemler rotor gibi mi davranır? Hénon ve Heiles, bir yıldızın bir galaksideki hareketini şu modelle incelediler
$$ H = \tfrac12(p_1^2 + p_2^2 + x^2 + y^2) + x^2y - \tfrac13y^3 $$ {#eq:kam-henon-heiles}
ve ikinci bir integral aradılar [@henon1964]. Yörüngelerin $x = 0$ yüzeyini kestiği noktaları çizdiler. $1/12$ enerjisinde noktalar, sanki ikinci bir integral varmış gibi, eğriler üzerinde görünüyordu. $1/8$ enerjisinde eğriler ve ayrıca bir yörüngenin noktalarının dağınık olduğu bir bölge vardı. Hareketin sınırlı olduğu en büyük enerji olan $1/6$ enerjisinde noktaların neredeyse hepsi dağınıktı. Küçük $x$ ve $y$ için kübik terimler küçük olduğundan, enerji $\varepsilon$'un rolünü oynar. @prop:kam-section-area gereğince her resim alanı koruyan bir dönüşüme aittir, dolayısıyla resimler dönerinkilere benzer. @fig:lagm-chaos içindeki çift sarkaç başka bir örnektir.

## Daha yüksek boyutlardaki boşluklar

Bir enerji yüzeyinin boyutu $2n - 1$, bir değişmez torun boyutu $n$'dir. $n = 2$ için bunlar $3$ ve $2$'dir. Demek ki bir tor enerji yüzeyini böler ve iki tor arasındaki bir yörünge oradan hiçbir zaman çıkamaz. Bu durumda, $H$ her enerji yüzeyi üzerinde bir dejenere olmama koşulunu sağlıyorsa, KAM teoremi bütün başlangıç noktaları için, boşluklardakiler için bile, kararlılık verir.

$n \ge 3$ için boyutlar $5$ ve $3$ ya da daha kötüdür. Bir eğrinin $\mathbb{R}^3$'ü bölmediği gibi, boyutu $3$ olan bir tor da boyutu $5$ olan bir uzayı bölmez. Boşluklar bağlantılı bir ağ oluşturur. Arnold, bir yörüngenin bu ağ içinde hareket ettiği, dolayısıyla pertürbasyon ne kadar küçük olursa olsun etkisinin sabit bir miktar değiştiği bir sistem örneği verdi [@arnold1964]. Bu harekete Arnold difüzyonu denir. Tipik sistemlerde ortaya çıkıp çıkmadığı zor bir problemdir.

::: check chk:kam-resonances
1. $H_0 = \frac12(I_1^2 + I_2^2)$ ve $\varepsilon H_1 = \varepsilon\cos(\varphi_1 - \varphi_2)$ için $z$'yi, $a$'yı ve katmanın genişliğini bulun. Etkiler hangi yönde hareket eder?
2. $H = \frac12p^2 + \varepsilon\cos q + \varepsilon\cos(q - t)$ için Chirikov'un kuralı: adalar hangi $\varepsilon$'da birbirine değer?
3. @eq:kam-nondegenerate sağlandığı hâlde $a$ neden $0$ olabilir?
:::

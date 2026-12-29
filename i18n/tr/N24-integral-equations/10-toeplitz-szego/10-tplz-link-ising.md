---
title: "Bağlantı: mıknatıslar"
source: content/N24-integral-equations/10-toeplitz-szego/10-tplz-link-ising.md
source_hash: "f807d9db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bölümü bir mıknatıs modeline ve C6'daki sinyal hesaplarına bağlar. Sonraki hiçbir şey ona bağlı değildir. Mıknatısla ilgili ifadeler sözcüklerle ve ispatsız verilir. Bunlar [@mccoywu1973]'te ve [@deiftitskrasovsky2013] derlemesindedir.

## Düzlemde Ising modeli {#sec:tplz-link-magnet}

Bir kare kafesin her $(i, j)$ noktasında, yukarıyı ya da aşağıyı gösteren küçük bir mıknatıs, bir *spin* durur. $\sigma_{i,j} = 1$ ya da $-1$ yazarız. Komşular aynı yönü yeğler ve bu yeğlemenin gücü kafesin bir yönünde $J_1 > 0$, ötekinde $J_2 > 0$ sayısıdır. Isı düzeni bozar. $T$ sıcaklığında spinlerin her dizilişinin, enerjisinin $k_B T$'ye bölümüyle azalan bir olasılığı vardır; burada $k_B$, Boltzmann sabitidir.

Bir spin, uzaktaki bir başkasına ne kadar güçlü bağlıdır? Cevap, iki spinin çarpımının ortalama değeridir. Bu değer uzaklıkla 0'a yakınsarsa uzun mesafelerde düzen yoktur. Pozitif bir $M^2$ sayısına yakınsarsa madde dışarıdan yardım almadan bir mıknatıstır ve $M$ onun *kendiliğinden mıknatıslanmasıdır*.

Kafesin bir köşegeni üzerindeki iki spin için bu ortalama değer bir Toeplitz determinantıdır:
$$ \langle \sigma_{1,1} \, \sigma_{1+n, 1+n} \rangle = D_n(\varphi) , \qquad \varphi(z) = \Big( \frac{1 - k/z}{1 - kz} \Big)^{1/2} , \qquad k = \Big( \sinh \frac{2J_1}{k_B T} \, \sinh \frac{2J_2}{k_B T} \Big)^{-1} . $$ {#eq:tplz-ising}
$k$ sayısı sıcaklıkla artar. $k = 1$ değeri *kritik sıcaklığa* $T_c$ karşılık gelir.

## Üç durum {#sec:tplz-link-magnet-cases}

*Kritik sıcaklığın altında.* Burada $0 < k < 1$'dir. $b = \frac12 \log(1 - \frac kz) - \frac12 \log(1 - kz)$ logaritmasının katsayıları, $l \ge 1$ için, $b_0 = 0$ ve $b_l = \frac{k^l}{2l}$, $b_{-l} = - \frac{k^l}{2l}$'dir. Demek ki $G = 1$'dir ve güçlü limit teoremi şunu verir:
$$ \lim_{n \to \infty} D_n(\varphi) = \exp \Big( - \sum_{l=1}^{\infty} \frac{k^{2l}}{4l} \Big) = (1 - k^2)^{1/4} , \qquad M = (1 - k^2)^{1/8} . $$ {#eq:tplz-magnetization}
$J_1 = J_2$ için formül şu değerleri verir:

| $T / T_c$ | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 | 0.95 |
| --- | --- | --- | --- | --- | --- | --- |
| $k$ | 0.1250 | 0.2363 | 0.3814 | 0.5582 | 0.7647 | 0.8789 |
| $M$ | 0.9980 | 0.9928 | 0.9805 | 0.9544 | 0.8959 | 0.8311 |

Mıknatıslanma $T = 0.7 \, T_c$'ye kadar 0.98'in üstünde kalır, sonra $\frac18$ üssüyle 0'a düşer.

*Kritik sıcaklıkta.* $k = 1$ için oran $\frac{1 - 1/z}{1 - z} = - \frac1z$'dir. Demek ki $0 < \theta < 2\pi$ için $\varphi = e^{-i(\theta - \pi)/2}$'dir. Bu, $\beta = - \frac12$ olan bir sıçramadır. @thm:tplz-fisher-hartwig gereğince korelasyon $n^{-1/4}$ gibi azalır. $\theta \mapsto -\theta$ dışında bu, @ex:tplz-jump içindeki semboldür ve oradaki tabloda kritik sıcaklıktaki korelasyonlar vardır.

*Kritik sıcaklığın üstünde.* $k > 1$ için paydan ve paydadan $-\frac kz$ ve $-kz$ çarpanlarını dışarı alırız. Bu, kökün doğru işaretiyle, $\varphi = \frac1z \, \big( \frac{1 - z/k}{1 - 1/(kz)} \big)^{1/2}$ verir. $\frac1z$ çarpanı 0'ı bir kez dolanır. $\tilde\varphi$ için kullanılan @exr:tplz-winding-one gereğince determinantlar 0'a yakınsar ve mıknatıs yoktur.

Lars Onsager $M$ formülünü 1948'de duyurdu ve hiçbir zaman bir ispat yayımlamadı. $D_n / G^n$'nin doğru limiti sorusu Szegő'ye bu yolla geldi ve onun 1952 makalesine yol açtı. $M$'nin yayımlanan ilk hesabı, başka bir yöntemle, Chen Ning Yang'ındır [@yang1952]. Elliott Montroll, Renfrey Potts ve John Ward 1963'te Toeplitz determinantlarını ve güçlü limit teoremini kullandı [@montrollpottsward1963].

## Toeplitz sistemleri {#sec:tplz-link-toeplitz-systems link=C6}

C6, bir filtreyi geri alırken ya da bir sinyali öngörürken $T_n(a)$ matrisleriyle karşılaşır (@def:fftp-toeplitz). Orada sembol, filtrenin dönüşümüdür. $T_n(a)$ ile bir çarpım, hızlı Fourier dönüşümüyle $n \log n$ mertebesinde işlem gerektirir (@prop:fftp-toeplitz-product). @alg:tplz-determinant içindeki programımız bunu kullanmaz ve $n^3$ mertebesinde işlem gerektirir.

C6, $a > 0$ için $T_n(a) x = y$'yi çözmek üzere, yardımcı olarak dolaşımlı bir $C_n$ matrisiyle eşlenik gradyan yöntemini kullanır. $C_n^{-1} T_n(a)$'nın özdeğerlerinin çoğu 1'e yakındır (@thm:fftp-circulant-preconditioner). Bu, @thm:tplz-distribution ile uyuşur: $C_n$'nin özdeğerleri, $a$'nın eşit aralıklı $n$ noktadaki değerlerine yakındır ve $T_n(a)$'nın özdeğerlerinin büyük $n$ için dağılımı aynıdır. C6'daki teorem daha fazlasını söyler, çünkü iki matrisin kendilerini karşılaştırır.

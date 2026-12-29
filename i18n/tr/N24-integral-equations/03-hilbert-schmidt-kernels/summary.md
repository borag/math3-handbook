---
title: "Özet"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/summary.md
source_hash: "0ee0e257"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $k \in L^2(J \times I)$ çekirdeğinin $L^2$ içinde $k(x, y) = \sum_n s_n \, \tilde e_n(x) \, \overline{e_n(y)}$ açılımı vardır ve $\lVert k \rVert^2 = \sum_n s_n^2$'dir. $s_n$ sayıları, çekirdeği $k$ olan operatörün tekil değerleridir ve bu biçimdeki başka hiçbir açılımın sayıları farklı değildir (@prop:hske-kernel-expansion). Bir kuadratür kuralı onları bir matrisin tekil değerlerine dönüştürür (@alg:hske-singular).
- Sürekli ve gerçek değerli bir $q$ için $-u'' + qu = \lambda u$, $u(0) = u(1) = 0$ probleminin özdeğerleri $n^2\pi^2 + \min q \le \lambda_n \le n^2\pi^2 + \max q$ eşitsizliklerini sağlar (@prop:hske-potential).
- Açılımın ilk $N$ terimi, rankı en çok $N$ olan bir çekirdekle en iyi yaklaşımdır. Hata $\big( \sum_{n > N} s_n^2 \big)^{1/2}$'dir (@thm:hske-schmidt).
- Operatör normunda $T$'nin, rankı en çok $N$ olan operatörlere uzaklığı $s_{N+1}(T)$'dir. Bu, $s_{m+n+1}(A + B) \le s_{m+1}(A) + s_{n+1}(B)$ ve $s_{m+n+1}(AB) \le s_{m+1}(A) \, s_{n+1}(B)$ verir (@lem:hske-approximation-numbers).
- $k$'nin $x$'e göre $r$. mertebeden türevi $L^2$'deyse $n^{r + 1/2} s_n \to 0$'dır (@thm:hske-smooth).
- $x \mapsto k(x, y)$, $E_\rho$ elipsinin içinde holomorf ve sınırlıysa $s_n \le C \rho^{-n}$'dir (@thm:hske-analytic).
- Kompakt bir operatörün $\mu_j$ özdeğerleri ve $s_j$ tekil değerleri için $|\mu_1 \cdots \mu_n| \le s_1 \cdots s_n$'dir (@thm:hske-weyl). Demek ki her $p > 0$ için $\sum_j |\mu_j|^p \le \sum_j s_j^p$'dir (@cor:hske-weyl-sums).
- $K f = g$'nin bir çözümü ancak ve ancak $g \perp N(K^*)$ ve $\sum_n |\langle \tilde e_n, g \rangle|^2 / s_n^2 < \infty$ ise vardır (@thm:hske-picard). $\tilde e_n$ yönündeki $\delta$ büyüklüğünde bir hata, $\delta / s_n$ büyüklüğünde bir hata olur. Küçük bir artık, $f$'nin çözüme yakın olduğunu göstermez (@pit:hske-residual).
- $f_\alpha = (\alpha I + K^* K)^{-1} K^* g$, $\lVert K f - g \rVert^2 + \alpha \lVert f \rVert^2$'nin minimum noktasıdır. $\alpha \to 0$ ve $\delta^2 / \alpha \to 0$ ise, hatası en çok $\delta$ olan veri için normu en küçük çözüme yakınsar (@thm:hske-tikhonov).
- $f^\dagger = K^* w$ ise $\alpha = \delta$ en çok $C \delta^{1/2}$'lik bir hata verir. $f^\dagger = K^* K w$ ise $\alpha = \delta^{2/3}$ en çok $C \delta^{2/3}$ verir (@prop:hske-rates).
- Sürekli bir $k > 0$ çekirdeğinin, pozitif bir özfonksiyonu olan bir $\rho > 0$ özdeğeri vardır. Bu özdeğer cebirsel anlamda basittir ve öteki bütün özdeğerlerin modülü daha küçüktür (@thm:hske-jentzsch). $f_n = K^n f$ yinelemesi onu iki yandan sınırlarla bulur (@prop:hske-iteration).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $s_n$, $s_n(K)$ | $K$ operatörünün $s_1 \ge s_2 \ge \cdots$ olan tekil değerleri | @sec:hske-expansion |
| $e_n$, $\tilde e_n$ | $K e_n = s_n \tilde e_n$ olan tekil fonksiyonlar | @sec:hske-expansion |
| $k_N$ | $k$'nin açılımının ilk $N$ teriminin toplamı | @sec:hske-schmidt |
| $a_n(T)$ | yaklaşım sayısı: $T$'nin, rankı $n$'den küçük operatörlere uzaklığı | @sec:hske-schmidt |
| $E_\rho$ | odakları $\pm 1$ ve yarı eksenlerinin toplamı $\rho$ olan elipsin içi | @sec:hske-analytic |
| $\mu_j$ | her biri cebirsel katlılığı kadar tekrarlanan, $\lvert \mu_1 \rvert \ge \lvert \mu_2 \rvert \ge \cdots$ olan sıfırdan farklı özdeğerler | @sec:hske-weyl |
| $N(K)$ | $K$'nin sıfır uzayı | @sec:hske-picard |
| $f^\dagger$ | $K f = g$'nin normu en küçük olan çözümü | @sec:hske-picard |
| $g^\delta$ | hatası en çok $\delta$ olan veri | @sec:hske-tikhonov |
| $\Phi_\alpha$ | $\lVert K f - g \rVert^2 + \alpha \lVert f \rVert^2$ fonksiyoneli | @sec:hske-tikhonov |
| $f_\alpha$, $f_\alpha^\delta$ | bu fonksiyonelin $g$ verisi ve $g^\delta$ verisi için minimum noktası | @sec:hske-tikhonov |
| $K^{\mathsf T}$ | çekirdeği $k(y, x)$ devrik çekirdeği olan operatör | @sec:hske-jentzsch |
| $\rho$ | çekirdeği pozitif olan bir $K$ operatörünün en büyük özdeğeri | @sec:hske-jentzsch |
| $u$, $v$ | $K$'nin ve $K^{\mathsf T}$'nin pozitif özfonksiyonları | @sec:hske-jentzsch |

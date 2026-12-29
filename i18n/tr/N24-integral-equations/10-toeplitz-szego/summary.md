---
title: Özet
source: content/N24-integral-equations/10-toeplitz-szego/summary.md
source_hash: "3d30b9b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $T_n(a)$ Toeplitz matrisinin $j$ satırı ve $k$ sütunundaki elemanı $a_{j-k}$'dir; burada $a_k$'ler $a$ sembolünün Fourier katsayılarıdır. Determinantı $D_n(a)$'dır (@def:tplz-determinant). $z$'nin pozitif kuvvetleri köşegenin altında elemanlar verir.
- $H^2$ Hardy uzayı, $L^2(\mathbb{T})$'nin negatif indisli Fourier katsayısı olmayan fonksiyonlarından oluşur. $f \in H^2$, 0 değilse $\log |f|$ integrallenebilirdir ve $\log |f(0)| \le \int \log |f| \, dm$'dir (@thm:tplz-log-integrable). Dış fonksiyonlar için eşitlik geçerlidir. $e^u \in L^2$ olan her gerçek değerli $u \in L^1$ için mutlak değeri $e^u$ olan bir dış fonksiyon vardır (@prop:tplz-outer).
- $H^2$ üzerindeki sınırlı bir $A$ operatörü, ancak ve ancak $S^* A S = A$ ise bir Toeplitz operatörüdür ve $\lVert T(a) \rVert = \lVert a \rVert_\infty$'dur (@thm:tplz-brown-halmos).
- $T(ab) = T(a) T(b) + H(a) H(\tilde b)$'dir. $b$'nin negatif indisli katsayısı yoksa ya da $a$'nın pozitif indisli katsayısı yoksa ikinci terim 0'dır (@prop:tplz-product).
- $T(a)$'nın spektrumu $a$'nın esas görüntüsünü içerir ve onun kapalı dışbükey örtüsünün içindedir (@thm:tplz-hartman-wintner). Gerçek değerli bir sembol için esas sınırlar arasındaki bütün aralıktır (@cor:tplz-real-symbol).
- Sembolü sürekli olan bir Hankel operatörü kompakttır. Ancak ve ancak $\sum_{k \ge 1} k |a_k|^2 < \infty$ ise bir Hilbert-Schmidt operatörüdür (@prop:tplz-hankel-compact). Hilbert matrisinin sıçraması olan bir sembolü vardır ve kompakt değildir (@ex:tplz-hilbert).
- $a \ge 0$ için $D_{n+1}/D_n$ oranı, baş katsayısı 1 olan $n$. dereceden $p$ polinomları üzerinden $|p|^2 a$'nın en küçük ortalamasıdır (@lem:tplz-least). $G(a) = \exp \int \log a \, dm$ geometrik ortalamasına azalarak yakınsar (@thm:tplz-first-szego).
- Gerçek değerli sınırlı bir sembol için $T_n(a)$'nın özdeğerleri $a$'nın değerleri gibi dağılır (@thm:tplz-distribution). Karmaşık semboller için bu yanlıştır (@pit:tplz-complex).
- $YX - XY$ iz sınıfı bir operatörse $\det(e^{-X} e^Y e^X e^{-Y}) = e^{\operatorname{tr}(YX - XY)}$'tir (@thm:tplz-exponentials).
- $\sum |b_k| < \infty$ ve $\sum |k| |b_k|^2 < \infty$ ile $a = e^b$ ise $D_n(a) / e^{n b_0} \to \exp \sum_{k \ge 1} k \, b_k b_{-k}$'dir (@thm:tplz-strong-szego). İspat $D_n / G^n$'yi $e^{-X} e^Y e^X e^{-Y}$'nin bir köşesinin determinantı olarak yazar; burada $X$ ve $Y$, $b$'nin iki yarısının Toeplitz operatörleridir.
- $|1 - z|^2$ için determinant $n + 1$'dir (@prop:tplz-singular-example). Sıfırları ve sıçramaları olan semboller için $D_n / G^n$ genel olarak, $\delta = \sum_j (\alpha_j^2 - \beta_j^2)$ ile, $n^\delta$ gibi davranır (@thm:tplz-fisher-hartwig).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{T}$, $dm$ | birim çember ve $\frac{d\theta}{2\pi}$ ölçüsü | @sec:tplz-opening |
| $a_k$ | $\int a(z) z^{-k} \, dm$ Fourier katsayısı | @sec:tplz-opening |
| $T_n(a)$, $D_n(a)$ | $n$ boyutlu $(a_{j-k})$ matrisi ve determinantı, $D_0(a) = 1$ | @sec:tplz-opening |
| $G(a)$ | $\exp \int \log a \, dm$ geometrik ortalaması | @sec:tplz-opening |
| $H^2$, $H^\infty$ | çemberin Hardy uzayı ve onun sınırlı fonksiyonları | @sec:tplz-hardy |
| $P$ | $L^2(\mathbb{T})$'nin $H^2$ üzerine ortogonal izdüşümü | @sec:tplz-hardy |
| $f_r$ | çember üzerinde $f(rz)$ fonksiyonu | @sec:tplz-hardy |
| $T(a)$ | $H^2$ üzerindeki $f \mapsto P(af)$ Toeplitz operatörü | @sec:tplz-toeplitz |
| $S$ | $T(z)$ kaydırması | @sec:tplz-toeplitz |
| $J$ | $(Jf)(z) = z^{-1} f(z^{-1})$ yansıması | @sec:tplz-toeplitz |
| $H(a)$, $\tilde a$ | matrisi $(a_{j+k+1})$ olan Hankel operatörü ve $\tilde a(z) = a(z^{-1})$ fonksiyonu | @sec:tplz-toeplitz |
| $\lambda_j^{(n)}$ | artan sırada $T_n(a)$'nın özdeğerleri | @sec:tplz-eigenvalues |
| $\Pi_n$, $Q_n$ | derecesi $n$'den küçük polinomlar üzerine izdüşüm ve $Q_n = I - \Pi_n$ | @sec:tplz-eigenvalues, @sec:tplz-strong-szego |
| $\mathcal{W}$ | $\sum_k \lvert b_k \rvert < \infty$ ve $\sum_k \lvert k \rvert \lvert b_k \rvert^2 < \infty$ olan fonksiyonlar | @sec:tplz-strong-szego |
| $b_\pm$, $a_\pm$, $G$ | $b = \log a$'nın iki yarısı, bunların üstelleri ve $G = e^{b_0}$ | @sec:tplz-strong-szego |
| $\omega_{\alpha, \beta}$ | $\lvert 1 - z \rvert^{2\alpha} e^{i\beta(\theta - \pi)}$ sembolü | @sec:tplz-singular |

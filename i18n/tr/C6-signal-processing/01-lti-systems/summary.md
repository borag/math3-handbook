---
title: "Özet"
source: content/C6-signal-processing/01-lti-systems/summary.md
source_hash: "e3237e0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Doğrusal zamanla değişmeyen bir sistem, sinyaller üzerinde, $S$ kaydırmasıyla değişmeli olan bir doğrusal dönüşümdür (@def:ltis-signal, @def:ltis-lti). Darbe yanıtı $h = T\delta$'dır (@def:ltis-impulse-response).
- $1 \le p < \infty$ için $\ell^p$ üzerindeki her sınırlı DZD sistemi, $h$ ile evrişimdir. $\ell^\infty$ üzerinde bu yanlıştır: bir Banach limiti, darbe yanıtı $0$ olan ve sabitleri koruyan bir sistem verir (@thm:ltis-convolution, @prop:ltis-banach-limit).
- $h \in \ell^1$ ile evrişim, $\lVert h * x \rVert_p \le \lVert h \rVert_1 \lVert x \rVert_p$ ile $\ell^p$'yi $\ell^p$'ye götürür. $\ell^1$ dışında birleşme özelliği bozulabilir (@def:ltis-convolution, @prop:ltis-convolution-rules). Sonlu ve özyinelemeli filtreler @alg:ltis-filter ile hesaplanır (@def:ltis-causal).
- Bir filtre ancak ve ancak $h \in \ell^1$ ise kararlıdır ve sınırlı bir sinyali en çok $\lVert h \rVert_1$ katına çıkarır (@def:ltis-stable, @thm:ltis-stability).
- Tonlar özvektördür: $h * e_\omega = \hat h(\omega)\, e_\omega$. $\ell^2$ üzerindeki sınırlı DZD sistemleri, $\hat x$'in $m \in L^\infty$ fonksiyonlarıyla, normu $\lVert m \rVert_\infty$ olan çarpmalarıdır. Hilbert filtresi bunlardan biridir ve kararlı değildir (@def:ltis-frequency-response, @prop:ltis-eigenvectors, @thm:ltis-multiplier, @prop:ltis-hilbert-filter).
- Kazanç $\lvert \hat h \rvert$, desibel cinsinden $20 \log_{10} \lvert \hat h \rvert$'dir. $\tau = -\theta'$ grup gecikmesi, kazancın türevinin $0$ olduğu bir frekansta yavaş bir zarfın gecikmesidir (@def:ltis-group-delay, @prop:ltis-group-delay).
- Varyansı $\sigma^2$ olan beyaz gürültü bir filtreden $\sigma^2 \lVert h \rVert_2^2$ varyansıyla çıkar. $\overline{s[-n]}$ filtresi, sinyal gücünün gürültüye en iyi oranı olan $\lVert s \rVert_2^2/\sigma^2$'yi verir ve $s$ ile korelasyonu hesaplar (@def:ltis-correlation, @prop:ltis-autocorrelation, @def:ltis-white-noise, @thm:ltis-matched-filter, @alg:ltis-matched).
- $RC\,v' + v = u$ devresinin frekans yanıtı $\frac{1}{1 + 2\pi i RC \xi}$'dir. Örneklerin arasında sabit olan bir girdi için bu devre, tam olarak, çarpanı $e^{-T/RC}$ olan bir özyinelemedir (@prop:ltis-rc, @prop:ltis-rc-sampled).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $x[n]$ | $x$ sinyalinin $n \in \mathbb{Z}$ zamanındaki örneği | @sec:ltis-opening |
| $S$ | kaydırma, $(Sx)[n] = x[n-1]$ | @sec:ltis-opening |
| $\ell^p$, $\lVert x \rVert_p$ | $\lvert x[n] \rvert^p$'nin toplamı sonlu olan $x$ sinyalleri ve norm | @sec:ltis-opening |
| $e_\omega$ | $e_\omega[n] = e^{i\omega n}$ tonu | @sec:ltis-opening |
| $\delta$ | birim darbe, $\delta[0] = 1$ ve öteki durumda $\delta[n] = 0$ | @sec:ltis-impulse |
| $h$ | bir sistemin darbe yanıtı | @sec:ltis-impulse |
| $x * h$ | dizilerin evrişimi, $\sum_k x[k]\, h[n-k]$ | @sec:ltis-convolution |
| $\hat x(\omega)$ | $\sum_n x[n]\, e^{-in\omega}$ dönüşümü | @sec:ltis-frequency |
| $T_m$ | $\ell^2$ üzerinde $\hat x$'i $m$ ile çarpan sistem | @sec:ltis-frequency |
| $\theta(\omega)$ | bir filtrenin fazı, $\hat h(\omega)$'nın açısı | @sec:ltis-delay |
| $\tau(\omega)$ | bir filtrenin örnek cinsinden grup gecikmesi | @sec:ltis-delay |
| $r_{xy}$, $r_x$ | $\sum_n x[n+k]\, \overline{y[n]}$ çapraz korelasyonu ve $r_{xx}$ otokorelasyonu | @sec:ltis-matched |
| $\tilde s$ | ters çevrilmiş $\tilde s[n] = \overline{s[-n]}$ sinyali | @sec:ltis-matched |

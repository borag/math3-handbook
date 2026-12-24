---
title: "Özet"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/summary.md
source_hash: "e169b43f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Değişkenlerine ayırma, çarpım olan çözümleri bulur ve sonra onları toplar (@def:psv-separation). Bir çubuk için toplam, uçlarda sıfır olan bütün sürekli veriler için bir çözümdür (@thm:psv-rod). Bir tel için, veriler pürüzsüzse ve köşe koşullarını sağlıyorsa $C^2$ sınıfındandır (@prop:psv-string).
- Bir kutu üzerinde sinüslerin ve kosinüslerin çarpımları tamdır (@prop:psv-rectangle). Bir disk üzerinde $J_m(j_{m,k} r)$'nin $\cos m\theta$ ve $\sin m\theta$ ile çarpımları, $j_{m,k}^2$ özdeğerleriyle, tamdır (@thm:psv-disc).
- Küre üzerinde $l$ dereceli harmonik polinomların boyutu $2l + 1$, özdeğeri $l(l+1)$'dir (@prop:psv-dimension) ve bunlar tamdır (@thm:psv-spherical-harmonics). Yuvar üzerindeki Poisson integrali $\sum r^l Y_l$'dir (@prop:psv-laplace-series).
- Her sınırlı açık küme üzerinde, enerji uzayında, özfonksiyonlardan oluşan bir tam ortonormal sistem vardır. Bunlar içeride pürüzsüzdür ve $\lambda_k \to \infty$'dur (@thm:psv-eigenfunctions). Bağlantılı bir küme üzerinde $\lambda_1$ basittir ve $\varphi_1$'in sıfırı yoktur (@prop:psv-first).
- $\sum c_k e^{-\lambda_k t} \varphi_k$ serisi $L^2(U)$'daki bütün veriler için ısı denklemini çözer, $t > 0$ için pürüzsüzdür ve $e^{-\lambda_1 t}$ gibi azalır (@prop:psv-heat-general).
- $\lambda_k$ sayısı, Rayleigh bölümünün bir min-max değeridir (@thm:psv-minmax). Demek ki daha büyük kümelerin özdeğerleri daha küçüktür (@cor:psv-monotone) ve her deneme fonksiyonu $\lambda_1$'i üstten sınırlar.
- Sınır sıfır ölçülü bir kümeyse $N(\lambda) \lambda^{-n/2} \to \frac{\omega_n |U|}{(2\pi)^n}$'dir (@thm:psv-weyl).
- Ters yinelemeyle beş noktalı matris $\lambda_1$'i hesaplar (@alg:psv-inverse-iteration). İçeri doğru bakan bir köşe ya da eğri bir sınır hatayı büyütür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $J_m$ | $m$ tam sayı mertebeli Bessel fonksiyonu | @sec:psv-disc |
| $j_{m,k}$ | $J_m$ Bessel fonksiyonunun $k$ numaralı pozitif sıfırı | @sec:psv-disc |
| $\mathcal{H}_l$ | $\mathbb{R}^3$ üzerinde $l$ dereceli harmonik homojen polinomlar | @sec:psv-sphere |
| $P_l$ | $l$ dereceli Legendre polinomu | @sec:psv-sphere |
| $Y_l$ | küre üzerindeki bir fonksiyonun $l$ dereceli kısmı | @sec:psv-sphere |
| $V(U)$ | $U$ açık kümesinin enerji uzayı | @sec:psv-general |
| $D(u, v)$ | $u$ ve $v$'nin gradyanlarının çarpımının integrali | @sec:psv-general |
| $\lambda_k$ | artan sırada ve yinelenerek, $k$ numaralı Dirichlet özdeğeri | @sec:psv-general |
| $\varphi_k$ | $k$ numaralı Dirichlet özdeğerine ait, normu 1 olan özfonksiyon | @sec:psv-general |
| $e^{t\Delta}$ | başlangıcı, ısı denkleminin $t$ anındaki çözümüne gönderen dönüşüm | @sec:psv-evolution |
| $N(\lambda)$ | en çok $\lambda$ olan Dirichlet özdeğerlerinin sayısı | @sec:psv-minmax |
| $\lambda_1^h$ | adımı $h$ olan beş noktalı matrisin en küçük özdeğeri | @sec:psv-computing |

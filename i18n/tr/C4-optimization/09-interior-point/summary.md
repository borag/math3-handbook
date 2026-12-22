---
title: Özet
source: content/C4-optimization/09-interior-point/summary.md
source_hash: "dcdabee8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Karesel ceza $f + \frac\rho2 \lVert h \rVert^2$, eşitlik kısıtlı bir problemi kısıtsız problemlere dönüştürür. Minimum noktaları $\rho \to \infty$ iken bir çözüme yakınsar ve $\rho h$ çarpanları kestirir, ama Hesse matrisinin koşul sayısı $\rho$ gibi büyür. $\ell_1$ cezası sonlu bir $\rho$ için kesindir, bunun bedeli bir kırılma noktasıdır (@def:ipm-quadratic-penalty, @thm:ipm-penalty-convergence, @prop:ipm-penalty-multiplier, @prop:ipm-penalty-conditioning, @prop:ipm-exact-penalty).
- Genişletilmiş Lagrange fonksiyonu çarpan terimi $\langle \nu, h \rangle$'yi ekler. Çarpanlar yöntemi $\nu$'yu $\rho h$ ile günceller. Bu, bir dual fonksiyon üzerinde bir yükseliş adımıdır ve yöntem orta büyüklükte bir $\rho$ ile yakınsar (@def:ipm-augmented-lagrangian, @alg:ipm-multipliers, @prop:ipm-multipliers-dual-ascent).
- Logaritmik engel $\varphi = -\sum_i \log(-g_i)$ dışbükeydir. $t f + \varphi$ fonksiyonunun minimum noktaları $x^*(t)$ merkezî yolu oluşturur ve yolun her noktası $m/t$ boşluklu bir dual nokta verir. Engel yöntemi merkezler, $t$'yi $\kappa$ çarpanıyla büyütür ve yeniden merkezler (@def:ipm-log-barrier, @def:ipm-central-path, @thm:ipm-central-path-gap, @alg:ipm-barrier, @cor:ipm-barrier-count).
- Öz-uyumlu bir fonksiyon, her doğru üzerinde $\lvert \phi''' \rvert \le 2 \phi''^{3/2}$ koşulunu sağlar. Böyle bir fonksiyonda sönümlü Newton yöntemi en çok $(f(x_0) - p^*)/\gamma + \log_2 \log_2 (1/\varepsilon)$ adım ister ve sınırda fonksiyonun hiçbir sabiti yer almaz (@def:ipm-self-concordant, @prop:ipm-self-concordant-calculus, @thm:ipm-self-concordant-newton).
- Bir doğrusal program için merkezî yol $Ax = b$, $A^{\mathsf T} y + s = c$, $x_j s_j = \mu$ ile verilir. Kısa adım yöntemi yinelemeleri $\mathcal{N}_2(0.4)$ içinde tutar, $\mu$'yü $1 - 0.4/\sqrt n$ ile çarpar ve $2.5 \sqrt n \log(\mu_0/\varepsilon)$ adım ister (@prop:ipm-relaxed-kkt, @def:ipm-neighbourhood, @prop:ipm-newton-stays-near, @thm:ipm-short-step).
- Mehrotra yöntemi olurlu olmayan noktalardan başlar, bir afin adımdan $\sigma = (\mu_a/\mu)^3$ seçer, ikinci mertebeden terimi düzeltir ve bu bölümün rastgele problemlerini $8$ ile $17$ arasında adımda çözer (@alg:ipm-primal-dual).
- Yarı tanımlı programlar ve ikinci mertebeden koni programları ortantı öz-dual bir koni ile değiştirir. Zayıf dualite geçerlidir ve kesin olurluluk altında güçlü dualite de geçerlidir. $-\log(t^2 - \lVert x \rVert^2)$ ve $-\log \det X$ engelleri, merkezî yol üzerinde $\vartheta/t$ boşluğunu verir (@def:ipm-sdp, @thm:ipm-sdp-duality, @prop:ipm-socp-barrier).
- Her adım bir Newton sistemi çözer. Uygulamada bu, $A D A^{\mathsf T} \Delta y = r$ normal denklemleriyle ve örüntüsü sabit bir seyrek Cholesky ayrışımıyla yapılır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P_\rho$ | $\rho$ ceza parametreli karesel ceza fonksiyonu $f + \frac\rho2 \lVert h \rVert^2$ | @sec:ipm-penalty |
| $L_\rho(x, \nu)$ | genişletilmiş Lagrange fonksiyonu $f + \langle \nu, h \rangle + \frac\rho2 \lVert h \rVert^2$ | @sec:ipm-augmented |
| $\varphi$ | logaritmik engel $-\sum_i \log(-g_i)$ | @sec:ipm-barrier |
| $x^*(t)$ | merkezî yolun noktası, $t f + \varphi$ fonksiyonunun minimum noktası | @sec:ipm-barrier |
| $\lambda^*(t)$ | merkezî yolun dual noktası $\lambda_i^*(t) = -1/(t g_i(x^*(t)))$ | @sec:ipm-barrier |
| $\kappa$ | ceza ya da engel parametresinin büyüdüğü çarpan | @sec:ipm-barrier |
| $\phi$ | $f$'nin bir doğruya kısıtlaması $\phi(s) = f(x + s v)$ | @sec:ipm-self-concordance |
| $\mu$ | dualite ölçüsü $\langle x, s \rangle / n$ | @sec:ipm-path-following |
| $\theta$ | $\mathcal{N}_2(\theta)$ komşuluğunun genişliği | @sec:ipm-path-following |
| $\mathcal{N}_2(\theta)$ | merkezî yolun $\lVert XSe - \mu e \rVert \le \theta \mu$ komşuluğu | @sec:ipm-path-following |
| $\sigma$ | $\sigma \mu$ hedefli merkezleme parametresi | @sec:ipm-path-following |
| $r_p, r_d, r_c$ | $b - Ax$, $c - A^{\mathsf T} y - s$ ve $\sigma \mu e - XSe$ artıkları | @sec:ipm-path-following |
| $D$ | normal denklemlerin köşegen matrisi $XS^{-1}$ | Bağlantı kısmı |
| $\vartheta$ | $\varphi(sx) = \varphi(x) - \vartheta \log s$ özelliğine sahip bir engelin parametresi | @sec:ipm-conic |

---
title: "Özet"
source: content/N12-spectral-theory/02-self-adjointness/summary.md
source_hash: "0f72df04"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $(0, 1)$ üzerindeki $-i \frac{d}{dx}$ formülü, $C_c^\infty(0, 1)$ üzerinde, kapanışının spektrumu bütün düzlem olan simetrik bir operatör ve $u(1) = e^{i\theta} u(0)$ koşullu, özdeğerleri $\theta + 2\pi k$ olan öz-eşlenik $A_\theta$ operatörlerinin bir çemberini verir (@sec:sadj-opening).
- Yoğun tanımlı bir operatörün eşleniği kapalıdır ve grafiği $(J \Gamma(A))^\perp$'dir (@prop:sadj-adjoint-graph); $A$, ancak ve ancak $D(A^*)$ yoğunsa kapatılabilirdir ve o zaman $\bar A = A^{**}$'dır (@thm:sadj-closable). Üstelik $\ker A^* = (\operatorname{ran} A)^\perp$'dir.
- Simetrik bir operatör $A \subset A^*$'ı, öz-eşlenik bir operatör $A = A^*$'ı sağlar. Öz-eşlenik operatörler simetrik olanlar arasında maksimaldir (@prop:sadj-maximal). Simetrik bir $A$, ancak ve ancak $\operatorname{ran}(A \pm i) = \mathcal{H}$ ise öz-eşleniktir (@thm:sadj-basic-criterion). Öz-eşlenik bir operatörün spektrumu gerçektir ve $\lVert R(z) \rVert \le \frac{1}{|\operatorname{Im} z|}$'dir.
- Gerçek çarpma operatörleri, $H^1(\mathbb{R})$ üzerindeki $-i \frac{d}{dx}$ ve $H^2(\mathbb{R}^n)$ üzerindeki $-\Delta$ öz-eşleniktir, $C_c^\infty(\mathbb{R})$ üzerindeki salınıcı esasen öz-eşleniktir ve $\operatorname{ran}(A - \lambda) = \mathcal{H}$ olan bir gerçek $\lambda$ noktası yeter (@prop:sadj-real-point).
- $K_\pm = \ker(A^* \mp i)$ eksiklik alt uzayları, kapalı simetrik bir operatörün öz-eşlenik olmaktan ne kadar uzak olduğunu ölçer ve $D(A^*) = D(A) \oplus K_+ \oplus K_-$'dir (@thm:sadj-von-neumann-formula). Simetrik bir operatörün Cayley dönüşümü bir izometridir ve ancak ve ancak operatör öz-eşlenikse üniterdir (@prop:sadj-cayley).
- Kapalı simetrik bir operatörün öz-eşlenik genişlemeleri $K_+$'dan $K_-$ üzerine üniter dönüşümlere karşılık gelir ve ancak ve ancak $n_+ = n_-$ ise vardır (@thm:sadj-extensions). $(0, 1)$ üzerindeki momentumun bunlardan bir çemberi vardır, $(0, \infty)$ üzerindekinin ise hiç yoktur; $(0, 1)$ üzerindeki $-\frac{d^2}{dx^2}$'nin, Dirichlet, Neumann, periyodik ve Robin koşullarını içeren, gerçek boyutu $4$ olan bir ailesi vardır.
- Bir eşlenik alma dönüşümüyle değişmeli olan simetrik bir operatörün indeksleri eşittir, dolayısıyla öz-eşlenik bir genişlemesi vardır (@thm:sadj-von-neumann-conjugation); her gerçek Sturm-Liouville operatörü böyledir.
- $(0, \infty)$ üzerindeki $\tau = -\frac{d^2}{dx^2} + q$ için ya her $z$'de $\tau u = z u$'nun her çözümü karesi integrallenebilirdir ya da $\operatorname{Im} z \ne 0$ için, çarpan farkıyla, yalnız bir çözüm öyledir (@thm:sadj-weyl-alternative). Limit nokta durumunda $\infty$'da hiçbir koşul gerekmez (@cor:sadj-weyl-self-adjoint). Bu durum $q$ alttan sınırlı olduğunda geçerlidir, $q = -x^4$ için geçerli değildir ve $\frac{c}{x^2}$'nin $0$ ucu, ancak ve ancak $c \ge \frac{3}{4}$ ise limit noktadır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $J$ | $\mathcal{H}$'nin iki kopyasının toplamı üzerinde $(x, y) \mapsto (-y, x)$ dönüşümü | @sec:sadj-adjoint |
| $K_+$, $K_-$ | $\ker(A^* - i)$ ve $\ker(A^* + i)$ eksiklik alt uzayları | @sec:sadj-deficiency |
| $n_+$, $n_-$ | eksiklik indeksleri, yani $K_+$ ve $K_-$'nin boyutları | @sec:sadj-deficiency |
| $V$ | simetrik bir operatörün Cayley dönüşümü | @sec:sadj-deficiency |
| $C$ | bir eşlenik alma dönüşümü | @sec:sadj-conjugation |
| $\tau$ | $-u'' + q u$ ifadesi | @sec:sadj-weyl |

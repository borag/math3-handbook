---
title: "Özet"
source: content/N11-elliptic-equations/08-eigenvalue-problems/summary.md
source_hash: "5916475b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sınırlı ölçülebilir katsayılı simetrik bir $-\operatorname{div}(A \nabla u) + cu = \lambda \rho u$ operatörünün tam bir özfonksiyonlar sistemi vardır ve $\lambda_k \to \infty$'dur (@thm:eei-spectrum). Min-max formülü iki problemi karşılaştırır: daha çok sertlik ya da daha küçük bir bölge daha tiz, daha çok kütle daha pes tonlar verir (@cor:eei-monotone).
- Pürüzsüz veriler ve pürüzsüz bir sınırla özfonksiyonlar $\bar U$ üzerinde pürüzsüzdür (@prop:eei-regularity).
- Neumann özdeğerleri $\mu_1 = 0$ ile başlar ve $\mu_2^{-1/2}$, Poincaré-Wirtinger eşitsizliğindeki en iyi sabittir (@prop:eei-neumann). Bölgeye göre monoton değildirler (@ex:eei-rectangles).
- Sürüklenmesi olan bir operatörün, pozitif bir özfonksiyonu olan gerçek bir $\lambda_1$ özdeğeri vardır. Bu özdeğer basittir ve bütün öteki özdeğerlerin gerçek kısmı daha büyüktür (@thm:eei-principal). Maksimum ilkesi ancak ve ancak $\lambda_1 > 0$ ise geçerlidir (@thm:eei-maximum). Her pozitif $w$ fonksiyonu $\inf \frac{Lw}{w} \le \lambda_1$ alt sınırını verir (@cor:eei-min-max).
- $-\Delta$'nın $\lambda_k$ için bir özfonksiyonunun en çok $k$ düğüm bölgesi vardır (@thm:eei-courant).
- Sınır $V$ hızıyla hareket ettiğinde basit bir özdeğer $-\int_{\partial U} (\partial_\nu \varphi)^2 \, V \cdot \nu \, dS$ hızıyla değişir (@prop:eei-hadamard). Alanı sabit olan bölgeler arasında $\lambda_1$'i en küçük olan disktir (@eq:eei-faber-krahn içinde ifade edildi).
- $2 < p < 2^*$ için $-\Delta u = |u|^{p-2} u$ denkleminin en küçük enerjili pozitif bir çözümü vardır (@thm:eei-ground-state). $p \ge 2^*$ için yıldız biçimli bir bölgenin pozitif çözümü yoktur (@thm:eei-pohozaev).
- $-\Delta u = f(u)$'nun bir çözümü, enerjinin her yöndeki ikinci türevi $\ge 0$ ise kararlıdır (@def:eei-stable). $-\Delta v \ge f'(u) v$'nin pozitif bir $v$ çözümü bunu ispatlar (@prop:eei-positive-stable).
- Düzlemde $-\Delta u = u - u^3$'ün $\partial_y u > 0$ olan her sınırlı çözümü, bir yönde $\tanh \frac{s}{\sqrt2}$ profilidir (@thm:eei-de-giorgi-plane).
- Ters yineleme, simetri olmadan, bir matrisin $\lambda_1$'i için her adımda üst ve alt sınırlar verir (@alg:eei-principal). Bir ızgarada arama düğüm bölgelerini sayar (@alg:eei-nodal).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\rho$ | bir zarın yoğunluğu, iki pozitif sınır arasında bir fonksiyon | @sec:eei-opening |
| $a(u, v)$ | bir eliptik operatörün çift doğrusal biçimi, a(u, v) olarak | @sec:eei-symmetric |
| $\langle u, v \rangle_\rho$ | iki fonksiyonun çarpımının rho yoğunluğuyla integrali | @sec:eei-symmetric |
| $\lambda_k$ | simetrik bir eliptik operatörün, artan sırada ve yinelemeyle, k numaralı özdeğeri, \lambda_k olarak | @sec:eei-symmetric |
| $\varphi_k$ | k numaralı özdeğer için bir özfonksiyon, \varphi_k olarak | @sec:eei-symmetric |
| $\mu_k$ | artan sırada ve yinelemeyle, k numaralı Neumann özdeğeri, \mu_k olarak | @sec:eei-neumann |
| $\psi_k$ | k numaralı Neumann özdeğeri için bir özfonksiyon, \psi_k olarak | @sec:eei-neumann |
| $\lambda_1(L)$ | bir L eliptik operatörünün esas özdeğeri, \lambda_1(L) olarak | @sec:eei-principal |
| $\Phi_t$ | her x noktasını x + tV(x)'e götüren dönüşüm | @sec:eei-shape |
| $U_t$ | U bölgesinin, her x noktasını x + tV(x)'e götüren dönüşüm altındaki görüntüsü | @sec:eei-shape |
| $2^*$ | 2 üssünün Sobolev üssü 2n/(n - 2), n en çok 2 ise sonsuz | @sec:eei-ground-state |
| $J(w)$ | kritik noktaları, p - 1 kuvvetli denklemin çözümleri olan enerji, J(w) olarak | @sec:eei-ground-state |
| $E(u)$ | Allen-Cahn denkleminin enerjisi, E(u) olarak | @sec:eei-stable |

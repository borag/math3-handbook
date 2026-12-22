---
title: Özet
source: content/N5-complex-analysis/13-elliptic/summary.md
source_hash: "5614af84"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kafes, $\omega_2/\omega_1 \notin \mathbb{R}$ olacak biçimde $\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ kümesidir. Eliptik fonksiyon, her $\omega \in \Lambda$ elemanı bir periyodu olan meromorf bir fonksiyondur. Bu fonksiyon, $\mathbb{C}/\Lambda$ karmaşık torunun üzerinde tanımlı bir fonksiyondur ve temel paralelkenar her sınıftan bir nokta içerir (@def:ell-lattice, @def:ell-elliptic-function, @def:ell-fundamental-parallelogram, @def:ell-torus).
- Liouville teoremleri dört şey söyler. Kutbu olmayan bir eliptik fonksiyon sabittir. Bir paralelkenardaki rezidülerin toplamı $0$'dır. Sıfırların ve kutupların sayısı aynıdır, bu sayıya mertebe denir. Sıfırların toplamından kutupların toplamı çıkarılınca sonuç $\Lambda$ içinde kalır. Mertebesi $1$ olan eliptik fonksiyon yoktur (@thm:ell-liouville-constant, @thm:ell-residue-sum, @thm:ell-zeros-poles, @thm:ell-abel, @cor:ell-no-order-one).
- $\sum' |\omega|^{-s}$ serisi $s > 2$ için yakınsar (@prop:ell-lattice-sum). $\wp(z) = z^{-2} + \sum' ((z - \omega)^{-2} - \omega^{-2})$ bir çift fonksiyondur ve mertebesi $2$ olan bir eliptik fonksiyondur. Laurent serisi $z^{-2} + \sum (2n + 1) G_{2n+2} z^{2n}$ biçimindedir (@def:ell-wp, @thm:ell-wp-elliptic, @def:ell-eisenstein, @prop:ell-wp-laurent).
- $\wp'^2 = 4\wp^3 - g_2\wp - g_3$ olur; burada $g_2 = 60 G_4$ ve $g_3 = 140 G_6$'dır (@thm:ell-differential-equation). Yarım periyotlardaki $e_1, e_2, e_3$ değerleri, üçüncü dereceden bu polinomun birbirinden farklı kökleridir (@prop:ell-distinct-roots). Her eliptik fonksiyon $R_1(\wp) + \wp' R_2(\wp)$ biçimindedir (@thm:ell-rational-in-wp).
- $z \mapsto (\wp(z), \wp'(z))$, toru, sonsuzdaki bir noktayla birlikte $y^2 = 4x^3 - g_2 x - g_3$ eliptik eğrisi üzerine birebir örten biçimde götürür (@def:ell-elliptic-curve, @prop:ell-torus-curve). Toplama teoremi $\wp(z + w)$ değerini verir ve kiriş çizimi eğriyi $\mathbb{C}/\Lambda$ ile izomorf bir grup yapar (@thm:ell-addition, @eq:ell-group-law).
- $\wp$, $\int dt/\sqrt{4t^3 - g_2 t - g_3}$ eliptik integralini tersine çevirir ve yarım periyotlar tam integrallerdir (@def:ell-elliptic-integral, @eq:ell-inversion). Bir sarkacın periyodu $4\sqrt{L/g} \, K(\sin\frac{\theta_0}{2})$ değerindedir (@eq:ell-pendulum).
- Aritmetik-geometrik ortalama ikinci mertebeden yakınsar ve $\int_0^{\pi/2} (a^2\cos^2\varphi + b^2\sin^2\varphi)^{-1/2} d\varphi = \pi/(2M(a, b))$ olur. Bu ortalama, birkaç adımda $K(k)$ değerini ve gerçek periyotları verir (@def:ell-agm, @thm:ell-agm-period, @eq:ell-half-period).
- Ölçekleme farkıyla kafesler, $|\operatorname{Re}\tau| \le \frac12$, $|\tau| \ge 1$ temel bölgesiyle, $\mathbb{H}$ noktalarının modüler grup $\mathrm{SL}_2(\mathbb{Z})$ altındaki sınıflarıdır (@def:ell-modular-group, @prop:ell-similar-lattices, @prop:ell-fundamental-domain). $1728 g_2^3/(g_2^3 - 27 g_3^2)$ ile verilen j-değişmezi bunları sınıflandırır ve her eliptik eğri bir kafesten gelir (@def:ell-j-invariant, @thm:ell-uniformization).

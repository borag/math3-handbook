---
title: "Eğrilikten kapalı formlar"
source: content/G8-riemannian-geometry/02-levi-civita-connection/10-lcc-link-g11.md
source_hash: "ee1158ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım ileriye, karakteristik sınıflara bakar. Kitabın sonraki hiçbir kısmı onu kullanmaz.

## Eğriliğin polinomları {#sec:lcc-g11-link}

@prop:lcc-bianchi gereğince $\frac{i}{2\pi} \operatorname{tr} \Omega$ formu her karmaşık $E$ demeti için kapalıdır ve sınıfı koneksiyona bağlı değildir. $\mathbb{C}P^1$ üzerindeki totolojik demette integrali, @eq:lcc-tautological-integral gereğince, $-1$'dir. Kapalı ve yönlendirilmiş bir yüzey üzerindeki her karmaşık demet için integral bir tam sayıdır; bunu G11 ispatlar. Bu sınıf $E$'nin birinci Chern sınıfıdır.

İz, matrisler üzerinde $f(a^{-1} B a) = f(B)$ olan bir $f$ polinomunun bir örneğidir. Başka örnekler $\operatorname{tr}(B^k)$ ve $\det(1 + tB)$'nin katsayılarıdır. $2$-formlar değişmeli olduğundan $f(\Omega)$ anlamlıdır. Bianchi özdeşliğine göre kapalıdır:
$$ d \operatorname{tr}(\Omega^k) = k \operatorname{tr}(d\Omega \wedge \Omega^{k - 1}) = k \operatorname{tr}\big( (\Omega \wedge \omega - \omega \wedge \Omega) \wedge \Omega^{k - 1} \big) = 0 . $$
Chern ve Weil, $f$'yi $f(\Omega)$'nın sınıfına gönderen dönüşümü buldu. G11 vektör demetlerinin karakteristik sınıflarını ondan kurar. Bir polinom daha, çarpık simetrik matrisler üzerinde determinantın bir karekökü, Gauss, Bonnet ve Chern teoremine götürür.

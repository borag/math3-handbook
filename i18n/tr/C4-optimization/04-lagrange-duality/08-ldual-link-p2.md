---
title: "Bağlantı: en büyük entropi ve en çok olabilirlik"
source: content/C4-optimization/04-lagrange-duality/08-ldual-link-p2.md
source_hash: "60d9d72b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:ldual-applications kısmındaki dual problemler, istatistiğin bilinen problemlerinin başka bir biçimidir. Bu kısım onları P2'nin kestiricileriyle okur. Sonraki bölümler bu kısma dayanmaz.

## Üstel ailenin iki görünümü {#sec:ldual-link-mle link=P2}

Sonlu bir sonuç kümesinde, $T(k) = f_k$ istatistiğiyle, @prop:ldual-max-entropy içindeki $p_\theta$ dağılımları doğal biçimde bir [[exponential-family|üstel aile]] oluşturur (@def:pest-exponential-family). Burada $h = 1$ alınır, doğal parametre $\theta$'dır ve log-normalleştirici $A(\theta) = \log Z(\theta)$'dır. Sonuçlardan $k_1, \dots, k_n$ örneklemini alın ve $m = \frac1n \sum_i f_{k_i}$, $T$'nin örneklem ortalaması olsun. $\theta$'nın log-olabilirliği şudur:
$$ \ell_n(\theta) = \sum_i \big( \langle \theta, f_{k_i} \rangle - \log Z(\theta) \big) = -n \big( \log Z(\theta) - \langle \theta, m \rangle \big) = -n \, \phi(\theta) . $$
Demek ki ailedeki en çok olabilirlik kestirimi, en büyük entropi probleminin $\phi$ dual fonksiyonunun minimum noktasıdır. Bu kestirimin koşulu, yani @prop:mle-expfam önermesinin $d$ parametreli biçimine göre $T$'nin $\hat\theta$ altındaki ortalamasının örneklem ortalamasına eşit olması, @prop:ldual-max-entropy ispatındaki $\nabla \phi(\theta^*) = 0$ koşuludur. İki problem bir dual çifttir. En büyük entropi, ortalamalar üzerindeki kısıtlar altında bir dağılım seçer; en çok olabilirlik ise kısıt olmadan bir ailede bir parametre seçer. Optimal değerleri aynıdır: en büyük entropi $H(p_{\hat\theta}) = \phi(\hat\theta) = -\ell_n(\hat\theta) / n$'dir.

Dualite boşluğunun P2'de bir adı vardır. Ortalamaları $m$ olan bir $p$ dağılımı için
$$ \log Z(\theta) - \langle \theta, m \rangle - H(p) = \sum_k p_k \log \frac{p_k}{p_\theta(k)} = D(p \,\|\, p_\theta) , $$
bu da [[kullback-leibler-divergence|Kullback-Leibler ıraksaması]]dır. @eq:ldual-entropy-bound sınırı Gibbs eşitsizliğidir (@thm:mle-gibbs) ve boşluk ancak ve ancak $p = p_\theta$ ise sıfırdır. P2'de en çok olabilirlik kestiricisinin tutarlılığının ispatı, gerçek dağılım ve model için aynı eşitsizliği kullanır.

@sec:ldual-fenchel kısmındaki Fenchel dualitesi, P2'nin cezalandırılmış kestiricilerini aynı biçimde ele alır. @def:ols-ridge içindeki ridge kestiricisi, bu bölümün gösterimiyle $\frac12 \lVert Ax - b \rVert^2 + \frac\tau2 \lVert x \rVert^2$ fonksiyonunu minimize eder. Fenchel duali $\langle b, y \rangle - \frac12 \lVert y \rVert^2 - \frac{1}{2\tau} \lVert A^{\mathsf T} y \rVert^2$ fonksiyonunu maksimize etmektir; çözümü $y^* = \tau (A A^{\mathsf T} + \tau I)^{-1} b$'dir ve @eq:ldual-fenchel-kkt şunu verir:
$$ x^* = \tfrac1\tau A^{\mathsf T} y^* = A^{\mathsf T} (A A^{\mathsf T} + \tau I)^{-1} b . $$
Bu, $n \times n$ boyutlu bir matris yerine $m \times m$ boyutlu bir matrisle yazılmış olan $(A^{\mathsf T} A + \tau I)^{-1} A^{\mathsf T} b$ kestiricisinin ta kendisidir. Gözlem sayısı parametre sayısından azsa daha ucuz biçim budur ve çekirdekli SVM'de olduğu gibi veriyi yalnızca iç çarpımlar yoluyla kullanır. @eq:ldual-lasso-dual lasso duali, 1-normu cezası için aynı rolü oynar.

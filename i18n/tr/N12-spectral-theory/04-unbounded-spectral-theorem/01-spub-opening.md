---
title: Doğru üzerinde Laplasyen
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/01-spub-opening.md
source_hash: "2e7dcc2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H^2(\mathbb{R})$ üzerinde $A = -\frac{d^2}{dx^2}$ olsun. @prop:fpde-laplacian-multiplier gereğince $-u''$'nün dönüşümü $4\pi^2 \xi^2 \hat u$'dur ve @prop:sadj-laplacian önermesinin ispatı, $M_{4\pi^2 \xi^2}$, $L^2(\mathbb{R})$ içindeki maksimal tanım kümesi üzerinde olmak üzere,
$$ A = \mathcal{F}^{-1} M_{4\pi^2 \xi^2} \mathcal{F} , $$ {#eq:spub-laplacian-line}
olduğunu gösterir. Demek ki $A$ öz-eşleniktir ve spektrumu, $4\pi^2 \xi^2$'nin esas görüntüsü olan $[0, \infty)$'dur (@thm:ubd-multiplication-spectrum). Özdeğeri yoktur, çünkü $4\pi^2 \xi^2$'nin her düzey kümesinin en çok iki noktası vardır. Sınırsızdır: $u_a(x) = e^{-\pi a^2 x^2}$ için $\lVert A u_a \rVert / \lVert u_a \rVert$, $a^2$ gibi büyür.

@eq:spub-laplacian-line, spektral teoremin ne söylemesi gerektiğini sezdirir. Bir $\Omega \subseteq \mathbb{R}$ Borel kümesi için $\chi_\Omega(4\pi^2 \xi^2)$ çarpanı ortogonal bir izdüşümdür ve
$$ E(\Omega) = \mathcal{F}^{-1} M_{\chi_\Omega(4\pi^2 \xi^2)} \mathcal{F} $$ {#eq:spub-laplacian-projections}
$\mathbb{R}$ üzerinde, @def:spbd-pvm anlamında izdüşüm değerli bir ölçüdür (@fig:spub-opening). Plancherel teoremi (@thm:plch-plancherel) gereğince spektral ölçüleri $\mu_u(\Omega) = \lVert E(\Omega) u \rVert^2 = \int_{\{ 4\pi^2 \xi^2 \in \Omega \}} |\hat u(\xi)|^2 \, d\xi$'dir; bunlar $[0, \infty)$ üzerinde $\int \lambda^2 \, d\mu_u = \int (4\pi^2 \xi^2)^2 |\hat u(\xi)|^2 \, d\xi$ olan sonlu ölçülerdir. Bu, ancak ve ancak $\xi^2 \hat u \in L^2$, yani $u \in H^2(\mathbb{R}) = D(A)$ ise sonludur. Demek ki $D(A)$ spektral ölçülerden okunur ve $E$'nin desteği sınırsızdır.

$[0, \infty)$ üzerinde sınırlı bir $f$ Borel fonksiyonu için $f(A) = \mathcal{F}^{-1} M_{f(4\pi^2 \xi^2)} \mathcal{F}$ alınır. $f(\lambda) = e^{-t\lambda}$ ile bu, $e^{-4\pi^2 t \xi^2}$ ısı çarpanıdır (@thm:fpde-heat), dolayısıyla $e^{-tA} u$, $u$'nun @def:fpde-heat-kernel tanımındaki ısı çekirdeğiyle evrişimidir. $f(\lambda) = e^{-it\lambda}$ ile, Schrödinger denklemini çözen $e^{-4\pi^2 i t \xi^2}$ çarpanıdır (@thm:fpde-schrodinger).

Geriye iki soru kalır. Elde bir Fourier dönüşümü olmadan, her öz-eşlenik operatörün @eq:spub-laplacian-projections eşitliğindeki gibi izdüşüm değerli bir ölçüsü var mıdır? Ve $f(\lambda) = \lambda$ gibi sınırsız bir $f$ için $f(A)$ ve tanım kümesi nasıl tanımlanır? İkinci soruyu @sec:spub-integrals, birincisini @sec:spub-theorem yanıtlar.

::: check chk:spub-opening
1. $u_a(x) = e^{-\pi a^2 x^2}$ için, $\hat u_a(\xi) = a^{-1} e^{-\pi \xi^2 / a^2}$'yi kullanarak $\lVert A u_a \rVert^2 / \lVert u_a \rVert^2$'yi bulun.
2. $E([0, 4\pi^2])$'nin görüntüsünü, elemanlarının dönüşümleriyle betimleyin. $e^{-\pi x^2}$ bu görüntünün içinde midir?
:::

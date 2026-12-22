---
title: Özet
source: content/N2-multivariable-calculus/07-extrema/summary.md
source_hash: "1f13f232"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Türevlenebilir bir fonksiyonun iç noktadaki yerel ekstremumunda gradyan sıfırdır (@thm:fermat-rn). $\nabla f(\mathbf{a}) = \mathbf{0}$ olan bir nokta kritik noktadır (@def:critical-point). Her kritik nokta bir ekstremum olmak zorunda değildir. Sınırdaki bir ekstremum ya da türevi olmayan bir noktadaki ekstremum, kritik nokta olmak zorunda değildir.
- Simetrik bir matris, özdeğerlerinin işaretlerine göre pozitif tanımlı, negatif tanımlı, belirsiz ya da yarı tanımlıdır. Pozitif tanımlı bir form $\mathbf{h}^{\mathsf T} A \mathbf{h} \ge \lambda_{\min} \lVert \mathbf{h} \rVert^2$ eşitsizliğini sağlar (@lem:ext-definite-bound). $2 \times 2$ bir matris için determinant ve köşegen elemanlardan biri karar verir (@prop:ext-two-by-two-forms).
- $C^2$ bir fonksiyonun kritik noktasında Hesse matrisi pozitif tanımlıysa kesin yerel minimum, negatif tanımlıysa kesin yerel maksimum vardır. Belirsizse ekstremum yoktur (@thm:second-derivative-test-rn). İki değişkende $D = f_{xx} f_{yy} - f_{xy}^2 > 0$ ise $f_{xx}$'in işaretinde bir ekstremum vardır, $D < 0$ ise eyer noktası vardır (@prop:two-by-two-test).
- Ekstremumu olmayan bir kritik nokta bir eyer noktasıdır (@def:saddle-point). Hesse matrisi tekilse test bir şey söylemez ve daha yüksek mertebeden terimler karar verir. $x^2 \pm y^4$ ve maymun eyeri bunun örnekleridir. Bir noktadan geçen her doğru üzerinde minimum olması, o noktada minimum olduğunu göstermez (@ex:ext-peano).
- Kompakt bir küme üzerinde sürekli bir fonksiyon, ekstremumlarını iç kritik noktalarda ya da sınırda alır (@prop:ext-candidates): değerleri karşılaştırın. $\mathbb{R}^n$ üzerinde sürekli ve koersif bir fonksiyonun global minimumu vardır (@prop:ext-coercive-min).
- $\lVert A\mathbf{x} - \mathbf{b} \rVert^2$ hata karesinin gradyanı $2A^{\mathsf T}(A\mathbf{x} - \mathbf{b})$'dir ve minimum noktaları normal denklemlerin çözümleridir (@prop:least-squares-minimum).
- Açık bir dışbükey küme üzerinde $C^2$ bir fonksiyon, ancak ve ancak Hesse matrisi her yerde pozitif yarı tanımlı olduğunda dışbükeydir (@prop:ext-convex-hessian) ve dışbükey bir fonksiyonun her kritik noktası global minimumdur (@thm:convex-critical-global).
- Gradyan inişi $-\nabla f$ yönünde adım atar (@alg:gradient-descent). Kuadratik bir fonksiyonda sabit adımla $0 < t < 2/\lambda_{\max}$ için yakınsar. En iyi durumda her adımda $(\kappa - 1)/(\kappa + 1)$ çarpanıyla yakınsar ve $\kappa = \lambda_{\max}/\lambda_{\min}$ büyükse bu yavaştır.

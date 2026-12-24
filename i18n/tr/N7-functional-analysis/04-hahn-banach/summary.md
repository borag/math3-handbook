---
title: "Özet"
source: content/N7-functional-analysis/04-hahn-banach/summary.md
source_hash: "12532c82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Genişletme problemi, $X$ üzerinde, bir alt uzay üzerindeki sınırlı bir $f$ fonksiyonelini aynı normla genişleten sınırlı bir fonksiyonel ister (@sec:hahn-examples). Düzlemde genişleme, norma göre, tek olabilir ya da olmayabilir (@ex:hahn-plane). $c \subseteq \ell^\infty$ üzerindeki limitin göze çarpan bir genişlemesi yoktur (@ex:hahn-limit).
- Alt doğrusal bir fonksiyonel alt toplamsal ve pozitif homojendir (@def:hahn-sublinear). Bir adım, $f \le p$ olan bir fonksiyoneli, $[a, b]$ aralığındaki herhangi bir değerle bir boyut daha genişletir (@prop:hahn-one-step) ve @alg:hahn-one-step çokyüzlü bir $p$ için bu aralığı hesaplar. Zorn lemması Hahn-Banach teoremini, yani $X$'in tamamına bir $F \le p$ genişlemesini verir (@thm:hahn-dominated). Ayrılabilir bir uzay seçim gerektirmez (@prop:hahn-separable-case) ve karmaşık biçim gerçek biçimden çıkar (@thm:hahn-complex).
- Bir alt uzay üzerindeki her sınırlı fonksiyonel aynı normla genişler ve her $x_0 \ne 0$ için bir normlayan fonksiyonel vardır (@thm:hahn-norming). Demek ki dual noktaları ayırır ve $\lVert x \rVert$, $\lVert f \rVert \le 1$ olan $|f(x)|$'lerin en büyüğüdür (@cor:hahn-separates-points). Bir alt uzaya uzaklık, sıfırlayanı üzerinden bir maksimumdur (@prop:hahn-distance). Sonlu boyutlu alt uzaylar tümlenmiştir (@prop:hahn-finite-complemented) ve duali ayrılabilir olan bir uzay ayrılabilirdir (@prop:hahn-dual-separable).
- $X^{**}$ ikinci duali, dualin dualidir ve $J$ kanonik gömmesi $X$'i $(J x)(f) = f(x)$ ile onun içine gönderir (@def:hahn-bidual). $J$ normu korur (@prop:hahn-bidual-isometry). $1 < p < \infty$ için $\ell^p$'de örtendir, ikinci duali $\ell^\infty$ olan $c_0$ için ise değildir (@ex:hahn-bidual-c0). $J(X)$'in kapanışı $X$'in bir tamlamasıdır.
- Dışbükey ve yutucu bir $C$ kümesinin $p_C$ Minkowski fonksiyoneli alt doğrusaldır (@def:hahn-gauge, @prop:hahn-gauge). Açık bir $C$ için $C = \{ p_C < 1 \}$ olur. @alg:hahn-gauge dışbükey bir çokgenin ölçerini hesaplar.
- Açık bir dışbükey küme ile onunla ayrık bir dışbükey küme, kapalı bir hiperdüzlemin iki yanında kalır (@thm:hahn-separation-open). Kapalı bir dışbükey küme ile onunla ayrık kompakt bir dışbükey küme kesin olarak ayrılabilir (@thm:hahn-separation-strict), dolayısıyla her kapalı dışbükey küme kapalı yarı uzayların bir kesişimidir (@cor:hahn-closed-convex). Yoğun bir alt uzay bir noktadan ayrılamaz (@ex:hahn-dense-subspace). @alg:hahn-separate düzlemin iki sonlu kümesi arasında bir doğru bulur.
- Bir Banach limiti, $\ell^\infty$ üzerinde, $L(\mathbf{1}) = 1$ olan ve kaydırma altında değişmeyen pozitif bir fonksiyoneldir (@def:hahn-banach-limit). Banach limitleri vardır ve $\liminf$ ile $\limsup$ arasında kalırlar (@thm:hahn-banach-limit-exists). Tam karelerin limiti her Banach limitinde $0$'dır (@ex:hahn-squares). $\ell^\infty$'un duali $\ell^1$'den daha büyüktür (@cor:hahn-ellinfty-dual).
- $\mathbb{R}^n$ içinde dışbükey optimizasyonun ayırma teoremleri en yakın noktalardan çıkar. Bir normlu uzayda bunlar Hahn-Banach teoremini gerektirir ve bazıları sonsuz boyutta bozulur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $p_C$ | bir $C$ kümesinin Minkowski fonksiyoneli, $p_C(x) = \inf \{ t > 0 : x \in tC \}$ | @sec:hahn-minkowski |
| $X^{**}$ | bir $X$ normlu uzayının ikinci duali, dualinin duali | @sec:hahn-bidual |
| $J$ | bir $X$ normlu uzayından ikinci dualine kanonik gömme, $(Jx)(f) = f(x)$ | @sec:hahn-bidual |

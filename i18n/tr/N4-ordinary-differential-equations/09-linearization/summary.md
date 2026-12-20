---
title: Özet
source: content/N4-ordinary-differential-equations/09-linearization/summary.md
source_hash: "5895109e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin denge noktası, $\mathbf{f}$ fonksiyonunun bir sıfırıdır (@eq:lzn-system). Sarkaç, avcı-av sistemi, rekabet eden türler ve SIR modeli (@eq:lzn-sir) yalıtılmış denge noktalarına sahiptir. SIR modelinde ise denge noktalarının bütün bir doğru parçası vardır. SIR modelinin eşiği $\rho = \gamma/\beta$ değeridir: enfekte olanlar ancak ve ancak $S > \rho$ iken artar (@ex:lzn-sir).
- $\mathbf{p}$ noktasındaki doğrusallaştırma, $A = D\mathbf{f}(\mathbf{p})$ Jacobi matrisi ile $\mathbf{y}' = A\mathbf{y}$ denklemidir (@def:lzn-linearization). $\mathbf{p}$ noktasında zaman-$t$ dönüşümünün türevi $e^{tA}$ ifadesidir (@prop:lzn-flow-derivative), ama bu tek başına $t \to \infty$ hakkında bir şey söylemez.
- Her $\varepsilon > 0$ için, $(A\mathbf{y}, \mathbf{y})_* \le (\alpha + \varepsilon)|\mathbf{y}|_*^2$ eşitsizliğini sağlayan bir iç çarpım vardır. Burada $\alpha$, özdeğerlerin gerçek kısımlarının en büyüğüdür (@lem:lzn-adapted). Öklid normu, $\mathbf{0}$'a yakınsayan çözümler boyunca büyüyebilir (@fig:lzn-adapted-norm).
- $A$ matrisinin bütün özdeğerlerinin gerçek kısmı negatifse, $\mathbf{p}$ yakınındaki çözümleri her $\mu < -\alpha$ hızıyla çeker (@thm:lzn-attracting). Hepsinin gerçek kısmı pozitifse, yakındaki çözümler uzaklaşır (@prop:lzn-repelling).
- Hiçbir özdeğerin gerçek kısmı $0$ değilse denge noktası hiperboliktir (@def:lzn-hyperbolic) ve bu durumda $\mathbb{R}^n = E^s \oplus E^u$ olur. Hiperbolik bir denge noktasının yakınında akış, doğrusallaştırmasına topolojik eşleniktir (@def:lzn-conjugate, @thm:lzn-hartman-grobman). Bir boyutta eşleniklik, bir noktaya ulaşma süresinden kurulur (@prop:lzn-one-dimension). Bir eşleniklik yörüngeleri ve zamanın yönünü korur, ama düğüm ile odak arasındaki farkı ve hızları korumaz.
- Hiperbolik bir denge noktasının kararlı kümesi pürüzsüz bir manifolddur. $\mathbf{p}$ yakınında, $E^s$ uzayından $E^u$ uzayına giden ve $E^s$'ye teğet olan bir dönüşümün grafiğidir (@def:lzn-stable-set, @thm:lzn-stable-manifold). Küçük bir Lipschitz doğrusal olmayan terimi olan düzlemsel bir eyer için, sınırlı fonksiyonlar üzerindeki bir büzülme grafiği verir (@prop:lzn-planar-saddle). $E^s$'nin geri görüntüleri ona yakınsar (@fig:lzn-graph-transform).
- Düzlemsel bir eyerin manifoldlarının kolları, eyere yakın bir noktadan bir özvektör boyunca integral alınarak hesaplanır: kararsız kollar için ileri, kararlı kollar için geriye doğru (@alg:lzn-unstable-manifold). Sönümlü Duffing denkleminde kararlı manifold, iki çukurun çekim havzalarını ayırır (@fig:lzn-stable-manifold).
- Bir merkezde yüksek mertebeden terimler belirleyicidir: $x' = -y + \varepsilon x r^2$, $y' = x + \varepsilon y r^2$ sistemi, $\varepsilon$'un işaretine göre çeker, iter ya da kapalı yörüngelere sahiptir (@prop:lzn-center-fails).
- Hiperbolik denge noktaları, bir parametredeki küçük değişikliklerde varlığını korur. Eyer-düğüm çatallanmasında bir düğüm ile bir eyer birleşir ve yok olur (@eq:lzn-saddle-node). Hopf çatallanmasında bir çift karmaşık özdeğer sanal ekseni keser ve yarıçapı yaklaşık $\sqrt\mu$ olan bir periyodik yörünge doğar (@thm:lzn-hopf, @fig:lzn-hopf).

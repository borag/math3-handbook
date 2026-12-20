---
title: Özet
source: content/D1-discrete-mathematics/12-matchings/summary.md
source_hash: "2d448107"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Eşleme, hiçbir ikisinin ortak ucu olmayan ayrıtlardan oluşan bir kümedir; mükemmel eşleme her köşeyi örter (@def:matching, @def:perfect-matching). Köşe örtüsü, her ayrıta değen bir köşe kümesidir (@def:vertex-cover). Her zaman $\nu(G) \le \beta(G)$ olur, bu yüzden aynı büyüklükte bir eşleme ile bir örtü birbirinin en iyi olduğunu ispatlar (@prop:match-weak-duality).
- Hall teoremi: tarafları $X$ ve $Y$ olan bir iki parçalı çizgenin, ancak ve ancak her $S \subseteq X$ için $\lvert N(S) \rvert \ge \lvert S \rvert$ ise $X$'i örten bir eşlemesi vardır (@thm:hall). $k \ge 1$ olmak üzere her $k$-düzenli iki parçalı çizgenin bir mükemmel eşlemesi vardır ve her Latin dikdörtgen bir Latin kareye genişletilebilir.
- Kőnig teoremi: iki parçalı bir çizgede $\nu(G) = \beta(G)$ olur (@thm:konig). Sıfır ve birlerden oluşan bir tabloda, hiçbir ikisi aynı sırada olmayan birlerin en büyük sayısı, bütün birleri içeren sıraların en küçük sayısına eşittir.
- Artırıcı yol, iki serbest köşe arasındaki bir değişimli yoldur (@def:augmenting-path). Bu yol boyunca değişim daha büyük bir eşleme verir; Berge teoremi, bir eşlemenin ancak ve ancak artırıcı yolu yoksa en büyük olduğunu söyler (@thm:berge).
- İki parçalı çizgeler için @alg:bipartite-matching, $X$'in her köşesinden sırayla bir artırıcı yol arar ve $n (n + m)$ ile orantılı sürede bir en büyük eşleme bulur. Son araması bir en küçük köşe örtüsü ya da Hall koşulunu sağlamayan bir küme verir.
- Kararlı eşlemede, birbirini kendi eşlerine tercih eden hiçbir çift yoktur (@def:stable-matching). Gale ve Shapley algoritması en çok $n^2$ tekliften sonra bir kararlı eşleme bulur (@alg:gale-shapley, @thm:gale-shapley); bu eşleme, teklif eden taraf için en iyi kararlı eşlemedir.
- Tutte teoremi: bir çizgenin, ancak ve ancak her $S$ köşe kümesi için $\operatorname{odd}(G - S) \le \lvert S \rvert$ ise bir mükemmel eşlemesi vardır (@thm:tutte). Bu yüzden köprüsü olmayan her 3-düzenli çizgenin bir mükemmel eşlemesi vardır (@thm:match-petersen).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\nu(G)$ | $G$'nin bir eşlemesinin büyüklüğünün en büyük değeri | @sec:matchings-covers |
| $\beta(G)$ | $G$'nin bir köşe örtüsünün büyüklüğünün en küçük değeri | @sec:matchings-covers |
| $\operatorname{odd}(H)$ | $H$'nin tek sayıda köşesi olan bileşenlerinin sayısı | @sec:tutte-theorem |

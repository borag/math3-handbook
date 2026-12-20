---
title: Özet
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/summary.md
source_hash: "dd3f6a87"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Genel konumda bulunan sonlu bir kümenin bir noktası, ancak ve ancak diğer üç noktanın oluşturduğu hiçbir üçgenin içinde değilse dışbükey örtünün bir köşesidir (@prop:cgeo-corner). Böylece dörtlü kümeler dışbükey konumu belirler (@cor:cgeo-four). Monoton zincir, bir sıralamadan sonra vektörel çarpımın işaretiyle örtüyü hesaplar (@alg:cgeo-hull).
- Genel konumda $n$ doğru, $2n$ sınırsız ve $\binom{n-1}{2}$ sınırlı bölge oluşturur (@prop:cgeo-bounded). $n$ kırmızı ve $n + 1$ mavi nokta için $n$ doğru renkleri ayırır, bir çember üzerindeki noktalar ise $n - 1$ doğrunun yetmediğini gösterir. Bu, IMO 2013 sorusunu çözer (@prop:cgeo-colombian).
- Bir nokta etrafında dönen bir doğru, solundaki noktaların sayısını her seferinde bir değiştirir. Pivotun değişmesi bu sayıyı korur (@lem:cgeo-swap). Bu yüzden solunda $\lfloor (n-1)/2 \rfloor$ nokta bulunan bir doğruyla başlayan yel değirmeni, her noktayı sonsuz kez pivot olarak kullanır. Bu, IMO 2011 sorusunu çözer (@prop:cgeo-windmill). Açıya göre sıralanmış noktalar üzerinde yapılan bir yürüyüş, bir kırmızı ve bir mavi noktadan geçen ve iki rengi de ikiye bölen bir doğru bulur (@prop:cgeo-red-blue).
- Her çokgenin bir köşegeni vardır (@lem:cgeo-diagonal). $n$ köşeli bir çokgenin her üçgenlemesinde $n - 3$ köşegen ve $n - 2$ üçgen bulunur (@thm:cgeo-triangulation). Köşelerin üç renkle boyanması, her galeriye $\lfloor n/3 \rfloor$ nöbetçi yerleştirir ve tarak biçimli galeri bu kadar nöbetçi ister (@thm:cgeo-art-gallery). Düzgün $2m$ kenarlı bir çokgenin üçgenlere ayrışımında, iki kenarı iyi olan ikizkenar üçgenlerin sayısı en çok $m$'dir. Bu, IMO 2006 sorusunda 1003 verir (@prop:cgeo-isosceles).
- Kafes noktaları arasındaki bir doğru parçası $\gcd(a, b) + 1$ kafes noktası içerir (@lem:cgeo-segment). Bir kafes çokgeninin alanı $I + B/2 - 1$'dir; çünkü çokgen kesildiğinde iki taraf da toplanır ve dikdörtgenler ile dik üçgenlerde ikisi aynı değeri verir (@thm:cgeo-pick). Bir kafes noktası, ancak ve ancak koordinatları aralarında asalsa orijinden görünür (@prop:cgeo-visible).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $I$ | bir kafes çokgeninin içindeki kafes noktalarının sayısı | @sec:cgeo-lattice |
| $B$ | bir kafes çokgeninin sınırındaki kafes noktalarının sayısı | @sec:cgeo-lattice |

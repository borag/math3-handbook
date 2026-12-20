---
title: Özet
source: content/C4-optimization/05-linear-programming/summary.md
source_hash: "d57a6c7c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir doğrusal program, bir çokyüzlü üzerinde doğrusal bir maliyeti minimize eder. Aylak, artık ve bölünmüş değişkenler her doğrusal programı “$\langle c, x \rangle$ ifadesini minimize edin; kısıtlar: $Ax = b$, $x \ge 0$” standart biçimine getirir (@def:lpsx-linear-program, @def:lpsx-standard-form, @def:lpsx-transportation).
- Taban, $m$ tane bağımsız sütundan oluşan bir listedir. Temel olurlu çözümler, olurlu kümenin uç noktalarıdır. Her çokyüzlü, bir politop ile sonlu üreteçli bir koninin toplamıdır ve sonlu bir optimal değere bir temel olurlu çözümde ulaşılır (@def:lpsx-basic-solution, @def:lpsx-basic-feasible, @prop:lpsx-bfs-extreme, @lem:lpsx-cone-generated, @thm:lpsx-minkowski-weyl, @thm:lpsx-fundamental).
- Simpleks yöntemi bir tabandan komşu bir tabana geçer. İndirgenmiş maliyetler optimalliği test eder ve giren değişkeni seçer. Oran testi çıkan değişkeni seçer ya da maliyetin sınırsız olduğunu ispatlar. Dejenerelik yoksa yöntem durur (@def:lpsx-reduced-cost, @prop:lpsx-cost-identity, @prop:lpsx-optimality-test, @prop:lpsx-ratio-test, @prop:lpsx-unbounded, @def:lpsx-tableau, @prop:lpsx-pivot, @alg:lpsx-tableau, @thm:lpsx-simplex-finite).
- Dejenere bir köşede bir pivot noktayı yerinde bırakabilir ve Dantzig kuralı, Beale örneğinde olduğu gibi, döngüye girebilir. En küçük indisli değişkeni seçen Bland kuralı hiç döngüye girmez (@def:lpsx-degenerate, @prop:lpsx-beale-cycles, @def:lpsx-bland, @thm:lpsx-bland).
- Birinci aşama, yapay değişkenlerin toplamını minimize eder. Bir temel olurlu çözüm bulur, gereksiz satırları siler ya da olurlu nokta bulunmadığını gösteren bir Farkas sertifikası verir. Her doğrusal programın ya olurlu noktası yoktur, ya problem sınırsızdır ya da optimal bir temel olurlu çözümü vardır (@prop:lpsx-phase-one, @alg:lpsx-two-phase, @cor:lpsx-three-outcomes).
- Bir doğrusal programın duali de bir doğrusal programdır. Zayıf dualite tek satırdır ve dualite teoremi hiçbir koşul istemez. Tamamlayıcı gevşeklik optimal çiftleri karakterize eder, optimal dual çözüm son tablodan okunur ve elemanları kısıtların gölge fiyatlarıdır (@def:lpsx-dual, @prop:lpsx-weak-duality, @thm:lpsx-duality, @prop:lpsx-complementary-slackness, @prop:lpsx-four-cases, @prop:lpsx-shadow-prices).
- Matris oyunları için minimaks teoremi dualiteden çıkar ve bir doğrusal program oyunun değerini ve optimal stratejileri hesaplar. Ulaştırma probleminin dualinde fiyatlar fabrikalarda ve pazarlardadır. Klee-Minty küpünde Dantzig kuralı $2^n$ köşenin hepsini dolaşır ama rastgele problemlerde yöntem az sayıda pivot yapar (@def:lpsx-matrix-game, @thm:lpsx-minimax, @alg:lpsx-game, @prop:lpsx-transport-dual, @prop:lpsx-klee-minty).
- Gözden geçirilmiş simpleks yöntemi tablo yerine taban matrisinin bir ayrışımını tutar, onu her pivotta günceller ve seyrek tutar (@alg:lpsx-revised).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A_B$ | $B$ tabanının sütunlarından oluşan $m \times m$ matris | @sec:lpsx-geometry |
| $x_B$ | temel değişkenler, $x_B = A_B^{-1} b$ | @sec:lpsx-geometry |
| $\bar c_j$ | $x_j$ değişkeninin indirgenmiş maliyeti, $\bar c_j = c_j - \langle A_j, y \rangle$ | @sec:lpsx-simplex |

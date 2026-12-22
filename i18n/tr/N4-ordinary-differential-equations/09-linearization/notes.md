---
title: Notlar
source: content/N4-ordinary-differential-equations/09-linearization/notes.md
source_hash: "356c93a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Henri Poincaré'nin bir diferansiyel denklemin tanımladığı eğriler üzerine yazdığı inceleme [@poincare1881a], düzlemde $\frac{dx}{X} = \frac{dy}{Y}$ denklemini, tekil noktaları olan $X$ ve $Y$'nin sıfırları üzerinden inceler. Bu noktaları doğrusal terimlere göre, cols, nœuds, foyers ve centres adını verdiği türlere ayırır. Bunlar bizim eyer, düğüm, odak ve merkez dediğimiz türlerdir. Bir centre noktasında doğrusal terimlerin karar vermediğini gözlemler. Bu, @prop:lzn-center-fails içindeki problemdir. A. M. Lyapunov'un 1892 tarihli tezi, Bölüm 10'un çıkış noktasıdır. Tez, özdeğerlerin hiçbiri $0$ değilse gerçek kısımlarının işaretlerinin kararlılığı belirlediğini ispatladı. Kararlı manifold teoremi J. Hadamard (1901) ve O. Perron (1928) ile başlar. Bu iki matematikçi teoremi bu bölümdeki iki yöntemle ispatladı. Hadamard, @fig:lzn-graph-transform içindeki gibi grafikleri akışla birlikte hareket ettirdi. Perron, @prop:lzn-planar-saddle ispatındaki gibi sınırlı çözümler için bir integral denklemi kullandı.

@thm:lzn-hartman-grobman, birbirinden bağımsız olarak D. M. Grobman [@grobman1959] tarafından Doklady'de yayımlanan kısa bir notta ve Philip Hartman [@hartman1960] tarafından bulundu. Hartman teoremi önce bir sabit nokta yakınındaki dönüşümler için, sonra akışlar için ispatladı. @exr:lzn-hartman-paper onun makalesini izler. Eberhard Hopf periyodik yörüngelerin doğuşu üzerine teoremi 1942'de, Poincaré ve A. A. Andronov'un düzlemsel durumlarından sonra, her boyuttaki sistemler için ispatladı. Makalesinin çevirisi, sonraki gelişmeler üzerine notlarla birlikte Marsden ve McCracken'ın kitabında [@marsden1976] yer alır.

W. O. Kermack ve A. G. McKendrick [@kermack1927] SIR modelini 1927'de yazdı. Makaleleri, enfeksiyondan beri geçen süreye bağlı hızlara izin verir. Sabit hızlar durumunda eşik teoremini ispatlar. Bir salgın ancak duyarlı kişilerin yoğunluğu $\gamma / \beta$ değerini aştığında büyür. Sonra bu yoğunluğu, başlangıçta eşiğin ne kadar üstündeyse eşiğin yaklaşık o kadar altına indirir. Modeli, 1905-06 Bombay vebasındaki ölümlerle karşılaştırdılar (@exr:lzn-kermack-paper).

## Buradan nereye

Bölüm 10, doğrusallaştırmanın yerine Lyapunov fonksiyonlarını koyar. Bu fonksiyonlar @prop:lzn-center-fails içindeki gibi denge noktalarını ele alır ve @thm:lzn-attracting teoreminin bilinmeyen bıraktığı çekim havzasının büyüklüğünü tahmin eder. Bölüm 11 düzlemsel sistemlerin faz portrelerini çizer. Orada eyerlerin kararlı ve kararsız manifoldları, @fig:lzn-competition ve @fig:lzn-stable-manifold içindeki gibi farklı sonuçlara giden bölgeleri ayırır. Bölüm 12, bir Hopf çatallanmasında doğanlar gibi periyodik yörüngeleri ve kararlılıklarını inceler. N10, hiperbolikliği denge noktalarından periyodik yörüngelere ve kaotik dinamiği olan değişmez kümelere genişletir. Orada bir eyerin kararlı ve kararsız manifoldları kesişebilir. N10 çatallanma teorisini da daha ileri götürür. Bu bölümün araçları önceki ciltlerden gelir. A2 Jordan ayrışımını ve spektral yarıçap yakınındaki normları, N2 Jacobi matrisini ve kapalı fonksiyon teoremini, N3 büzülme ilkesini verir.

## Başka kitaplar

[@teschl2012, Bölüm 9] sabit noktalar yakınındaki yerel davranışı ele alır. Kısım 9.1 doğrusal sistemlerin kararlılığını ispatlar. Kısım 9.2, @prop:lzn-planar-saddle içindeki gibi bir Lyapunov-Perron integral denklemiyle $\mathbb{R}^n$ içinde kararlı manifold teoremini ispatlar. Kısım 9.3, @exr:lzn-hartman-paper alıştırmasının özetlediği gibi, $1$ zamanlı dönüşüm üzerinden Hartman-Grobman teoremini ispatlar.

Mathlib'de normlu uzaylar arasındaki bir dönüşümün türevi `fderiv` ve onu kurma kuralları vardır. İki bileşenli bir dönüşüm için `HasFDerivAt.prodMk` bunlardan biridir ve @exr:lzn-lean bunu `HasDerivAt.comp_hasFDerivAt` ve `Real.hasDerivAt_sin` ile birlikte kullanır. Topolojik uzaylar üzerinde akışları, `Flow`, ve aralarındaki yarı eşlenikliklerle faktörleri, `Flow.IsSemiconjugacy` ve `Flow.IsFactorOf`, tanımlar. Bir eşleniklik, bunların homeomorfizma olduğu durumdur. Mathlib'de denge noktaları için bir doğrusallaştırma teoremi, bir Hartman-Grobman teoremi ve bir kararlı manifold teoremi yoktur [@mathlib2026].

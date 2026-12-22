---
title: Özet
source: content/N5-complex-analysis/09-conformal/summary.md
source_hash: "f3a85eb1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir dönüşümün $a$ noktasındaki türevi açıları ve yönlerini koruyorsa dönüşüm $a$ noktasında konformdur (@def:conf-conformal). Türevi tersinir olan bir dönüşüm, ancak ve ancak karmaşık türevlenebilirse ve $f'(a) \ne 0$ ise konformdur (@thm:conf-holomorphic-conformal).
- İki bölgeyi birebir örten bir holomorf dönüşüm birleştiriyorsa bu bölgeler konform denktir (@def:conf-equivalent) ve bu dönüşümün tersi holomorftur (@prop:conf-inverse). Düzlem, disk ile konform denk değildir.
- $\frac{az + b}{cz + d}$ biçimindeki bir Möbius dönüşümü $\hat{\mathbb{C}}$ üzerinde birebir örten bir dönüşümdür, matrisi bir çarpan farkıyla belirlidir ve bileşke, matris çarpımına karşılık gelir (@def:conf-mobius, @thm:conf-mobius-group). $\hat{\mathbb{C}}$ içindeki çemberleri $\hat{\mathbb{C}}$ içindeki çemberlere dönüştürür (@thm:conf-circles).
- Verilen üç noktayı verilen üç noktaya gönderen tek bir Möbius dönüşümü vardır (@prop:conf-three-points, @alg:conf-three-points). Çapraz oran değişmezdir ve ancak ve ancak dört nokta bir çember üzerindeyse gerçektir (@def:conf-cross-ratio, @thm:conf-cross-ratio). Möbius dönüşümleri simetrik noktaları korur (@def:conf-symmetric-points, @thm:conf-symmetry).
- $\frac{z - i}{z + i}$ biçimindeki Cayley dönüşümü $\mathbb{H}$ kümesini $\mathbb{D}$ üzerine örten biçimde dönüştürür (@def:conf-cayley). $\mathbb{D}$ diskinin otomorfizmaları $e^{i\theta} \frac{z - a}{1 - \bar a z}$ dönüşümleridir (@thm:conf-disc-automorphisms), $\mathbb{H}$ için ise determinantı $1$ olan gerçek matrislerdir (@prop:conf-half-plane-automorphisms).
- Schwarz lemması: $f(0) = 0$ koşulunu sağlayan holomorf bir $f \colon \mathbb{D} \to \mathbb{D}$ dönüşümü için $|f(z)| \le |z|$ ve $|f'(0)| \le 1$ olur. Eşitlik yalnızca dönmelerde sağlanır (@thm:conf-schwarz-lemma). Schwarz-Pick lemması $f(0) = 0$ koşulunu kaldırır (@thm:conf-schwarz-pick) ve diskin holomorf dönüşümleri hiperbolik uzaklığı artırmaz (@def:conf-hyperbolic-distance, @cor:conf-hyperbolic-contraction).
- Birim dönüşümden farklı bir Möbius dönüşümünün bir ya da iki sabit noktası vardır ve türünü iz belirler: parabolik, eliptik, hiperbolik ya da loksodromik (@thm:conf-types).
- Kuvvetler dilimleri dilimlere, üstel fonksiyon şeritleri yarı düzlemlere, sinüs ise bir yarım şeridi $\mathbb{H}$ üzerine dönüştürür. Joukowski dönüşümü $z + \frac1z$, diskin dışını düzlemin $[-2, 2]$ aralığı çıkarılmış hâline dönüştürür (@prop:conf-joukowski).
- $\mathbb{H}$ kümesini bir çokgenin üzerine götüren konform dönüşümün türevi $A \prod (z - x_k)^{-\alpha_k}$ biçimindedir (@thm:conf-schwarz-christoffel). Bir dikdörtgen için kenarlar eliptik integrallerdir ve program bunları hesaplar (@alg:conf-schwarz-christoffel).
- Harmonik fonksiyonlar, holomorf dönüşümler altında harmonik kalır (@prop:conf-harmonic-composition). Bu yüzden konform dönüşümler Dirichlet problemlerini bir bölgeden başka bir bölgeye taşır (@cor:conf-dirichlet-transfer).

---
title: "Uniformizasyon teoremi"
source: content/G6-riemann-surfaces/09-uniformization/index.md
source_hash: "3a4682d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok Riemann yüzeyi vardır, ama bunların yalnızca üçü basit bağlantılıdır: $\mathbb{P}^1$ küresi, $\mathbb{C}$ düzlemi ve $\mathbb{D}$ diski (@fig:unfm-opening). Uniformizasyon teoremi budur. Bu bölüm onu potansiyellerle ispatlar. Yüzey üzerindeki bir nokta yük gerçek bir harmonik fonksiyon verir, harmonik fonksiyon da diske giden holomorf bir dönüşüm verir. Böyle bir yük var olamadığında bir dipol küreye giden bir dönüşüm verir. Buradan, her Riemann yüzeyinin üç modelden birinin bir bölüm uzayı olduğu ve sabit eğrilikli bir metriği olduğu çıkar.

::: figure fig:unfm-opening {fig=g6-unfm-opening width=1}
Basit bağlantılı üç Riemann yüzeyi. (a) Pozitif eğrilikli küre. (b) Eğriliği $0$ olan düzlem. (c) Eğriliği negatif olan hiperbolik metriğiyle disk. Eğriler, Kısım 9.7'nin metriklerindeki jeodeziklerdir; kürenin arkasında kesikli çizilmişlerdir.
:::

Kısım 9.1 üç modelin birbirinden farklı olduğunu gösterir ve ispatın planını verir. Kısım 9.2 bir yüzey üzerinde alt harmonik fonksiyonları tanımlar, Kısım 9.3 bunlardan harmonik fonksiyonlar kurar. Kısım 9.4 hangi yüzeylerin, bir nokta yükün potansiyeli olan bir Green fonksiyonuna sahip olduğuna karar verir. Kısım 9.5 teoremi ispatlar. Kısım 9.6 disk tarafından örtülmeyen Riemann yüzeylerini listeler, Kısım 9.7 konform metrikleri inceler ve Picard teoremini ispatlar. Kısım 9.8, Gauss-Bonnet teoremine bir bağlantıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- alt harmonik fonksiyonlarla hesap yapmak ve maksimum ilkesini bir yüzey üzerinde uygulamak;
- bir yüzey üzerinde ve, Go paketi `uniformize` ile, bir ızgara üzerinde harmonik fonksiyonlar kurmak için Perron yöntemini kullanmak;
- basit yüzeylerin bir Green fonksiyonuna sahip olup olmadığına karar vermek;
- uniformizasyon teoreminin ispatını iki durumunda da açıklamak;
- verilen bir Riemann yüzeyini örten modeli bulmak;
- bir konform metriğin eğriliğini ve yarı düzlemdeki uzaklıkları hesaplamak;
- Picard'ın küçük teoremini bir örtü dönüşümüyle ispatlamak.

## Ön koşullar

Bu ciltten holomorf dönüşümlerin yerel biçimine (@thm:rsurf-local-normal-form), $\star$ operatörüne (@def:sdf-star), periyot dönüşümüne (@thm:sdf-period-map) ve kutupları verilen diferansiyellere (@thm:hodg-singularities) ihtiyacınız var. N5'ten diskler için Dirichlet problemine ve Harnack ilkesine (@thm:harm-dirichlet-disc, @thm:harm-harnack-principle), Riemann dönüşüm teoremine (@thm:rmt-riemann-mapping), Schwarz-Pick lemmasına (@thm:conf-schwarz-pick) ve Liouville teoremine (@thm:cif-liouville) ihtiyacınız var. G5'ten yükseltmelere ve basit bağlantılı örtü uzaylarına (@cor:covr-simply-connected-lift, @thm:covr-universal), G4'ten Stokes teoremine (@thm:stk-stokes) ihtiyacınız var. Hiçbir ispat Bölüm 6-8'i kullanmaz.

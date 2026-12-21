---
title: Karmaşık torlar ve Weierstrass fonksiyonu
source: content/T4-elliptic-curves/08-complex-tori/index.md
source_hash: "01549b69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{C}$ üzerinde $y^2 + y = x^3 - x$ eğrisi, karşılıklı kenarları yapıştırılmış bir paralelkenardır ve noktaları toplamak karmaşık sayıları toplamaktır. $(0, 0)$ noktası $z \approx 0.9296 + 1.2257i$ yerinde durur. $2(0, 0) = (1, 0)$ ise $2z$ yerinde durur ve bir periyotla indirgenir (@fig:ctor-opening).

::: figure fig:ctor-opening {fig=t4-ctor-opening width=0.95}
Solda: $y^2 + y = x^3 - x$ eğrisinin periyot dikdörtgeni. Kenarları $\omega_1 \approx 2.9935$ ve $\omega_2 \approx 2.4514i$'dir (kafesinin periyotları, @sec:ctor-periods). Alt kenar ve $\omega_2/2$ noktasından geçen orta doğru kalın çizilmiştir. Sağda: eğrinin gerçek noktaları, yani dal ve oval. Önce $z \mapsto (\wp(z), \wp'(z))$ dönüşümü, sonra bir koordinat değişimi alt kenarı dala, orta doğruyu ovale götürür. İşaretli $z_P$ noktasını $P = (0, 0)$ noktasına, $2z_P$ noktasını $2P = (1, 0)$ noktasına götürür.
:::

N5, Bölüm 13, analizi kurdu: bir $\Lambda$ kafesi Weierstrass fonksiyonu $\wp$'yi verir ve $z \mapsto (\wp(z), \wp'(z))$ dönüşümü $\mathbb{C}/\Lambda$ simidini bir kübik eğri üzerine gönderir. Bu bölüm tersi yöne gider ve bu resmi aritmetik için bir araca çevirir.

$\mathbb{C}$ üzerindeki her eliptik eğri, bir karmaşık çarpan farkıyla tek olan bir kafesten gelir. Simit, $E[n] \cong (\mathbb{Z}/n\mathbb{Z})^2$ olduğunu hemen gösterir ve Galois bu grup üzerinde $2 \times 2$ matrislerle etki eder. Aritmetik-geometrik ortalama, yukarıdaki eğri için $5.98691729\ldots$ olan gerçek periyodu hesaplar ve Birch ile Swinnerton-Dyer sanısı bu sayıya ihtiyaç duyar. Gerçek noktalar bir ya da iki çember oluşturur, simitler arasındaki dönüşümler $z \mapsto \alpha z$ çarpımlarıdır ve son kısım simidi G3'teki cinse bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Weierstrass denklemini $Y^2 = 4X^3 - g_2X - g_3$ biçimine getirmek ve j-değişmezinin kafesinin j-değişmezi olduğunu ispatlamak;
- $\mathbb{C}$ üzerinde $E[n]$'i tanımlamak ve $E[2]$ üzerindeki Galois etkisini hesaplamak;
- gerçek bir eğrinin periyotlarını aritmetik-geometrik ortalamayla hesaplamak ve $E(\mathbb{R})$'yi simit üzerinde tanımlamak;
- iki simit arasındaki bütün holomorf dönüşümleri bulmak.

## Ön koşullar

N5, Bölüm 13'ün tamamına ihtiyacınız var: [[period-lattice|kafesler]] (@def:ell-lattice), [[weierstrass-p-function|Weierstrass fonksiyonu]] (@def:ell-wp) ve onun diferansiyel denklemi (@eq:ell-differential-equation), ayrıca bir [[complex-torus|karmaşık torun]] eğrisi (@prop:ell-torus-curve). Bir kafesin [[j-invariant|j-değişmezine]] (@def:ell-j-invariant), düzgünleştirme teoremine (@thm:ell-uniformization) ve [[arithmetic-geometric-mean|aritmetik-geometrik ortalamaya]] (@def:ell-agm, @thm:ell-agm-period) da ihtiyacınız var. Bölüm 2'den Weierstrass denklemlerini (@def:glaw-weierstrass), değişmezlerini (@def:glaw-discriminant, @def:glaw-j-invariant), izin verilebilir değişimleri (@def:glaw-change) ve grup işlemini (@def:glaw-group) bilmeniz gerekir. Bölüm 3'ten [[torsion-point|burulma noktalarını]] (@def:tors-torsion-point) ve [[division-polynomial|bölme polinomlarını]] (@def:tors-division-polynomial) bilmeniz gerekir. A5'ten bir genişlemenin [[galois-group|Galois grubunu]] (@def:ftgt-galois-group) bilmeniz gerekir. N2, Bölüm 14'ten bir yüzey olarak [[torus|simidi]] (@eq:surf-torus) bilmeniz gerekir.

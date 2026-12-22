---
title: Özet
source: content/G4-manifolds/04-partitions-whitney/summary.md
source_hash: "06a1f4b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $t > 0$ için $g(t) = e^{-1/t}$ ve $t \le 0$ için $0$ olan $g$ fonksiyonu pürüzsüzdür ve $0$ noktasında bütün türevleri $0$'dır (@lem:pou-flat). Bundan pürüzsüz $h$ basamağı (@lem:pou-step) ve $\mathbb{R}^n$ üzerindeki $b_{r,R}$ tümsek fonksiyonları (@eq:pou-bump-rn) çıkar. Bir manifold üzerinde, bir $U$ açık kümesinin içindeki her $A$ kapalı kümesi için $A$ üzerinde $1$ olan ve desteği $U$ içinde bulunan bir tümsek fonksiyonu vardır (@def:pou-bump, @prop:pou-cutoff).
- Bir açık örtüye bağlı pürüzsüz birimin ayrışımı, toplamı $1$ olan ve $\operatorname{supp} \psi_\alpha \subseteq U_\alpha$ koşulunu sağlayan, $\psi_\alpha \ge 0$ pürüzsüz fonksiyonlarından oluşan yerel sonlu bir ailedir (@def:pou-partition). Pürüzsüz bir manifoldun her açık örtüsünün böyle bir ayrışımı vardır. Bu, bir kompakt tüketim ve halkalar üzerinde tümsek fonksiyonları ile gösterilir (@thm:pou-partition-exists).
- Birimin ayrışımları yerel nesneleri global nesnelere yapıştırır. Pürüzsüz fonksiyonları kapalı kümelerden genişletir (@prop:pou-extension), pürüzsüz tüketme fonksiyonları verir (@prop:pou-exhaustion) ve her kapalı kümeyi bir pürüzsüz fonksiyonun sıfır kümesi yapar (@prop:pou-zero-set).
- Bir manifoldda sıfır ölçülü küme, her haritada sıfır ölçülü olan kümedir (@def:pou-measure-zero). Aynı boyutlu manifoldlar arasındaki pürüzsüz dönüşümler bu özelliği korur (@prop:pou-measure-zero-invariant). Sard teoremi, pürüzsüz bir dönüşümün kritik değerlerinin sıfır ölçülü olduğunu söyler (@thm:pou-sard). Yani hemen hemen her değer regülerdir.
- Her kompakt pürüzsüz $n$-manifold bir $\mathbb{R}^N$ içine gömülür (@prop:pou-compact-embedding). Hemen hemen her yön boyunca hiperdüzlemlere yapılan izdüşümler, gömülmeyi $N = 2n + 1$'e kadar, daldırmayı ise $N = 2n$'e kadar korur: bu, Whitney gömme teoremidir (@thm:pou-whitney). Projektif düzlem $\mathbb{R}^4$ içine gömülür (@prop:pou-rp2-r4) ve Boy yüzeyi onu $\mathbb{R}^3$ içine daldırır.
- Bir dönüşümün $Z$ altmanifolduyla buluştuğu her noktada, diferansiyelinin görüntüsü ile $Z$'nin teğet uzayı o noktadaki teğet uzayı geriyorsa, dönüşüm $Z$'ye transversaldır (@def:pou-transverse). O zaman $Z$'nin ters görüntüsü, aynı koboyutlu bir altmanifolddur (@prop:pou-transversality). Bir bütün olarak $Z$'ye transversal olan bir dönüşüm ailesinde hemen hemen her üye $Z$'ye transversaldır (@prop:pou-parametric).
- $M$ kompakt, $N$ bağlantılı ve ikisi aynı boyutlu ise, bir regüler değerin ters görüntü sayısının paritesi bütün regüler değerler için aynıdır. Pürüzsüz homotopi altında değişmez (@thm:pou-mod2-degree). Bu sayı mod $2$ derecedir (@def:pou-mod2-degree).
- $\bar{B}^n$ kümesinden $S^{n-1}$ üzerine pürüzsüz bir retraksiyon yoktur (@prop:pou-no-retraction). Bu yüzden her sürekli $\bar{B}^n \to \bar{B}^n$ dönüşümünün bir sabit noktası vardır; bu, Brouwer teoremidir (@thm:pou-brouwer).
- Her pürüzsüz manifoldun altbölüntü farkıyla tek olan pürüzsüz bir üçgenlemesi vardır (@thm:pou-triangulation). Bu, G3'ün Gauss-Bonnet teoremi için kullandığı yüzey üçgenlemelerini verir.
- Bilgisayarla, çember üzerinde bir birimin ayrışımı üç tümsekten kurulur (@alg:pou-partition). Çemberin bir dönüşümünün derecesi, bir açı farkının işaret değişimlerini sayarak bulunur (@alg:pou-degree).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{supp} f$ | bir $f$ fonksiyonunun desteği, $f$'nin $0$ olmadığı kümenin kapanışı | @sec:pou-bumps |
| $f \pitchfork Z$ | $f$ pürüzsüz dönüşümü $Z$ altmanifolduna transversaldır | @sec:pou-transversality |
| $\deg_2 f$ | kompakt bir manifolddan aynı boyutlu bağlantılı bir manifolda giden pürüzsüz bir $f$ dönüşümünün mod 2 derecesi | @sec:pou-degree-mod-2 |

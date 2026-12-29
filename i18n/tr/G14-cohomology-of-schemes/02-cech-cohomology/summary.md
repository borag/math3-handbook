---
title: "Özet"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/summary.md
source_hash: "f68eefb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sıralı, alterne ve geniş Čech komplekslerinin kohomolojisi aynıdır (@prop:cech-alternating) ve daha ince bir açık örtü, seçimlere bağlı olmayan bir dönüşüm verir (@prop:cech-refinement).
- $\kappa^i$ karşılaştırma dönüşümü $\check{H}^i(\mathfrak{U}, \mathcal{F})$'den $H^i(X, \mathcal{F})$'ye gider. Bütün kesişimlerin daha düşük dereceli kohomolojisi $0$ ise görüntüsü, parçalar üzerinde sıfır olan sınıfların kümesidir (@lem:cech-low).
- Her halka üzerinde, bir afin şema üzerindeki bir kuazi koherent demetin yüksek kohomolojisi yoktur (@thm:cech-affine). Demek ki kesişimleri afin olan bir açık örtü $H^i(X, \mathcal{F})$'yi hesaplar (@thm:cech-compare) ve böyle $r$ parça $i \geq r$ için $H^i = 0$ verir (@cor:cech-bound).
- Kuazi kompakt ve kuazi ayrılmış bir şema üzerinde kohomoloji, yerelleştirmeyle ve filtreli kolimitlerle değişmelidir (@prop:cech-localize).
- Kuazi kompakt bir şema, ancak ve ancak bütün kuazi koherent ideal demetleri için $H^1(X, \mathcal{I}) = 0$ ise afindir (@thm:cech-serre-criterion).
- $R^if_\ast\mathcal{F}$ demetleri kuazi koherenttir (@thm:cech-direct-image) ve bir afin morfizma kohomolojiyi korur (@cor:cech-affine-morphism).
- Kohomoloji düz taban değişimiyle değişmelidir (@thm:cech-flat-base-change). Bir life taban değişimi yeni kesitler oluşturabilir (@ex:cech-not-flat).
- Kup çarpımı kozincirler üzerinde $c_{i_0 \dots i_p} \otimes c'_{i_p \dots i_{p+q}}$'dur (@prop:cech-cup). Bir cisim üzerinde, bir çarpımın kohomolojisini verir (@thm:cech-kunneth).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\check{C}^p(\mathfrak{U}, \mathcal{G})$, $\check{H}^p(\mathfrak{U}, \mathcal{G})$ | $\mathfrak{U}$ açık örtüsünün sıralı Čech kozincirleri ve Čech kohomolojisi | @sec:cech-complex |
| $\check{C}_{\mathrm{full}}^p(\mathfrak{U}, \mathcal{G})$ | bütün indis dizileri üzerindeki kozincirler | @sec:cech-complex |
| $\check{C}_{\mathrm{alt}}^p(\mathfrak{U}, \mathcal{G})$ | alterne kozincirler | @sec:cech-complex |
| $\check{\mathcal{C}}^p(\mathfrak{U}, \mathcal{F})$ | Čech çözülümünün terimleri | @sec:cech-complex |
| $\kappa^i$ | $\check{H}^i(\mathfrak{U}, \mathcal{F}) \to H^i(X, \mathcal{F})$ karşılaştırma dönüşümü | @sec:cech-complex |
| $\alpha \cup \beta$ | demet kohomolojisi sınıflarının kup çarpımı | @sec:cech-products |
| $\mathcal{F} \boxtimes \mathcal{G}$ | $X \times_k Y$ üzerinde $\mathrm{pr}_1^\ast\mathcal{F} \otimes \mathrm{pr}_2^\ast\mathcal{G}$ | @sec:cech-products |

---
title: Özet
source: content/F9-forcing/08-easton/summary.md
source_hash: "019aba6a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- ZFC, süreklilik fonksiyonu için iki yasa ispatlar: $2^\kappa$ azalmaz ve $\operatorname{cf}(2^\kappa) > \kappa$ olur (@prop:east-laws).
- GCH'nin bir modeli üzerinde, $\kappa$ düzenli ve $\operatorname{cf}(\lambda) > \kappa$ ise $\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$, $2^\kappa = \lambda$ eşitliğini verir. Öbür değerler, iki yasanın izin verdiği en küçük değerlerdir (@thm:east-one).
- Yanlış sırada atılan iki adım kardinalleri yok edebilir, çünkü yeni modelin kısmi sıralı kümesi yeni koşullar içerir (@prop:east-order). Her iki kısmi sıralı küme de zemin modelden alınırsa sıranın önemi yoktur.
- Easton lemması: $M$ içinde $\mathbb{P}$, $\lambda^+$-zincir koşulunu sağlasın ve $\mathbb{Q}$, $\lambda^+$-kapalı olsun. O zaman $\mathbb{P}$, zincir koşulunu $\mathbb{Q}$'dan sonra da korur ve $\mathbb{Q}$, $\mathbb{P}$'den sonra $\lambda$'dan ordinallere hiçbir fonksiyon eklemez (@lem:east-easton).
- Easton çarpımının, $E$'nin tanım kümesindeki her kardinal için bir koordinatı vardır ve destekleri her erişilemez kardinalin altında sınırlıdır (@def:east-product). Bu çarpım her düzenli $\lambda$'da, $\lambda^+$-zincir koşulunu sağlayan bir parça ile $\lambda^+$-kapalı bir parçaya ayrılabilir (@lem:east-split).
- Easton teoremi: GCH'nin bir modeli üzerinde, küme olan her $E$ Easton fonksiyonu, kardinalleri aynı olan ve $2^\kappa = E(\kappa)$ eşitliğini sağlayan bir model verir (@thm:east-easton). Teorem tanımlanabilir bir sınıf için de doğrudur (@thm:east-class), ama koşullardan oluşan her sınıfın ZFC aksiyomlarını koruduğu doğru değildir.
- Bu modellerde tekil bir $\kappa$ için $2^\kappa$, ya $2^{<\kappa}$ ya da onun ardılıdır (@prop:east-singular) ve tekil kardinaller hipotezi doğrudur (@prop:east-sch-models).
- Silver teoremi: kofinalitesi sayılamaz olan tekil bir kardinal, hiçbir zaman GCH'nin bozulduğu ilk kardinal değildir (@thm:east-silver). $\aleph_\omega$ için durum, belirli büyük kardinaller tutarlıysa farklı olabilir.
- SCH altında, düzenli kardinallerdeki $2^\kappa$ değerleri bütün $\kappa^\lambda$ kuvvetlerini belirler (@prop:east-powers).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $2^{<\kappa}$ | $\mu < \kappa$ kardinalleri için $2^\mu$ değerlerinin supremumu | @sec:east-opening |
| $E$ | bir Easton fonksiyonu | @sec:east-product |
| $\mathbb{P}_E$ | $E$ için Easton çarpımı | @sec:east-product |
| $\mathbb{P}_E^{\le \lambda}$, $\mathbb{P}_E^{> \lambda}$ | $\mathbb{P}_E$'nin $\lambda$'daki alt parçası ve üst parçası | @sec:east-product |
| $G^{\le \lambda}$ | $G$ jenerik filtresinin $\mathbb{P}_E^{\le \lambda}$ içindeki parçası | @sec:east-theorem |

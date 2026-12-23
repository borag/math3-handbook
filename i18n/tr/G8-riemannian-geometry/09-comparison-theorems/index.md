---
title: "Rauch ve Toponogov karşılaştırma teoremleri"
source: content/G8-riemannian-geometry/09-comparison-theorems/index.md
source_hash: "bfa89296"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$'dir, dolayısıyla birim kürenin eğriliği $+1$'dir. İki nokta, aralarındaki açı $\alpha$ olan iki yönde, birim hızla $q$'dan ayrılıyor. $1$ anında birbirlerinden ne kadar uzaktadırlar? Sabit $k$ eğrilikli bir yüzey üzerinde cevabı bir formül verir. $k$ ne kadar büyükse iki nokta birbirine o kadar yakındır (@fig:rtop-opening).

::: figure fig:rtop-opening {fig=g8-rtop-opening width=1.0}
(a) Ortak nokta çevresindeki kutupsal koordinatlarda, uzunluğu $1$ olan ve aralarındaki açı $60°$ olan iki kenar. Üçüncü kenar $1$ (dıştaki eğri), $0$ (doğru) ve $-1$ (içteki eğri) eğrilikleri için çizilmiştir. (b) $k = 1$ (en alçak), $0$ ve $-1$ (en yüksek) için, açının fonksiyonu olarak uçların uzaklığı. $60°$'de bu uzaklık $0.86851$, $1$ ve $1.11633$'tür.
:::

Bu bölüm, eğriliği sabit olmayan ama bir sınırı olan manifoldları ele alır. Rauch teoremi birbirine yakın jeodezikleri karşılaştırır. Toponogov teoremi, $K \ge k$ için üçgenlerin tamamını karşılaştırır, hiçbir Jacobi alanının yardım etmediği yerde, kesim noktalarının ötesinde de. Bu teoremler injektiflik yarıçapı için bir alt sınır, küre teoremleri ve $\pi_1(M)$'nin üreteçlerinin sayısı için bir sınır verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki $K$ fonksiyonu için $f'' + Kf = 0$ denkleminin çözümlerini karşılaştırmak;
- bir uzaklık fonksiyonunun Hesse formunu ve Jacobi alanlarının uzunluğunu model uzaylarla sınırlamak;
- Toponogov teoremini kesin varsayımlarıyla ifade etmek ve ispatlamak;
- $0 < K \le 1$ olan, boyutu çift sayı olan kompakt bir manifoldun injektiflik yarıçapını sınırlamak;
- bir manifoldun küre olduğunu ispatlamak için bir uzaklık fonksiyonunun kritik noktalarını kullanmak;
- $K \ge 0$ için $\pi_1(M)$'nin üreteçlerinin sayısını sınırlamak;
- bir yüzey üzerinde menteşeleri hesaplamak ve modellerle karşılaştırmak.

## Ön koşullar

Bölüm 2: [[riemannian-hessian|Hesse formu]] (@def:lcc-hessian). Bölüm 3: Gauss lemması (@thm:rgeo-gauss-lemma). Bölüm 5: [[jacobi-field|Jacobi alanları]], [[conjugate-point-geodesic|eşlenik noktalar]] ve radyal eğrilik denklemi (@prop:jac-radial). Bölüm 6: [[hopf-rinow-theorem|Hopf ve Rinow teoremi]] (@thm:hori-hopf-rinow). Bölüm 7: [[cut-locus|kesim noktaları kümesi]] (@thm:svar-cut-domain), Klingenberg lemması (@lem:svar-klingenberg), Synge teoremi ve Bonnet ve Myers teoremi. G4: birimin ayrışımları (@thm:pou-partition-exists).

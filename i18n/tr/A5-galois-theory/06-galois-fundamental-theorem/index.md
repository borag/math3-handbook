---
title: Galois teorisinin temel teoremi
source: content/A5-galois-theory/06-galois-fundamental-theorem/index.md
source_hash: "ffcc2e33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminin $\mathbb{Q}$ üzerinde dört otomorfizması vardır ve $\mathbb{Q}$ ile $L$ arasında beş cisim bulunur. Dört otomorfizmadan oluşan grubun beş alt grubu vardır. Bu bir rastlantı değildir. Her alt grup $L$'nin bazı elemanlarını sabit bırakır ve bu elemanlar beş cisimden birini oluşturur. Her cisim otomorfizmaların bir kısmı tarafından sabit bırakılır ve bunlar beş alt gruptan birini oluşturur. İki dönüşüm birbirinin tersidir ve alt grupların resmini baş aşağı çevirir (@fig:ftgt-opening).

::: figure fig:ftgt-opening {fig=a5-ftgt-opening width=0.95}
Solda: $V_4 = \operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q})$ grubunun beş alt grubu, en üstte aşikâr grup var. Sağda: $\mathbb{Q}$ ile $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ arasındaki beş cisim, en üstte $L$ var. Bir $H$ alt grubu, sabit bıraktığı elemanların $L^H$ cismine gider. Bir $E$ cismi ise onu sabit bırakan otomorfizmaların $\operatorname{Gal}(L/E)$ grubuna gider. Her ayrıt 2 ile işaretlidir: solda bir indeks, sağda bir derece.
:::

Temel teorem, aynı durumun normal ve ayrılabilir her sonlu genişleme için geçerli olduğunu söyler. Bu genişlemeler Galois genişlemeleridir ve otomorfizma grupları da Galois gruplarıdır. O zaman bir Galois genişlemesinin ara cisimleri, bir sonlu grubun alt gruplarıyla birebir eşleşir. Dereceler indekslere dönüşür ve taban cisim üzerinde Galois olan cisimler normal alt gruplara dönüşür. “$L$ içinde $\mathbb{Q}$ üzerinde 2. dereceden bir cisim var mı?” gibi cisimlerle ilgili bir soru, bir sonlu grupla ilgili bir soruya dönüşür. Bunu alt grupları listeleyerek çözebilirsiniz.

İspat için iki araç gerekir. Birincisi, farklı otomorfizmaların doğrusal bağımsız olduğunu söyleyen Dedekind teoremidir. İkincisi, $L$'nin otomorfizmalarından oluşan sonlu bir $H$ grubunun, $[L : L^H] = \lvert H\rvert$ olan bir $L^H$ cismini sabit bıraktığını söyleyen Artin teoremidir. Bunlarla, Bölüm 4'teki otomorfizma sayımı bir Galois genişlemesinin dört denk tanımına dönüşür ve temel teorem bir sayfada elde edilir.

Sonra örnekler gelir. $\omega = e^{2\pi i/3}$ olmak üzere, $\mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $\mathbb{Q}(\sqrt[3]{2}, \omega)$ genişlemelerinin cisimleri, her biri için bir üreteç ve bir minimal polinomla birlikte listelenir. Bunlar bir yörünge üzerinden alınan toplamla bulunur. $x^4 - 2$ polinomunun parçalanma cismi 8. derecedendir ve Galois grubu dihedral gruptur. Bu cismin on ara cismi vardır ve onunu da buluruz. Bölüm üç sonuçla biter. Cebirin temel teoremini Sylow teoreminden ispatlar ve Bölüm 3'te açık bırakılan çizilebilir sayılar ölçütünü tamamlar. Son olarak bileşik cisimlerin Galois gruplarını hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir parçalanma cisminin Galois grubunu köklerin permütasyonlarından oluşan bir grup olarak hesaplamak ve grubun geçişli etki edip etmediğini söylemek;
- bir alt grubun sabit cismini bulmak ve derecesini bulmak için Artin teoremini kullanmak;
- bir sonlu genişlemenin Galois olup olmadığına dört denk koşuldan herhangi biriyle karar vermek;
- temel teoremi ifade etmek ve ispatlamak, onunla bir Galois genişlemesinin bütün ara cisimlerini listelemek;
- her ara cisim için bir yörünge üzerinden alınan toplamla bir üreteç ve bir minimal polinom bulmak;
- hangi ara cisimlerin taban cisim üzerinde Galois olduğuna karar vermek ve Galois gruplarını bölüm grupları olarak bulmak;
- cebirin temel teoremini ve çizilebilir sayılar ölçütünü temel teoremden ispatlamak.

## Ön koşullar

Bölüm 1'den [[intermediate-field|ara cisimleri]], kule yasasını (@cor:fext-degree-divides) ve [[compositum]] kavramını (@def:fext-compositum) bilmeniz gerekir. Bölüm 2'den [[splitting-field|parçalanma cisimlerini]], izomorfizmaların genişletilmesini (@thm:splf-extension) ve sınırıyla birlikte $\operatorname{Aut}(L/K)$ otomorfizma grubunu (@thm:splf-aut-bound) bilmeniz gerekir. Bölüm 3'ten @thm:rcc-tower teoremindeki karekök kulelerini, $\zeta_p$'nin derecesini (@lem:rcc-prime-power) ve yedigeni (@prop:rcc-heptagon) bilmeniz gerekir. Bölüm 4'ten [[normal-extension|normal]] ve [[separable-extension|ayrılabilir genişlemeleri]], @prop:sepn-aut-equality önermesindeki otomorfizma sayımını, ilkel eleman teoremini (@thm:sepn-primitive-element) ve normal kapanışı (@def:sepn-normal-closure) bilmeniz gerekir. Bölüm 5'ten sonlu bir cismin Frobenius otomorfizmasını bilmeniz gerekir. A3'ten [[normal-subgroup|normal alt grupları]], [[subgroup-lattice|alt grup kafeslerini]], Lagrange teoremini (@thm:cos-lagrange), birinci izomorfizma teoremini (@thm:hom-first-isomorphism), [[transitive-action|geçişli etkileri]], eşlemeyi (@def:hom-conjugation), dihedral grupları (@def:grp-dihedral), Sylow teoremlerini (@thm:syl-first) ve bir [[p-group]] serisini (@prop:jh-p-group-series) bilmeniz gerekir. N1'den ara değer teoremini (@thm:intermediate-value) bilmeniz gerekir. Cebirin temel teoremini ise S23 ifade eder (@thm:fta-fundamental). Doğrusal cebirden, bilinmeyen sayısı $n$'den fazla olan $n$ homojen doğrusal denklemin sıfırdan farklı bir çözümü olduğunu bilmeniz gerekir.

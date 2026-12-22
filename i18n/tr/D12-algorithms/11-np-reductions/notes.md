---
title: Notlar
source: content/D12-algorithms/11-np-reductions/notes.md
source_hash: "093d648a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

A. M. Turing, makinelerini 1936'da, hesaplanabilir sayı kavramını kesinleştirmek için tanımladı ve hiçbir makinenin, verilen bir makinenin verilen bir simgeyi hiç yazıp yazmadığına karar veremeyeceğini ispatladı [@turing1937]. Zamanın bir ölçü olarak kullanılması daha sonra geldi. 1965'te J. Hartmanis ve R. E. Stearns, problem sınıflarını çok şeritli makinelerin adım sayısıyla tanımladı ve daha fazla zamanın daha fazla probleme karar verdiğini ispatladı [@hartmanis1965]. Aynı yıl F. C. Hennie, tek şeritli makinelerin palindromları tanımak için ikinci dereceden bir adım sayısına ihtiyaç duyduğunu ispatladı [@hennie1965].

Yine 1965'te A. Cobham, polinom zamanda çözülebilen problemlerin modele bağlı olmayan doğal bir sınıf oluşturduğunu savundu [@cobham1965]. J. Edmonds, zorluğu girdinin büyüklüğüyle yalnızca cebirsel olarak büyüyen bir algoritmaya iyi algoritma dedi ve birçok problemin evet cevaplarının kısa ispatları olduğunu belirtti [@edmonds1965]. S. A. Cook 1971'de, Boole formüllerinin sağlanabilirliğinin NP içindeki her problem kadar zor olduğunu ispatladı [@cook1971]. L. A. Levin aynı fikri, arama problemleri için, bağımsız olarak buldu [@levin1973]. 1972'de R. M. Karp, 21 kombinatoryal problemin NP-tam olduğunu gösteren indirgemeler verdi. Bunların arasında CLIQUE, VERTEX-COVER ve HAM-CYCLE de vardı [@karp1972]. Bu indirgemeler kavramı algoritmaların merkezine yerleştirdi.

R. E. Ladner 1975'te, $\mathrm{P} \ne \mathrm{NP}$ ise NP içinde ne P'de ne de NP-tam olan problemlerin bulunduğunu ispatladı [@ladner1975]. Aynı yıl T. Baker, J. Gill ve R. Solovay, kendilerine göre $\mathrm{P} = \mathrm{NP}$ olan kâhinler ve kendilerine göre $\mathrm{P} \ne \mathrm{NP}$ olan başka kâhinler buldu [@baker1975]. V. R. Pratt, her asalın kısa bir sertifikası olduğunu ve böylece PRIMES'ın $\mathrm{NP} \cap \mathrm{coNP}$ içinde olduğunu ispatladı [@pratt1975]. M. Agrawal, N. Kayal ve N. Saxena 2004'te PRIMES'ı P içine yerleştirdi [@agrawal2004]. L. Fortnow 2009'da P-NP probleminin durumunu gözden geçirdi [@fortnow2009].

## Buradan nereye

Bölüm 12, sağlanabilirliğin NP-tam olduğunu söyleyen Cook-Levin teoremini ispatlar ve onu CLIQUE, VERTEX-COVER, HAM-CYCLE, SUBSET-SUM ve başka problemlere indirger. D14 Hesaplama Karmaşıklığı, bellek alanını, polinom hiyerarşisini, rastgele sınıfları ve devreleri ele alır. F5 Hesaplanabilirlik, Turing makinelerini ve hiçbir makinenin karar veremediği problemleri inceler. D25 Olasılıksal Olarak Denetlenebilir İspatlar, NP'nin sertifikalarının rastgele seçilen birkaç bit okunarak kontrol edilebildiğini ve bunun yaklaşım algoritmalarını sınırladığını gösterir.

## Başka kitaplar

J. Kleinberg ve É. Tardos [@kleinberg2006, Bölüm 8], bağımsız küme, köşe örtüsü ve küme örtüsü arasındaki indirgemelerden başlar, sonra NP'yi sertifikalarla tanımlar, coNP'yi ve NP'nin asimetrisini ele alır. T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022, Bölüm 34], P ve NP'yi formal diller ve doğrulama algoritmaları üzerinden tanımlar, devre sağlanabilirliğinin, sağlanabilirliğin ve birkaç çizge probleminin NP-tamlığını ispatlar.

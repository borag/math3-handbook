---
title: "Hesaplanabilir sayılabilir kümeler ve özyineleme teoremi"
source: content/F5-computability/08-computably-enumerable/index.md
source_hash: "34a80178"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, hiçbir program karar vermese de durma kümesi $K$'yı dönüşümlü yürütme ile listeledi. @fig:cenum-opening listeyi gösteriyor. $K$'nın her elemanı sonlu bir süre sonra ortaya çıkar, ama henüz ortaya çıkmamış bir sayı yine de gelebilir. Bu bölüm, bir programın bu biçimde listeleyebildiği kümeleri inceler: hesaplanabilir sayılabilir kümeleri. Bunlar, F2'nin listelenebilir dediği kümelerdir ve listelenebilir aksiyomlu bir teorinin teoremleri bunlardan birini oluşturur.

::: figure fig:cenum-opening {fig=f5-cenum-opening width=1.0}
Dönüşümlü yürütme $K$'yı listeler. Üstte, $0$'dan $29$'a kadar sayılar kendi sıralarında. Altta, $0$'dan $30$'a kadar olan aşamaların listelediği $K$'nın $29$ elemanı, çalışmalarının durma sırasına göre. Her sayıyı listedeki yerine bir çizgi bağlar. Çizgiler $9$ ile $10$'da, $20$ ile $21$'de ve $27$ ile $28$'de kesişir. Programı $\mathrm{dec}(0, 1)$ hiç durmayan $22$ için çizgi yoktur.
:::

Bölümün ikinci yarısı kendi numarasını kullanan programlarla ilgilidir. Kleene özyineleme teoremi, programların her hesaplanabilir dönüşümünün, en az bir programın fonksiyonunu değiştirmeden bıraktığını söyler. Bu teorem, kendi metnini yazdıran programlar verir ve Rice teoreminin ikinci bir ispatını sağlar.

`examples/F5/ce` Go paketi kümeleri listeler, iki listeleyiciden bir kümeye karar verir, kendi metnini yazdıran bir Go programı içerir ve özyineleme teoreminin sabit noktasını çalıştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- hesaplanabilir sayılabilir kümeleri tanımlamak ve tanımın dört biçiminin denk olduğunu ispatlamak;
- bir kümenin ancak ve ancak kendisi ile tümleyeni hesaplanabilir sayılabilir ise karar verilebilir olduğunu ispatlamak, ayrıca $K$'yı ve tümleyenini yerleştirmek;
- listelenebilir aksiyomlu bir teorinin teoremlerinin hesaplanabilir sayılabilir bir küme oluşturduğunu ve böyle bir tam teorinin karar verilebilir olduğunu göstermek;
- bir fonksiyon sınıfının listelenebilir bir indis kümesi olmadığını göstermek için Rice-Shapiro teoremini kullanmak;
- Kleene özyineleme teoremini ifade etmek ve ispatlamak, ayrıca kendi metnini yazdıran bir program yazmak;
- ayrık iki hesaplanabilir sayılabilir kümenin, hiçbir karar verilebilir kümenin onları ayıramayacağı biçimde olabileceğini ispatlamak.

## Ön koşullar

Bölüm 6'dan $W_e$ tanım kümelerini (@def:halt-index), durma kümesi $K$'yı (@def:halt-halting-set, @thm:halt-halting), evrensel fonksiyon $\Phi$'yi (@thm:halt-universal), s-m-n teoremini (@thm:halt-smn), dolguyu (@prop:halt-padding) ve dönüşümlü yürütmeyi (@prop:halt-dovetail) bilmeniz gerekir. Bölüm 7'den çok-bir indirgemeleri (@def:rice-many-one), $K \equiv K_0$ denkliğini (@prop:rice-k-k0), $K$'nın tamlığını (@exr:rice-k-complete), Rice teoremini (@thm:rice-rice) ve Church teoremini (@thm:rice-church) bilmeniz gerekir. Bölüm 4'ten Kleene T yüklemini (@def:murec-t-predicate), normal biçimi (@thm:murec-normal-form) ve hesaplanabilir fonksiyonların grafiklerini (@exr:murec-graph) bilmeniz gerekir. Bölüm 5'ten sabit nokta kombinatörünü (@thm:lcalc-fixed-point) bilmeniz gerekir. F2'den geçerli cümlelerin listelenmesini (@prop:henk-listable), tam teorileri (@def:dfn-complete-theory) ve köşegen lemmasını (@thm:inc-diagonal) bilmeniz gerekir.

---
title: "Fraïssé limitleri ve rastgele çizge"
source: content/F8-model-theory/09-fraisse-limits/index.md
source_hash: "8ed454f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$0, 1, 2, \dots$ doğal sayılarını köşe olarak alın. Her köşe çifti için bir para atın ve tura gelirse bir ayrıt çizin. Bir arkadaşınız da aynısını kendi parasıyla yapsın. @fig:frai-opening böyle iki çizgenin ilk on köşesini gösterir.

::: figure fig:frai-opening {fig=f8-frai-opening width=0.9}
Para atışlarıyla kurulan iki çizgenin ilk on köşesi. Her çizgede iki dolu köşe $U$ kümesini, halkalı iki köşe de $V$ kümesini oluşturur. Kare köşe $U$'nun iki köşesine de bağlıdır, $V$'nin hiçbir köşesine bağlı değildir. Resim, sonsuz sayıdaki öbür köşeyi ve onların ayrıtlarını göstermez.
:::

İki resim farklıdır ve her sonlu parçada farklı kalırlar. Ama iki sonsuz çizge, pratikte kesin olarak, izomorftur. Bunun nedeni bir özelliktir. Ayrık ve sonlu $U$ ve $V$ köşe kümeleri için, $U$'nun her köşesine bağlı olan ve $V$'nin hiçbir köşesine bağlı olmayan en az bir köşe vardır. Para atışlarıyla kurulan bir çizgenin bu özelliği vardır ve bu özelliği taşıyan sayılabilir iki çizge, ileri geri yöntemiyle, izomorftur. Demek ki böyle tam olarak bir çizge vardır: rastgele çizge.

Bu bölüm rastgele çizgeyi genel bir çerçeveye yerleştirir. Her sayılabilir yapının sonlu parçaları, yani *yaşı* vardır. Fraïssé teoremi, hangi sonlu parça sınıflarının, parçalar arasındaki her izomorfizmanın bir otomorfizmaya genişlediği bir yapıdan geldiğini ve bu yapının tek olduğunu söyler. Rasyonel sayılar, rastgele çizge, sayılabilir atomsuz Boole cebiri ve sonlu bir cisim üzerinde sayılabilir boyutlu vektör uzayı, hepsi bu teoremden çıkar. Sonlu bir bağıntı dilinde yapının, açıkça yazılmış aksiyomları ve niceleyici elemesi olan bir teorisi vardır. Çizgeler için bu teori, sonlu çizgeler hakkındaki bir soruya cevap verir: birinci mertebeden her cümle ya bunların hemen hemen hepsinde ya da hemen hemen hiçbirinde doğrudur.

Kısım 9.1 rastgele çizgeyi iki kez kurar: para atışlarıyla ve ikili basamaklarla. Kısım 9.2 yaşı tanımlar ve hangi sınıfların yaş olduğunu söyler. Kısım 9.3 Fraïssé teoremini ispatlar, Kısım 9.4 örnekler ve amalgamlaması olmayan bir sınıf verir. Kısım 9.5 bir limitin teorisini bulur. Kısım 9.6 rastgele çizgeyi ayrıntılı olarak ele alır, Kısım 9.7 de sonlu çizgeler için sıfır-bir yasasını ispatlar. Kısım 9.8 otomorfizmalara bakar, Kısım 9.9 da tanıkları ve genişletme özelliği olan küçük çizgeleri hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yapının yaşını bulmak ve bir sınıfta kalıtsallık, ortak gömme ve amalgamlama özelliklerini test etmek;
- üç özelliği taşıyan bir sınıfın limitini kurmak ve bu limitin tek olduğunu ispatlamak;
- rasyonel sayıları, rastgele çizgeyi, Henson çizgelerini ve atomsuz Boole cebirini limit olarak tanımak;
- sonlu bir bağıntı dilinde bir limitin teorisinin aksiyomlarını yazmak ve bu teoride niceleyici eleme olduğunu ispatlamak;
- çizgeler hakkındaki birinci mertebeden her cümlenin sonlu çizgelerin ya hemen hemen hepsinde ya da hemen hemen hiçbirinde doğru olduğunu ispatlamak;
- sonlu parçalar arasındaki kısmi bir izomorfizmayı bir otomorfizmaya genişletmek ve genişletme aksiyomlarının tanıklarını hesaplamak.

## Ön koşullar

F2'den [[first-order-substructure|alt yapılara]] (@def:fol-substructure), yoğun sıralamalar için [[back-and-forth|ileri geri yöntemine]] (@lem:dfn-extension, @thm:dfn-cantor), [[compactness-theorem|kompaktlığa]] (@cor:lsk-compactness-consequence) ve aşağı doğru Löwenheim-Skolem teoremine (@thm:lsk-downward) ihtiyacınız var. Bölüm 1'den gömmelere ve zincirlere (@thm:mstr-elementary-chain), Bölüm 3'ten sözde sonlu yapılara (@def:ulpr-pseudofinite) ihtiyacınız var. Kısım 9.5, Bölüm 4'ün [[quantifier-elimination|niceleyici eleme]] testini (@thm:qelm-test) kullanır. Kısım 9.4, F2'den sonlu Boole cebirlerini (@thm:bool-finite-representation) kullanır. Bölüm 7'nin homojen modelleri ve Bölüm 8'in Ryll-Nardzewski teoremi açıklamalarda geçer, ama hiçbir ispat bunlara ihtiyaç duymaz.

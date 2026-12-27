---
title: "Bayrak cebirleri"
source: content/D7-extremal-combinatorics/10-flag-algebras/index.md
source_hash: "e35b19a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir milyon köşeli bir çizgede hiç üçgen yok. Bu çizgenin kaç ayrıtı olabilir? Çizgenin tamamına bakamazsınız, bu yüzden bir örneklem alırsınız. Rastgele üç köşe seçer ve kaç ayrıt gördüğünüzü yazarsınız. Birçok örneklemden sonra 0, 1 ya da 2 ayrıtı ne sıklıkla gördüğünüzü bilirsiniz ve 3 ayrıtı hiç görmezsiniz. @fig:flga-opening dört durumu gösteriyor.

::: figure fig:flga-opening {fig=d7-flga-opening width=1}
Üç köşeli dört çizge. Her çizgenin altında, üç ikilinin ne kadarının ayrıt olduğu yazılıdır: $0$, $\frac13$, $\frac23$ ve $1$. Rastgele bir örneklemde bu çizgeleri görme olasılıkları $d_0, d_1, d_2, d_3$ ise büyük çizgenin ayrıt yoğunluğu $\frac13 d_1 + \frac23 d_2 + d_3$ olur. Hiç üçgeni olmayan bir çizgede $d_3 = 0$ olur.
:::

Örneklemler bütün çizgenin ayrıt yoğunluğunu verir. Ayrıca bir kareden gelen ikinci bir kurala da uyarlar: bir karenin ortalaması hiçbir zaman negatif değildir. Bu iki kural birlikte Mantel teoremini, yani bütün ikililerin en çok yarısının ayrıt olduğunu, 0'a giden bir hata farkıyla şimdiden ispatlar.

Bu, bir makinenin küçük bir durumudur. Küçük bir $m$'yi sabit tutup $m$ köşeli örneklemlere bakarız ve karelerden gelen kuralların en iyi bileşimini ararız. 2007'de A. A. Razborov bu makineye cebirini verdi [@razborov2007]. O zamandan beri kareleri bir bilgisayar arayabiliyor ve bilgisayar, kimsenin elle bulamadığı ispatlar buldu.

Bunlardan biri bu bölümün amacıdır. Hiç üçgeni olmayan bir çizgede yine de uzunluğu beş olan birçok döngü bulunabilir. 1984'te Erdős bunların en büyük sayısını sordu ve $n$ köşe için $(n/5)^5$ olmasını bekliyordu. Cevap 28 yıl sonra geldi ve bu makineden geldi. Yedi kareli eksiksiz bir ispat göreceksiniz ve onu bir kalemle ya da kısa bir programla kontrol edebilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tipin bayraklarını listelemek, yoğunluklarını hesaplamak ve zincir kuralını kullanmak;
- bayrakları çarpmak ve sonlu bir çizgede yoğunlukları çarptığınızda hatanın ne olduğunu söylemek;
- bir çizge dizisinden bir limite geçmek ve onunla sayılarla olduğu gibi hesap yapmak;
- bir karenin işaretli köşeler üzerinden ortalamasını almak ve yoğunluklar için bir eşitsizlik elde etmek;
- Mantel teoremini ve Goodman teoremini birkaç satır cebirle ispatlamak;
- bir üst sınır için kesin rasyonel sayılarla bir sertifika yazmak ve onu kontrol etmek;
- $n$ köşeli, üçgen içermeyen bir çizgede en çok $(n/5)^5$ beşgen olduğunu ispatlamak;
- $K_4^{(3)}$ hakkında neyin ispatlandığını, neyin yalnızca hesaplandığını söylemek.

## Ön koşullar

[[induced-subgraph|Üretilmiş alt çizgeleri]], [[graph-isomorphism|çizge izomorfizmalarını]] ve Mantel teoremini (@thm:tur-mantel) bilmeniz gerekir. A1'den [[positive-semidefinite|pozitif yarı tanımlı]] matrisler gerekir. Bölüm 2'den bir hiperçizgenin [[hypergraph-turan-density|Turán yoğunluğu]] ve şişirmeler (@def:esst-blowup) gerekir. @sec:flga-triangle-density kısmında Bölüm 6'nın bir alıştırması kullanılır (@exr:sset-lovasz-steps). Olasılıktan yalnızca sonlu örnek uzaylar ve beklenen değerler gerekir.

Bütün çizgeler sonludur, ilmekleri ve katlı ayrıtları yoktur. Bir çizgenin, üretilmiş olsun ya da olmasın, $H$'ye izomorf hiçbir alt çizgesi yoksa bu çizgeye $H$ içermeyen çizge denir. $G$'nin bir $S$ köşe kümesi üzerindeki üretilmiş alt çizgesini $G[S]$ ile, tümleyenini $\overline{G}$ ile gösteririz; ayrıca $[k] = \{1, \dots, k\}$ ve $[0] = \emptyset$ yazarız. *Beşgen*, uzunluğu beş olan bir döngüdür.

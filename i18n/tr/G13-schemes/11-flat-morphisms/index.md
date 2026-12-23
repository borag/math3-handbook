---
title: "Düz morfizmalar"
source: content/G13-schemes/11-flat-morphisms/index.md
source_hash: "a4447488"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$xy = t$ hiperbolü bir $t$ sayısına bağlıdır. $t$, $0$'a giderken iki eksenin birleşimi olur (@fig:flm-opening). $t = 0$'daki denklem, ailenin son üyesi olarak beklediğimiz denklemdir. Şimdi düzlemin orijinde patlatmasına, liflerinin bir ailesi olarak bakın. Orijin dışındaki her nokta üzerinde lif tek bir noktadır. Orijin üzerinde ise bütün bir projektif doğrudur. Burada son üyenin ötekilerle hiçbir ortak yanı yoktur.

::: figure fig:flm-opening {fig=g13-flm-opening width=0.95}
Solda: bazı $t > 0$ değerleri için $xy = t$ eğrileri ve $t = 0$ için iki eksen. Sağda: düzlemin patlatmasının bazı lifleri. Orijinden farklı bir nokta üzerindeki lif tek bir noktadır, orijin üzerindeki lif ise çember olarak çizilen bir projektif doğrudur.
:::

İki aile de polinomlarla verilir ve iki toplam uzay da pürüzsüz yüzeydir. O hâlde fark nedir? Yanıt, cebirden gelen bir koşuldur: *düzlük*. A7 onu modüller için inceledi. Burada hangi ailelerin iyi olduğunu belirler ve görebileceğiniz sonuçları vardır: liflerin boyutu sıçramaz, açık kümelerin görüntüleri açıktır ve uzaydaki eğriler derecelerini korur.

İkinci bir soru öteki yönde gider. Bir nesneyi çoğu zaman yalnızca bir cisim genişlemesinden sonra ya da bir örtünün parçaları üzerinde biliriz. Ne zaman aşağıdaki bir nesneden gelir? Düz genişlemeler için *iniş* denen kesin bir yanıt vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir morfizmanın düz olup olmadığına saplar üzerinde, afin kümeler üzerinde ya da, bir eğri üzerindeyse, bileşenleriyle karar vermek;
- bir lifin boyutunu kaynağın ve tabanın boyutlarından hesaplamak;
- sonlu tipli düz bir morfizmanın açık, pürüzsüz bir morfizmanın da düz olduğunu ispatlamak;
- bir eğri ya da nokta ailesinin düz limitini elle ve bir Gröbner tabanıyla bulmak;
- bir ailenin düz olup olamayacağını test etmek için Hilbert polinomunu kullanmak;
- yukarıdaki bir modülden, bir iniş verisiyle, aşağıda bir modül kurmak;
- karmaşık nesnelerin gerçek formlarını yarı doğrusal dönüşümlerle betimlemek ve gerçek noktası olmayan, ama bir projektif doğru hâline gelen bir konik bulmak.

## Ön koşullar

Bu kitabın Bölüm 1-5, 7 ve 9'u ile Bölüm 10'dan düzenli şemalar (@def:smo-regular) ve pürüzsüz morfizmalar (@def:smo-smooth) gerekir. Kuazi koherent demetler (@def:qcoh-quasi-coherent) düzlüğün tanımında geçer. Ana araç A7'nin Bölüm 12'sidir: [[flat-ring-homomorphism|düz halka homomorfizmaları]], [[faithfully-flat-module|sadık düz modüller]], aşağı inme ve boyut formülü. @sec:flm-limits ve @sec:flm-computing [[groebner-basis|Gröbner tabanlarını]] kullanır (A7, Bölüm 13). @sec:flm-galois bir cisim genişlemesinin Galois grubunu kullanır (A5, Bölüm 6).

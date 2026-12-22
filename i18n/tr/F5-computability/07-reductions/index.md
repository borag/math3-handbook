---
title: "İndirgemeler ve Rice teoremi"
source: content/F5-computability/07-reductions/index.md
source_hash: "93ac757e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, tek bir problemin, yani durma kümesi $K$'nın, karar verilemez olduğunu ispatladı. Bu bölüm bu sonucu tek bir yöntemle başka problemlere taşır. Bir $B$ probleminin karar verilemez olduğunu göstermek için, $K$ hakkındaki her sorudan, aynı cevaba sahip bir $B$ sorusu hesaplanır. Bu durumda $B$ için bir karar verici $K$'ya karar verirdi. Böyle bir dönüşüme indirgeme denir ve @fig:rice-opening bölümün indirgemelerini çiziyor. İndis kümeleri kutusu, bu tür her kümeyi ya da onun tümleyenini temsil eder. İndirgemeler programlar hakkındaki sorulara, dominolu bir bulmacaya, kelimeler arasındaki denklemlere ve F2'nin mantığına ulaşır.

::: figure fig:rice-opening {fig=f5-rice-opening width=1.0}
Bölümün indirgemeleri. Bir problemden diğerine giden her ok, birincinin sorularını, ikincinin aynı cevaba sahip sorularına çeviren hesaplanabilir bir dönüşümdür. Böylece karar verilemezlik oklar boyunca akar. Her şey Bölüm 6'daki durma kümesi $K$'dan başlar. Kesikli kutular ispatsız olarak verilmiştir.
:::

Go paketi `examples/F5/reduce`, Kısım 4 ve 5'teki indirgemeleri kurar ve kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- çok-bir ve bir-bir indirgemeleri tanımlamak ve bunları karar verilebilirliği ve karar verilemezliği aktarmak için kullanmak;
- programların tamlığının ve denkliğinin karar verilemez olduğunu ispatlamak;
- Rice teoremini ifade etmek ve ispatlamak, indis kümelerini programların özelliklerinden ayırt etmek;
- Post eşleme probleminin küçük örneklerini çözmek ve bir Turing makinesinin örneğini kurmak;
- yarı gruplar için kelime probleminin karar verilemez olduğunu ispatlamak;
- bir Turing makinesinin çalışmasını birinci mertebeden bir cümle olarak yazmak ve Church teoremini ispatlamak.

## Ön koşullar

Bölüm 6'dan durma kümesi $K$'ya (@def:halt-halting-set, @thm:halt-halting), s-m-n teoremine (@thm:halt-smn) ve evrensel fonksiyon $\Phi$'ye (@thm:halt-universal) ihtiyacınız var. Bölüm 2'den Turing makinelerine, onların $u\,q\,v$ konfigürasyonlarına (@def:turm-configuration) ve tek yönlü makinelere (@thm:turm-one-way) ihtiyacınız var. Burada kafa $v$'nin ilk harfini okur, uçlardaki boşluklar atılır ve $v$ boş olabilir. F2'den birinci mertebeden cümlelere ve geçerliliğe, ayrıca Church teoreminin ifadesine (@thm:henk-church) ihtiyacınız var.

---
title: "Amenabl gruplar"
source: content/G17-geometric-group-theory/07-amenability/index.md
source_hash: "438b5685"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlem kafesinde $100$ noktalı bir kare alın. Bu kareden yalnızca $40$ ayrıt dışarı çıkar ve daha büyük karelerde sınır, alanın yanında küçük hâle gelir. Şimdi $F_2$'nin ağacından sonlu bir parça alın. Bu parçayı nasıl seçersek seçelim, her nokta için ikiden fazla ayrıt dışarı çıkar (@fig:amen-opening).

::: figure fig:amen-opening {fig=g17-amen-opening width=1.0}
Solda: $\mathbb{Z}^2$ içinde $25$ noktalı bir kare ve ondan çıkan $20$ ayrıt. Sağda: $F_2$'nin ağacında $2$ yarıçaplı, $17$ noktalı yuvar ve ondan çıkan $36$ ayrıt.
:::

Cayley çizgesinde sınırı göreli olarak küçük sonlu kümeler bulunan bir gruba *amenabl* denir. Bu durumda grubun, bütün alt kümeleri için değişmez bir ölçüsü olduğunu, aksi durumda ise Banach ile Tarski'ninki türünden bir paradoksu olduğunu ispatlayacağız. İki sınıf arasındaki aynı çizgi, bir operatörün normunda ve bir rastgele yürüyüşün geri dönüş olasılıklarında da ortaya çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kafeslerde, lambacı grubunda ve Heisenberg grubunda sınırı küçük olan sonlu kümeler bulmak;
- sonlu kümelerden değişmez bir ölçüye geçmek ve geri dönmek;
- her değeri iki kez alan bir dönüşümden paradoksal bir ayrışım kurmak;
- bir grubun amenabl olup olmadığına alt gruplarından, bölümlerinden ve genişlemelerinden karar vermek;
- izoperimetrik sabiti, ortalama alma operatörünün normuyla ve geri dönüş olasılıklarıyla karşılaştırmak.

## Ön koşullar

Cayley çizgelerini ve kelime metriğini (@def:wmet-word-metric), @sec:wmet-gallery kısmındaki örnekleri, kuazi izometrileri (@def:qiso-quasi-isometry) ve büyümeyi (@def:grow-exponential) bilmeniz gerekir. Analizden kompakt çarpımları (@thm:tych-tychonoff), dışbükey kümelerin ayrılmasını (@cor:hahn-closed-convex) ve öz-eşlenik operatörleri (@thm:sptr-self-adjoint) bilmeniz gerekir.

Önceki bölümlerde olduğu gibi, bir grup kendi Cayley çizgesi üzerinde soldan etki eder ve ayrıtlar $x$'ten $xs$'ye gider. $x$'in uzunluğu $|x|$ ile gösterilir ve $B(n)$, $1$ etrafındaki $n$ yarıçaplı yuvardır. $F_2$ serbest grubunun tabanı $a, b$'dir ve indissiz $F$ sonlu bir kümedir.

---
title: Örgülü ve simetrik monoidal kategoriler ve örgü grubu
source: content/F14-monoidal-categories/05-braided-categories/index.md
source_hash: "c1178dc3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tensör çarpımının iki çarpanının yerini değiştirin, $v \otimes w \mapsto w \otimes v$, ve sonra yerlerini bir kez daha değiştirin. Başladığınız yere geri dönersiniz. Şimdi bir çubuktan yan yana sarkan iki ip alın. Soldakini sağdakinin üzerinden geçirin ve bunu, şimdi solda duran iple bir kez daha yapın. Her alt uç yerine geri dönmüştür. İpler yeniden iki paralel ip midir?

::: figure fig:brcr-double-swap {fig=f14-brcr-double-swap width=0.95}
İki ipli üç resim, yukarıdan aşağıya okunur. Solda: bir çaprazlama; sol üstten gelen ip öbürünün üzerindedir. Ortada: ters çaprazlama; sol üstten gelen ip alttadır. Sağda: birinci resimdeki çaprazlama, iki kez yapılmış olarak. Her ip başladığı yerde biter, ama iki ip birbirinin çevresinde dolanır.
:::

@fig:brcr-double-swap resminin sağ kısmının gösterdiği gibi, değildir. Örgü, bir nesneyi bir başkasının ötesine taşıyan bir kuraldır. İki hamle her zaman birbirini götürüyorsa örgü bir simetridir ve bir resmin yalnızca hangi ipin nerede bittiğini söylemesi yeter. Birbirini götürmüyorlarsa resim hangi ipin önde olduğunu da söylemelidir. O zaman resim bir *ip örgüsü*dür ve $n$ ipli ip örgüleri bir grup oluşturur.

Bu bölümün ana sonucu bir tutarlılık teoremidir. Teorem, aynı çarpanların yerlerini değiştiren iki formülün ne zaman aynı morfizmayı verdiğini söyler. Bir örgü için iki ip örgüsünü, bir simetri için ise iki permütasyonu karşılaştırırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dereceli vektör uzayları üzerindeki bütün örgüleri bulmak ve hangilerinin simetri olduğuna karar vermek;
- ip örgüleriyle sözcükler olarak hesap yapmak ve iki ip örgüsünü permütasyonlarla, $2 \times 2$ matrislerle ve bir serbest grup üzerindeki etkiyle ayırt etmek;
- simetrik grubun, komşuların yer değiştirmeleri ve üç tür bağıntı ile verildiğini ispatlamak;
- örgülerin iki bileşkesinin her örgülü ya da her simetrik monoidal kategoride eşit olup olmadığına karar vermek;
- bir simetrik kategorideki değişmeli monoidlerle, işaretli ve işaretsiz olarak çalışmak;
- doğal bir kopyalama dönüşümü olup olmadığını sorarak, bir tensör çarpımının kategorik bir çarpım olup olmadığına karar vermek;
- bir monoidal kategorinin Drinfeld merkezini kurmak ve onu dereceli uzaylar için betimlemek.

## Ön koşullar

F6'dan [[braided-monoidal-category|örgülü]] ve [[symmetric-monoidal-category|simetrik]] monoidal kategorinin tanımını (@def:mcc-braided) ve işaret kuralını (@prop:mcc-graded-symmetric) bilmeniz gerekir. Bu ciltten dereceli uzaylara (@def:mnct-graded, @prop:mnct-z2), tutarlılık teoremine (@thm:mlch-coherence) ve komonoidlere (@def:hpfm-comonoid) ihtiyacınız var. A3'ten [[group-presentation|grup sunumlarını]] (@def:pres-presentation) ve [[free-group|serbest grupları]] kullanırız. Son iki kısım stokastik matrisleri (@def:stochastic-matrix) ve sonlu grupların temsillerini (@thm:rgal-modules) kullanır.

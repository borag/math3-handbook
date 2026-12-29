---
title: "Sayılabilir modeller ve sonrası"
source: content/F8-model-theory/11-morley-theorem/09-mcat-beyond.md
source_hash: "86851cef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Morley teoremi sayılamaz modellerden söz eder. İspatı sayılabilir olanlar hakkında da bir şey söyler. Bu kısım onları sayar ve sonra teoremden doğan sorulara bakar.

## Sayılabilir modeller

::: corollary cor:mcat-countable-models (En çok sayılabilir sayıda sayılabilir model)
Sayılamaz kardinallerde kategorik bir teorinin izomorfizma farkıyla en çok $\aleph_0$ sayılabilir modeli vardır.
:::

::: proof
@thm:mcat-baldwin-lachlan gereğince teori ω-kararlıdır ve Vaught çifti yoktur. Demek ki @lem:mcat-dimension-decides uygulanır. Her sayılabilir $\mathfrak{M}$ modelinde $a$'nın bir $a'$ kopyasını seçin. $\dim(\mathfrak{M}, a')$ boyutu $0, 1, 2, \dots, \aleph_0$'dan biridir. Lemmanın 2. maddesi gereğince bu sayısı aynı olan iki model izomorftur.
:::

$\mathbb{Q}$ üzerindeki vektör uzayları $\aleph_0$ sayılabilir modelin ortaya çıkabildiğini, sonsuz kümeler de tek bir model olabildiğini gösterir. Boyutun daha dikkatli bir incelemesi başka bir şeyin olanaklı olmadığını gösterir.

::: theorem thm:mcat-one-or-all (Bir ya da sonsuz sayıda)
Sayılamaz kardinallerde kategorik bir teorinin, izomorfizma farkıyla, ya tam olarak bir sayılabilir modeli ya da tam olarak $\aleph_0$ sayılabilir modeli vardır. [@baldwinlachlan1971; @kruckman2022]
:::

Bunu ispatlamıyoruz. Güçlük parametrelerdedir. Sayılabilir bir model $a$'nın birçok $a'$ kopyasını içerebilir ve farklı kopyalar için $\dim(\mathfrak{M}, a')$ sayıları farklı olabilir. Demek ki farklı boyutlar hemen farklı modeller vermez. Güçlü minimal formülün parametresi yoksa bu güçlük ortadan kalkar ve bu durumu @exr:mcat-infinitely-many ispatlar.

Sayılamaz bir kardinalde kategoriklik olmadan daha çok sayılabilir model olabilir. @exr:mcat-chain-classes alıştırmasında $2^{\aleph_0}$ sayılabilir modeli olan ω-kararlı bir teori vardır. Bu teorinin bir Vaught çifti vardır.

## Daha büyük diller

Bu bölümdeki ispat formülleri sayar, bu yüzden dilin sayılabilir olması gerekiyordu. Shelah bu varsayımı kaldırdı.

::: theorem thm:mcat-shelah (Shelah'ın daha büyük diller için teoremi)
$T$, bir $\mathcal{L}$ dilinde sonsuz modelleri olan tam bir teori olsun. $T$ en az bir $\kappa > \lvert \mathcal{L} \rvert$ kardinali için $\kappa$-kategorik ise her $\lambda > \lvert \mathcal{L} \rvert$ kardinali için $\lambda$-kategoriktir. [@shelah1974a; @kruckman2022]
:::

Sayılabilir bir dil için bu, Morley teoremidir. Genel olarak ispat “$T$ ω-kararlıdır” ile başlayamaz. Bunu sayılamaz bir $K$ cismi üzerindeki vektör uzayları gösterir. $\emptyset$ üzerinde az tip vardır. Ama tek bir $v \neq 0$ vektörü üzerinde bile, $r \in K$ olan $rv$ vektörlerinin $\lvert K \rvert$ tane tipi vardır. Yine de teori $\lvert K \rvert$'nin üstündeki her büyüklükte kategoriktir.

## Hangi güçlü minimal kümeler vardır?

Her sayılamaz kardinallerde kategorik teori güçlü minimal bir kümeye dayanır. Bu yüzden güçlü minimal kümeleri tanımak isteriz. Bu ciltteki örnekler üç türdendir.

1. Sonsuz bir kümede ya da $(\mathbb{Z}, S)$ içinde bir $X$ kümesinin kapanışı, elemanlarının kapanışlarının birleşimidir.
2. Bir vektör uzayında kapanış doğrusal gerendir.
3. Cebirsel kapalı bir cisimde kapanış, cisimler anlamındaki cebirsel kapanıştır.

Zilber, bölme halkaları üzerindeki afin ve projektif uzayları ikinci türden sayarsak hepsinin bunlar olduğunu sanı olarak öne sürdü [@zilber1993; @kruckman2022]. Hrushovski yeni türden güçlü minimal kümeler buldu [@hrushovski1993]. Bunları, Bölüm 9'daki Fraïssé kurmasının değiştirilmiş bir biçimiyle kurdu [@kruckman2022].

Sanı, daha çok yapısı olan kümeler için doğrudur. Hrushovski ve Zilber onu, içlerinde cebirsel geometrideki gibi kapalı kümeler bulunan Zariski geometrileri için ispatladı [@hrushovskizilber1996]. Castle 2023'te, karakteristiği $0$ olan cebirsel kapalı bir cisimde yorumlanabilen yapılar için bir biçimini ispatladı [@castle2024].

## Birinci mertebeden mantık olmadan

Birçok yapı sınıfı birinci mertebeden bir teorinin modellerinden oluşmaz, ama yine de zincirlerin birleşimleri altında kapalı, iyi bir alt yapı kavramı vardır. Morley'in sorusu onlar için de sorulabilir. En az bir büyük büyüklükte kategorik olan bir sınıf bütün büyük büyüklüklerde kategorik midir? Kompaktlık teoremi orada elimizde değildir ve biz onu hemen hemen her kısımda kullandık. Shelah'ın sanısı, bu türden sınıfların geniş bir ailesi için cevabın evet olduğunu söyler. Bölümün sonundaki notlar bunun hakkında daha çok şey söyler.

Başka bir yönde birinci mertebeden mantık korunur ve kategorik olsun olmasın, kümeler üzerinde az tipi olan bütün teoriler sorulur. Sıradaki bölüm bunu yapar ve planlanan F19 cildi teorilerin modellerine göre sınıflandırılmasıyla devam eder.

::: check chk:mcat-beyond

1. $T$, tam olarak bir sayılabilir modeli olan sayılamaz kardinallerde kategorik bir teori olsun. $T$ hangi büyüklüklerde kategoriktir?
2. Sayılabilir bir dildeki tam bir teorinin tam olarak üç sayılabilir modeli vardır. Bu teori sayılamaz kardinallerde kategorik olabilir mi?
3. $K$, $\aleph_1$ elemanlı bir cisim olsun. $K$ üzerinde, $\aleph_1$ büyüklüğünde, izomorfizma farkıyla kaç vektör uzayı vardır? Bu, @thm:mcat-shelah ile çelişir mi?
:::

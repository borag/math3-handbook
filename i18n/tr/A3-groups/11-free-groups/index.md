---
title: Serbest gruplar ve sunumlar
source: content/A3-groups/11-free-groups/index.md
source_hash: "8f838f73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a$ ve $b$ adında iki harf alın ve onları $a a^{-1} = a^{-1} a = e$ ile $b b^{-1} = b^{-1} b = e$ dışında hiçbir kural olmadan çarpın. $ab$ ve $ba$ çarpımları farklıdır, $a^2 b$ ve $b a^2$ farklıdır ve hiçbir kelime, sadeleşip hiçbir şey kalmadıkça $e$'ye eşit olmaz. Bu grubun Cayley çizgesi bir ağaçtır: her elemandan dört yeni elemana dört ayrıt çıkar ve hiçbir yürüyüş izini tekrar etmeden geri dönemez. @fig:pres-opening ağacın ilk beş düzeyini çizer.

::: figure fig:pres-opening {fig=a3-pres-opening width=0.6}
$a$ ve $b$ üzerindeki serbest grubun Cayley çizgesi. Yatay ayrıtların etiketi $a$, düşey ayrıtların etiketi $b$'dir ve dallar birbirine değmesin diye adım her düzeyde yarıya iner. $e$'den $n$ uzaklığında $4 \cdot 3^{n-1}$ eleman vardır.
:::

Bu grup $F_2$ serbest grubudur. İki üreteci olan her grup bunun bir bölüm grubudur ve $a^n = e$ ya da $ab = ba$ gibi kurallar ekleyerek belirli bir grup elde edersiniz. Üreteçlerin ve kuralların bir listesine sunum denir ve çoğu grubu yazmanın en kısa yoludur. Bu bölümde serbest grupları kuracak, sunumları tanımlayacak ve sunumla verilen bir grubun mertebesini Todd ve Coxeter yöntemiyle bulacağız. Serbest bir grubun alt gruplarının serbest olduğunu ispatlayacağız ve bir sınırla bitireceğiz: sunumla verilen her grupta kelimelerin eşitliğine karar veren bir algoritma yoktur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- harflerden ve onların terslerinden oluşan bir kelimeyi indirgemek ve sonucun neden sadeleştirmelerin sırasına bağlı olmadığını açıklamak;
- bir küme üzerindeki serbest grubu indirgenmiş kelimeleriyle ve evrensel özelliğiyle betimlemek;
- bir sunumu okumak, verilen bir grubun verilen bir sunuma sahip olduğunu ispatlamak ve $D_n$, $\mathbb{Z}^2$ ve $Q_8$ için sunumlar bulmak;
- küçük bir sunumda yan küme sayımını elle, daha büyük bir sunumda program ile yapmak;
- serbest bir grupta sonlu indeksli bir alt grubun serbest üreteçlerini Schreier çizgesinden bulmak ve rankını hesaplamak;
- kelime problemi hakkında bilinenleri söylemek ve üç ipli örgü grubunun sunumunu okumak.

## Ön koşullar

Bölüm 2'den [[subgroup-generated|üretilen alt grupları]] ve üreteçlerle yazılan kelimeleri (@prop:cos-words), [[cayley-graph|Cayley çizgelerini]] (@def:cos-cayley-graph) ve kuaterniyon grubunu (@def:cos-quaternion) bilmeniz gerekir. Bölüm 3'ten [[normal-subgroup|normal alt grupları]], bölüm gruplarını ve bir bölüm grubundan çıkan dönüşümleri (@prop:hom-universal, @thm:hom-first-isomorphism) ve değişmelileştirmeyi (@prop:hom-abelianization) bilmeniz gerekir. Bölüm 4'ten [[group-action|etkileri]] ve yörünge-sabitleyen teoremini (@thm:act-orbit-stabilizer) bilmeniz gerekir. Bölüm 8'den serbest Abel gruplarını ve onların rankını (@def:fab-free-abelian, @thm:fab-rank-invariant) bilmeniz gerekir.

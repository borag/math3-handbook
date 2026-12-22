---
title: Sonlu ötesi tümevarım ve özyineleme
source: content/F3-set-theory/04-transfinite-recursion/index.md
source_hash: "b1d6f581"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal sayılar üzerindeki tümevarım bir seferde bir adım ilerler: $0$'dan $1$'e, $1$'den $2$'ye ve böyle devam eder. Ordinaller üzerinde bu yetmez. $\omega$ ordinali bütün doğal sayılardan sonra gelir ama onların hiçbirinin ardılı değildir. Ordinaller üzerindeki bir tümevarım üçüncü bir durum ister: limit. @fig:tfr-opening içindeki resim üç durumu ordinal doğrusu üzerinde gösterir.

::: figure fig:tfr-opening {fig=f3-tfr-opening width=0.95}
$\omega \cdot 2$'ye kadar olan ordinaller. Bir sonlu ötesi tümevarım ya da özyinelemenin üç durumu vardır. $0$'dan başlar. Her ordinalden, $\omega + 1$'den $\omega + 2$'ye geçişte olduğu gibi, onun ardılına geçer. $\omega$ gibi bir limitte, kendisinden hemen önce gelen bir ordinal olmadığı için limitin altındaki bütün ordinalleri aynı anda kullanır.
:::

Bu bölüm, üç duruma karşılık gelen iki ilkeyi ispatlar. Sonlu ötesi tümevarım, bir önermeyi bütün ordinaller için ispatlar. Sonlu ötesi özyineleme, bütün ordinaller üzerinde bir fonksiyon tanımlar ve her değeri kendisinden önceki değerlerden elde eder. İki ilke de her iyi temelli bağıntı için işe yarar; iyi temelli bağıntı, boş olmayan her kümede minimal bir elemanın bulunduğu bağıntıdır. Elemanlık, temel aksiyomu sayesinde böyle bir bağıntıdır.

Özyineleme teoremi, kitabın geri kalanında en çok kullanılan araçtır. Bölüm 5, ordinallerin toplamını, çarpımını ve kuvvetini özyinelemeyle tanımlar. Bölüm 10, kümülatif hiyerarşinin $V_\alpha$ aşamalarını ve bir kümenin rankını aynı yolla tanımlar. Bu bölüm iki ilk kullanım da verir. Ordinaller üzerindeki bir normal fonksiyonun sabit noktaları vardır ve $\alpha \mapsto \omega + \alpha$ fonksiyonunun ilk sabit noktası $\omega^2$'dir. Noktalarını öncüllerine göre birbirinden ayıran iyi temelli bir bağıntı, geçişken bir küme üzerindeki elemanlık bağıntısının bir kopyasıdır: bu, Mostowski çöküşüdür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bütün ordinaller hakkındaki önermeleri, bir durumlu ya da üç durumlu sonlu ötesi tümevarımla ispatlamak;
- iyi temelli bağıntıları iyi temelli olmayanlardan ayırmak ve sonlu bir iyi temelli bağıntının ranklarını hesaplamak;
- sonlu ötesi özyineleme teoremini ifade edip ispatlamak ve değiştirmeyi nerede kullandığını söylemek;
- ordinaller üzerinde üç durumlu özyinelemeyle fonksiyonlar tanımlamak;
- bir normal fonksiyonun istenildiği kadar büyük sabit noktalarının olduğunu ispatlamak ve $\alpha \mapsto \omega + \alpha$ fonksiyonunun ilk sabit noktasını bulmak;
- sonlu bir genişlemeli bağıntının Mostowski çöküşünü elle ve bir programla kurmak;
- Mathlib'de iyi temelli özyinelemeyi ve normal fonksiyonları okumak.

## Ön koşullar

Bölüm 3'e ihtiyacınız var: iyi sıralamalar, başlangıç dilimleri, von Neumann ordinalleri ve üç tür ordinal (@def:wo-well-order, @def:wo-ordinal, @prop:wo-three-kinds). Bölüm 1'den sınıfları, değiştirmeyi ve temel aksiyomunu bilmeniz gerekir (@def:zfc-class, @def:zfc-replacement, @def:zfc-foundation). Bölüm 2'den, bu bölümün genişlettiği $\omega$ üzerindeki özyineleme teoremine ihtiyacınız var (@thm:zrel-recursion). F1'den güçlü tümevarımı bilmeniz gerekir (@thm:strong-induction). Kısım 4.7, Kısım 3.8'deki Lean kodunu kullanır.

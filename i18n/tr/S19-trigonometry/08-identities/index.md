---
title: '$\sin^2 x + \cos^2 x = 1$ ve diğer özdeşlikler'
source: content/S19-trigonometry/08-identities/index.md
source_hash: "8be3b092"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Herhangi bir $t$ gerçek sayısı alın, örneğin $t = 2.4$. Hesap makinesi $\sin 2.4 \approx 0.6755$ ve $\cos 2.4 \approx -0.7374$ verir. Karelerin değerleri yaklaşık $0.4563$ ve $0.5437$'dir ve toplamları 1'dir. $t = 100$ ya da $t = -7.3$ deneyin, kareler toplamı yine 1 olur. @fig:idn-opening içindeki resim bunun nedenini gösteriyor. $P(t) = (\cos t, \sin t)$ noktası birim çember üzerindedir, bu yüzden orijine uzaklığı 1'dir.

::: figure fig:idn-opening {fig=s19-idn-opening width=0.45}
Birim çember üzerindeki $P(t)$ noktası ve dik kenarları $|\cos t|$ ile $|\sin t|$, hipotenüsü 1 olan dik üçgen.
:::

Bölüm 1'de $\sin^2 A + \cos^2 A = 1$ eşitliğini dar açılar için Pisagor bağıntısıyla ispatlamıştık. Bu bölümde onu her gerçek sayı için ispatlıyoruz ve kullanıyoruz. $\sin t$, $\cos t$ ve $\tan t$ değerlerinden birinden ve bölgeden diğer ikisini buluruz. Özdeşliğin ne olduğunu, bir özdeşliğin nasıl ispatlanacağını ve birkaç sayının bir denklemin özdeşlik olmadığını nasıl gösterebileceğini öğreniyoruz. Sonra ifadeleri sadeleştiririz, $\sin^4 x + \cos^4 x$ ifadesinin görüntü kümesini buluruz ve bir eğriden parametreyi yok ederiz.

::: note {for=teachers}
Kısım 1, Pisagor özdeşliğini uzaklık formülünden ispatlar ve $1 + \tan^2 t = \frac{1}{\cos^2 t}$ eşitliğini çıkarır. Kısım 2, bir değerden ve bölgeden diğer değerleri bulur. Kısım 3, bir trigonometrik özdeşliği tanım kümesiyle birlikte tanımlar ve ispatı değerlerin kontrol edilmesiyle karşılaştırır. Kısım 4, özdeşlikleri sadeleştirmek, görüntü kümelerini bulmak ve bir parametreyi yok etmek için kullanır. En sık görülen hata, ispatlanacak denklemden yola çıkıp doğru bir ifadeye ulaşmaktır. Öğrencilerden her ispatı, bir tarafından öbür tarafına giden eşit ifadelerden oluşan bir zincir olarak yazmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $\sin^2 t + \cos^2 t = 1$ ve $1 + \tan^2 t = \frac{1}{\cos^2 t}$ eşitliklerini, tanımlı oldukları bütün $t$ gerçek sayıları için ispatlamak;
2. $\sin t$ değerinden ve $t$'nin bulunduğu bölgeden $\cos t$ ve $\tan t$ değerlerini bulmak, üç değerden herhangi biri için de aynısını yapmak;
3. bir trigonometrik özdeşliğin, tanım kümesi dâhil, ne olduğunu açıklamak;
4. bir özdeşliği eşit ifadelerden oluşan bir zincirle ispatlamak ve bir denklemin özdeşlik olmadığını tek bir değerle göstermek;
5. trigonometrik ifadeleri sadeleştirmek ve $x = a\cos t$, $y = b\sin t$ eğrisinden $t$ parametresini yok etmek.

## Başlamadan önce

Bölüm 6'dan bir gerçek sayının sinüsünü, kosinüsünü ve tanjantını (@def:rad-trig) ve @prop:rad-symmetry içindeki simetri kurallarını bilmeniz gerekir. Bölüm 5'ten sinüsün ve kosinüsün dört bölgedeki işaretlerini bilmeniz gerekir. Bölüm 7'den sinüsün ve kosinüsün grafiklerini bilmeniz gerekir. Bölüm 1'den $\sin^2 t = (\sin t)^2$ kuralını bilmeniz gerekir. S16'dan uzaklık formülünü (@eq:pyt-distance), S11'den de [[identity|özdeşliğin]] anlamını (@def:how-identity) bilmeniz gerekir.

---
title: Kuralları olan bir kasaba
source: content/D7-extremal-combinatorics/08-linear-algebra-method/01-ldim-opening.md
source_hash: "df5bd4fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek kuralı

Kasabanın insanları $1, \dots, 6$ olsun. Tek kuralı altında altı kulüplük bir liste bulmak kolaydır: her kişi, tek üyeli bir kulüptür. Bütün büyüklükler 1'dir ve iki kulübün ortak üyesi yoktur. @fig:ldim-opening içinde soldaki kulüpler daha büyüktür. Bunlar beş üyeli altı kümedir. Bunların herhangi ikisinin dört ortak üyesi vardır, bu yüzden kural yine sağlanır.

Yedi kulüp olabilir mi? Elle arama uzun sürer, çünkü büyüklüğü tek sayı olan 32 küme vardır. Hepsini aynı anda kapsayan bir gerekçeye ihtiyacımız var.

Bir $S$ kulübünü altı sayılık bir satır olarak yazın. $i$ yerindeki eleman, $i$ kişisi $S$'nin üyesiyse 1, değilse 0'dır. İki kulüp $S$ ve $T$ için satırları eleman eleman çarpın ve toplayın. Bir çarpım, ancak ve ancak kişi her iki kulüpteyse 1'dir. Bu yüzden toplam $\lvert S \cap T \rvert$ olur. $S = T$ için toplam $\lvert S \rvert$ olur.

Şimdi yalnızca çift ve tek olmayı sayın, yani $1 + 1 = 0$ olsun. O zaman tek kuralı şunu söyler: bir satırın kendisiyle çarpımı 1'dir ve iki farklı satırın çarpımı 0'dır. Bunlar, birbirine dik birim vektörlerden oluşan bir listenin kurallarıdır. Altı koordinatlı bir gerçek uzayda böyle en çok altı vektör vardır. Sonraki kısım, modulo 2 saydığımızda da aynısının doğru olduğunu gösterir ve $n$ kişi için $n$ sınırını verir.

## Çift kuralı

Çift kuralı altında her satırın kendisiyle çarpımı 0'dır. Sıfırdan farklı hiçbir gerçek vektör bunu yapmaz, ama $\mathbb{F}_2$ üzerinde bu yaygındır. Altı kişiyi üç çifte ayırın ve her çift bir kulübe ya birlikte katılsın ya da hiç katılmasın. Böyle $2^3 = 8$ kulüp vardır ve boş kulüp de bunlardan biridir. @fig:ldim-opening içinde sağdaki parça bunları gösterir. Bütün büyüklükler ve bütün kesişimler çifttir.

::: example ex:ldim-six (Altı kişi)
Altı kişi için tek kuralı en çok 6 kulübe, çift kuralı ise en çok 8 kulübe izin verir. Her iki sınırı da @sec:ldim-oddtown kısmında ispatlarız. Çiftlerden oluşan kulüpler 8'in mümkün olduğunu gösterir. Tek üyeli altı kümenin yanında bir kulübe daha yer var mı? Yeni bir $S$ kulübünün her $\{i\}$ ile kesişimi çift olmalıdır, bu yüzden bütün $i$ için $i \notin S$ olur. O zaman $S$ boştur ve büyüklüğü olan 0 çifttir. Demek ki bu liste büyüyemez ve teorem gereğince başka hiçbir liste daha uzun değildir.
:::

Büyüyemeyen bir liste, en büyük listelerden biri olmayabilir. Tek kuralı altında $\{1, 2, 3, 4, 5\}$ ve $\{6\}$ kulüplerini alın. Üçüncü bir $S$ kulübünün $1, \dots, 5$ arasındaki üyelerinin sayısı çift olmalıdır ve $S$, 6'yı içermemelidir. O zaman büyüklüğü çifttir. Demek ki iki kulüplük bu liste de büyüyemez. Bütün listeler için geçerli bir sınır, listenin nasıl yapıldığına bağlı olmayan bir ispat gerektirir.

## Satırların bildikleri

@fig:ldim-opening iki tablo içerir ve yöntem böyle bir tabloyu iki yolla okur. Satırların listesi olarak tablo, boyutu kişi sayısı olan bir uzaydaki vektörlerin listesidir. Bir $A$ matrisi olarak tablonun $A A^{\mathsf T}$ çarpımı vardır ve bu çarpımın $S$ ve $T$ kulüplerine karşılık gelen elemanı $\lvert S \cap T \rvert$ olur. $A A^{\mathsf T}$ matrisinin rankı en çok $A$'nın rankı kadardır, bu da en çok sütun sayısı kadardır. Bu yüzden kural $A A^{\mathsf T}$ matrisini tam ranklı yapıyorsa, kulüplerin sayısı en çok kişilerin sayısı kadardır.

Cisim bir seçimdir. $\lvert S \cap T \rvert$ tam sayıları $\mathbb{R}$ içinde ya da bir $p$ asalına göre modulo $p$ okunabilir. Tek ya da çift olma üzerine bir kural $\mathbb{F}_2$ cismini ister. @sec:ldim-intersections kısmında modulo $p$ bir kural $p$ asalını kullanır. Aynı matrisin farklı cisimler üzerinde farklı rankları olabilir, bu yüzden her ispat hangi cismi kullandığını söylemelidir.

::: check chk:ldim-opening
1. Beş kişilik bir kasabanın beş kulübünün büyüklükleri $1, 1, 1, 1, 5$'tir. Tek kuralı sağlanabilir mi?
2. Çift kuralı altındaki 7 kişilik bir kasabada, çiftler birlikte kalırsa, üç çift ve eşi olmayan bir kişi kaç kulüp verir?
3. Bir $A$ kulüp tablosu için $A A^{\mathsf T}$ matrisinin köşegen elemanları nelerdir?
:::

---
title: Naif kavrama ve Russell paradoksu
source: content/F3-set-theory/01-paradoxes-axioms/01-zfc-russell.md
source_hash: "889a9891"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“$x$, 5'ten büyük bir doğal sayıdır” özelliğini ele alın. Bu özellik $\{6, 7, 8, \dots\}$ kümesini tanımlar. Şimdi “$x$, iki elemanlı bir kümedir” özelliğini ele alın. Bu özellik bir küme tanımlar mı? F1'de cevap evet gibi görünüyordu, çünkü her özellik, o özelliğe sahip nesnelerin kümesini tanımlıyor gibiydi. Bu kısım cevabın hayır olduğunu ve bunun nedeninin küçük bir ayrıntı olmadığını gösterir. Bazı özellikler hiçbir küme tanımlamaz.

## Kavrama kuralı

Kümeler üzerine ilk yazanlar olan Cantor ve Frege, kümeleri özelliklerin kaplamları olarak kullandı. Kullandıkları kurala kavrama denir.

> *Naif kavrama.* Her $P(x)$ özelliği için, elemanları tam olarak $P$ özelliğine sahip $x$ nesneleri olan bir $\{x : P(x)\}$ kümesi vardır.

Kural doğaldır ve F1'deki kümelerin çoğu ondan gelir. $\{x \in \mathbb{R} : x^2 < 2\}$ kümesi “$x$ bir gerçek sayıdır ve $x^2 < 2$” özelliğinden gelir. Boş küme “$x \ne x$” özelliğinden gelir. Kural doğru olsaydı, bütün küme teorisi için tek bir araç sağlardı.

Kural doğru değildir. Haziran 1902'de Bertrand Russell, Gottlob Frege'ye kuralın bir çelişkiye yol açtığını yazdı. Frege de aritmetik üzerine çalışmasının temelinin yıkıldığı yanıtını verdi [@vanheijenoort1967]. F1 bu çelişkiyi @thm:russell olarak ispatlamıştı. Burada onu, bu bölümün kullandığı biçimde yeniden ispatlıyoruz.

## Russell paradoksu

::: example ex:zfc-russell-set (Russell topluluğu)
$R$, $x \notin x$ koşulunu sağlayan bütün $x$ kümelerinin topluluğu olsun. Bildiğiniz kümelerin çoğu $R$ içindedir. $\{1, 2\}$ kümesi kendi elemanı değildir, dolayısıyla $\{1, 2\} \in R$. $\mathbb{N}$ kümesi bir doğal sayı değildir, dolayısıyla $\mathbb{N} \in R$. $x \in x$ olan bir $x$ kümesi tuhaf olurdu ve F1'deki hiçbir küme böyle değildir. Ama kavrama kuralı bu tür kümeleri yasaklamaz ve $R$'nin bir küme olduğunu söyler.
:::

Şimdi $R \in R$ olup olmadığını sorun. @fig:zfc-russell içindeki resim iki durumu gösterir.

- $R \in R$ ise $R$, $R$'yi tanımlayan özelliğe sahiptir, dolayısıyla $R \notin R$.
- $R \notin R$ ise $R$, “$x \notin x$” özelliğine sahiptir, dolayısıyla $R \in R$.

Her durum diğerine götürür, yani $R \in R$ ancak ve ancak $R \notin R$ ise. Bu bir çelişkidir. Demek ki kavrama kuralı yanlıştır: “$x \notin x$” özelliği hiçbir küme tanımlamaz. Bu argümana **Russell paradoksu** (Russell's paradox) denir.

::: figure fig:zfc-russell {fig=f3-zfc-russell width=0.85}
Russell paradoksunun iki durumu. Solda: $R$, $R$ topluluğunun içindeyse $x \notin x$ testini geçemez, dolayısıyla dışarıda olmalıdır. Sağda: $R$ dışarıdaysa testi geçer, dolayısıyla içeride olmalıdır. Oklar dönüp durur ve iki durumun hiçbiri kararlı değildir.
:::

İspat, kümeler hakkında hiçbir olgu kullanmaz. Yalnızca bir $\in$ bağıntısının mantığını kullanır. Bir $r$ için şu özelliğin sağlandığını varsayın: her $x$ için, $x \in r$ ancak ve ancak $x \notin x$ ise. $x = r$ alın: o zaman $r \in r$ ancak ve ancak $r \notin r$ olur, bu da yanlıştır. Demek ki hiçbir $r$ bu özelliğe sahip değildir. Aynı argüman, tam olarak kendini tıraş etmeyen kişileri tıraş eden bir berber olmadığını da gösterir. Argümanın bu biçimini @thm:zfc-no-universal-set ispatında kullanacağız ve Kısım 1.8 onu Lean'de yazar.

## Cantor paradoksu

Cantor teoremi ikinci bir paradoks verir. @thm:cantor-power-set gereğince hiçbir $A$ kümesinden kendi $\mathcal{P}(A)$ kuvvet kümesi üzerine bir örten fonksiyon yoktur. Kavrama kuralının, bütün kümelerin $U = \{x : x = x\}$ kümesini verdiğini varsayın. $U$'nun her alt kümesi bir kümedir, dolayısıyla $U$'nun bir elemanıdır ve $\mathcal{P}(U) \subseteq U$ olur. O zaman, $x \subseteq U$ ise $x$'i $x$'e, değilse $\emptyset$'ye gönderen dönüşüm $U$'dan $\mathcal{P}(U)$ üzerine bir örten fonksiyondur. Bu, Cantor teoremiyle çelişir. Cantor bu türden bir paradoksu, van Heijenoort'un kaynak kitabında çevirisi bulunan 1899 tarihli bir mektupta Dedekind'e anlattı [@vanheijenoort1967]. Her küme $U$'nun bir alt kümesi olduğundan dönüşüm her $x$'i $x$'e gönderir. Cantor teoreminin ispatı bu durumda köşegen kümesini, yani $\{x \in U : x \notin x\}$ kümesini kurar. Bu da Russell'ın $R$ kümesidir. Yani iki paradoks tek bir argümandır.

## Burali-Forti paradoksu

Üçüncü bir paradoks daha vardır ve Bölüm 3'ün tanımladığı ordinallerle ilgilidir. Ordinaller büyüklüklerine göre iyi sıralıdır. Bir küme oluştursalardı, bu küme her ordinalden, dolayısıyla kendisinden de büyük bir ordinal olurdu. Bu, Burali-Forti paradoksudur. Burada onu yalnızca adlandırmak için anıyoruz, Bölüm 3 onu tam olarak ispatlar. Paradoks, bütün ordinallerin topluluğunun bir küme olmadığını gösterir.

## Çıkış yolu

Üç paradoksun kaynağı aynıdır. Her biri, fazla büyük bir topluluğu, yani belli bir özelliğe sahip bütün kümelerin topluluğunu, bir küme gibi ele alır. Zermelo'nun 1908 tarihli aksiyomları [@zermelo1908] bu kaynağı ortadan kaldırır. Bu aksiyomlar, $\{x : P(x)\}$ topluluğunu yalnızca elinizde zaten bulunan bir $A$ kümesinden ayırarak oluşturmanıza izin verir:
$$ \{x \in A : P(x)\} . $$
Bu, Kısım 1.3'teki ayırma aksiyomudur. Diğer aksiyomlar bazı kümelerin var olduğunu söyler: boş küme, ikililer, birleşimler, kuvvet kümeleri, bir sonsuz küme ve görüntüler. Bu kuralla Russell argümanı artık bir çelişki vermez. Bir teorem verir: her $A$ kümesi için $\{x \in A : x \notin x\}$ kümesi $A$'nın elemanı değildir. Böylece hiçbir küme bütün kümeleri içermez (@thm:zfc-no-universal-set).

Russell'ın 1908'de önerdiği ikinci bir çıkış yolu vardır [@russell1908]. Her nesne bir tip alır ve bir küme yalnızca daha düşük tipteki nesneleri içerebilir, dolayısıyla “$x \in x$ mi?” sorusu sorulamaz. Lean'in tip teorisi bu fikirden gelir ve Kısım 1.8 onun kümeleri nasıl ele aldığını gösterir. Bu kitap Zermelo'yu izler ve kitaptaki bütün kümeler tek bir evren içinde, tek bir $\in$ bağıntısıyla yaşar.

::: check chk:zfc-russell
1. $A = \{1, \{1\}, \{\{1\}\}\}$ olsun. $A$'nın hangi $x$ elemanları $x \in A$ ve $x \notin x$ koşullarını sağlar? $\{x \in A : x \notin x\}$ kümesi $A$'nın bir elemanı mıdır?
2. Argümanın berber biçiminde $r$ yerine ne geçer, $x \in y$ yerine ne geçer?
3. Metindeki dönüşüm için Cantor teoreminin ispatındaki köşegen kümesi neden Russell kümesine eşittir?
:::

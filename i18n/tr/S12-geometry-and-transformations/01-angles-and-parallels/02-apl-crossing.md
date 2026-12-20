---
title: Kesişen iki doğru
source: content/S12-geometry-and-transformations/01-angles-and-parallels/02-apl-crossing.md
source_hash: "e8a4a572"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makası açın. İki bıçak vidanın olduğu yerde kesişir ve dört açı oluşturur. Makası daha çok açtığınızda dört açının hepsi değişir ama karşılıklı açılar eşit kalır. S7'de bunu açıölçerle görmüştünüz. Burada bunu ispatlayacaksınız.

## Ters açılar

@fig:apl-crossing (a)'da $l$ ve $m$ doğruları $O$ noktasında kesişir ve $a$, $b$, $c$ ve $d$ açılarını oluşturur. $a$ ve $b$ açıları bir kolu paylaşır, $b$ ve $c$ açıları da öyle. $a$ ve $c$ açıları ise kol paylaşmaz: $O$ noktasının iki yanında birbirine bakarlar.

::: figure fig:apl-crossing {fig=s12-apl-crossing width=0.85}
(a) İki doğru kesişir ve dört açı oluşturur. $a$ ve $c$ açıları ters açılardır, $b$ ve $d$ açıları da öyle. (b) İspatın fikri: $a$ ve $b$ açıları $l$ üzerinde bir doğru açı oluşturur, $b$ ve $c$ açıları da $m$ üzerinde bir doğru açı oluşturur.
:::

::: definition def:apl-vertically-opposite (Ters açılar)
İki doğru bir $O$ noktasında kesişir ve $O$ noktasında dört açı oluşturur. Bu açılardan kol paylaşmayan ikisine **ters açılar** denir.
:::

$c$ açısının kolları, $a$ açısının kollarının $O$ noktasından öteye uzatılmış hâlidir. İngilizcede bu açıların adındaki “vertically” sözcüğü “vertex” (köşe) sözcüğünden gelir. “Yukarı aşağı” anlamına gelmez.

## Teorem ve ispatı

::: theorem thm:apl-vertically-opposite (Ters açılar eşittir)
İki doğru kesiştiğinde ters açılar eşittir.
:::

::: proof
$l$ ve $m$ doğruları $O$ noktasında kesişsin ve @fig:apl-crossing içindeki gibi $a$, $b$, $c$ ve $d$ açılarını oluştursun. $a = c$ olduğunu gösterelim.

$a$ ve $b$ açıları $O$ noktasında $l$ doğrusu üzerindedir, bu yüzden $a + b = 180^\circ$. $b$ ve $c$ açıları $O$ noktasında $m$ doğrusu üzerindedir, bu yüzden $b + c = 180^\circ$. O zaman
$$a = 180^\circ - b \quad \text{ve} \quad c = 180^\circ - b,$$
yani $a = c$. Aynı adımlar $b$, $c$ ve $d$ ile $b = d$ sonucunu verir.
:::

S7'de aynı bilgiyi açıölçerle bulmuştunuz (@prop:prot-opposite). O sonuç en yakın dereceye kadar ve yalnızca ölçtüğünüz kesişimler için geçerliydi. İspat ise açıların kesişen her doğru çifti için tam olarak eşit olduğunu gösterir.

::: example ex:apl-opposite-equation (Ters açılardan bir denklem)
İki doğru kesişir ve ters açıları $(3x + 10)^\circ$ ve $(5x - 30)^\circ$ olur. Dört açıyı da bulun.

Ters açılar eşittir, bu yüzden $3x + 10 = 5x - 30$. İki taraftan $3x$ çıkarın: $10 = 2x - 30$. İki tarafa $30$ ekleyin: $40 = 2x$, yani $x = 20$. İki açı $3 \cdot 20 + 10 = 70$ derece ve $5 \cdot 20 - 30 = 70$ derecedir. Diğer iki açının her biri $70^\circ$'nin bütünleridir, yani $110^\circ$'dir.
:::

::: pitfall pit:apl-opposite-not-next (Ters olmak ile komşu olmak aynı şey değildir)
@fig:apl-crossing (a)'da $a$ ve $b$ açıları bir kolu paylaşır. Bunlar ters açı değil, bütünler açılardır. Bu yüzden denklemleri $a = b$ değil, $a + b = 180$ olur. Denklemi yazmadan önce sorun: bu iki açı bir kolu paylaşıyor mu?
:::

## Bir kesişimde dik açılar

İki doğru dik açıyla kesişiyorsa bu iki doğru birbirine diktir. S7'de bir kesişimdeki tek bir dik açının dört dik açı verdiğini görmüştünüz (@prop:pla-one-right-four). Şimdi teorem kısa bir ispat verir. @fig:apl-perp (a)'da $a = 90^\circ$ olsun. $c$ açısı $a$ açısının ters açısıdır, bu yüzden $c = 90^\circ$. $b$ açısı $a$ açısının bütünleridir, bu yüzden $b = 180^\circ - 90^\circ = 90^\circ$. O zaman $d = b = 90^\circ$.

::: figure fig:apl-perp {fig=s12-apl-perp width=0.85}
(a) Bir kesişimdeki tek bir dik açı dört açının hepsini dik açı yapar. (b) $l$ doğrusunun $P$ noktasında $m$ doğrusu $l$'ye diktir. $n$ doğrusu $l$ ile $70^\circ$ yapar, bu yüzden $l$'ye dik değildir.
:::

Bir $l$ doğrusunun $P$ noktasından geçen kaç doğru $l$'ye diktir? Cevap için S7'den açıölçerle ilgili bir bilgiye ihtiyacımız var. Açıölçerin merkezini $P$ üzerine, taban çizgisini $l$ üzerine koyun. O zaman açıölçerdeki $0$ ile $180$ arasındaki her sayı, $l$ doğrusunun o tarafında $P$ noktasından çıkan bir ışın verir ve iki farklı sayı iki farklı ışın verir. Buna açıölçer bilgisi diyoruz ve onu @sec:apl-parallel-test içinde yine kullanacağız.

::: proposition prop:apl-one-perpendicular (Doğrunun bir noktasında tek dikme)
$P$, bir $l$ doğrusunun bir noktası olsun. $P$ noktasından geçen ve $l$'ye dik olan tam olarak bir doğru vardır.
:::

::: proof
$l$ doğrusunun bir tarafını ve $P$ noktasından çıkan bir ışınını seçin. Açıölçer bilgisine göre, $P$ noktasından o tarafta, $l$ doğrusunun ışınıyla $90^\circ$ yapan bir ışın vardır. Bu ışının doğrusu $l$ doğrusunu bir dik açıyla keser, yani $l$'ye diktir.

Şimdi $P$ noktasından geçen ve ikisi de $l$'ye dik olan iki doğru $m$ ve $n$ olsun. Bunların her birinin seçilen tarafta $P$ noktasından çıkan ve $l$ doğrusunun ışınıyla dik açı yapan bir ışını vardır. Açıölçer bilgisine göre bu ışın aynıdır, bu yüzden $m$ ve $n$ doğrularının iki ortak noktası vardır. İki farklı noktadan yalnızca bir doğru geçer, bu yüzden $m = n$.
:::

::: check chk:apl-crossing
1. İki doğru kesişiyor. Dört açıdan biri $38^\circ$. Diğer üçünü bulun.
2. İki ters açı $(2x + 25)^\circ$ ve $(4x - 15)^\circ$. $x$ değerini ve dört açıyı bulun.
3. Bir kesişimdeki iki açı bir kolu paylaşıyor. Biri $(x + 40)^\circ$, diğeri $(2x + 20)^\circ$. İki açıyı da bulun.
:::

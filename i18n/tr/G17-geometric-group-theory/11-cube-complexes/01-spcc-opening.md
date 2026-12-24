---
title: Kareler ve değişmeli harfler
source: content/G17-geometric-group-theory/11-cube-complexes/01-spcc-opening.md
source_hash: "a7284060"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a, b, c, d$ dört çemberi bir noktada buluşsun. Bunlara $[a, b]$, $[b, c]$ ve $[c, d]$ kelimeleri boyunca üç kare yapıştırıyoruz. Yeni $S$ uzayının temel grubu şudur:
$$ A = \langle a, b, c, d \mid [a, b], \ [b, c], \ [c, d] \rangle $$
Bu, @prop:cw-presentation sonucudur. Dört harf ve üç ikili, @fig:spcc-opening (a) ile gösterilen çizgeyi, yani dört köşeli bir yolu oluşturur. Demek ki çizge hem $S$'yi hem de $A$'yı belirler.

::: example ex:spcc-two-words (İki kelime)
1. $c\,a\,b\,a^{-1}c^{-1}b^{-1}$ kelimesi $A$ içinde $1$'dir. $a$ ile $b$ değişmeli olduğundan $b$ ile $a^{-1}$'in yerlerini değiştirebiliriz. Bu, $c\,a\,a^{-1}b\,c^{-1}b^{-1}$ kelimesini, bir sadeleştirmeden sonra da $c\,b\,c^{-1}b^{-1}$ kelimesini verir. Bu kelime $[b, c]$ bağıntısının tersidir.
2. $a\,d\,a^{-1}d^{-1}$ kelimesi $A$ içinde $1$ değildir. $F_2$, $x, y$ üzerindeki serbest grup olsun. $a \mapsto x$, $d \mapsto y$, $b \mapsto 1$, $c \mapsto 1$ dönüşümü üç bağıntıyı $1$'e gönderir, dolayısıyla bir $A \to F_2$ homomorfizmasına genişler (@thm:pres-dyck). Kelimenin görüntüsü $[x, y] \neq 1$ olur.
:::

Birinci durumda iki hamle kullandık: değişmeli olan iki komşu harfin yerlerini değiştirmek ve sadeleştirmek. İkinci durumda bir kelime için yeni bir fikre ihtiyacımız oldu. Bu iki hamlenin her durumda karar verdirdiğini bilmek isteriz.

$S$ uzayı sunumdan fazlasını içerir. Bir karenin ortasından geçen ve bir $b$ kenarının orta noktasından başlayan doğru, karşı kenarın orta noktasında biter; bu kenar da $b$'dir. Demek ki bu doğrular kapanır. $S$ içinde bunlardan dört tane vardır, her harf için bir tane, ve bunlardan herhangi ikisi ancak ve ancak harfleri değişmeli ise kesişir. Doğruların kesişme örüntüsü çizgeyi geri verir. Bu gözlemin bir karşıtı vardır ve bu karşıt, karelerden oluşan birçok kompleksi $S$ gibi uzayların sonlu örtülerinin alt komplekslerine dönüştürür.

Üç soru soruyoruz:

1. Bir kelimenin $1$ olup olmadığına nasıl karar verebiliriz ve çizgeden hangi alt grupları okuyabiliriz?
2. Başka hangi gruplar böyle bir grubun alt gruplarıdır?
3. Grubun sonlu bölümleri grubun elemanlarını birbirinden ayırabilir mi ve bir elemanı bir alt gruptan ayırabilir mi?

Cevaplar Kısım 11.4, 11.5 ve 11.6'dadır. Ondan önce her boyuttan küplere ihtiyacımız var, çünkü birbiriyle değişmeli olan üç harf bir küpü doldurur.

::: check chk:spcc-opening
1. $b\,d\,b^{-1}d^{-1}$, $A$ içinde $1$'e eşit midir?
2. Bir $\mathbb{Z}^2$ alt grubu üreten iki harf ve rankı $2$ olan bir serbest grup üreten iki harf bulun. Birinci ikili için hiçbir bağıntının kaybolmadığını gösterin: bir $A \to \mathbb{Z}^2$ homomorfizması bulun.
:::

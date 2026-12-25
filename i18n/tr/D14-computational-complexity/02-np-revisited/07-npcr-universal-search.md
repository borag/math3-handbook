---
title: Her algoritma kadar iyi olan bir algoritma
source: content/D14-computational-complexity/02-np-revisited/07-npcr-universal-search.md
source_hash: "efda5011"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sağlayan atamaları bulan en hızlı algoritmayı kimse bilmiyor. L. A. Levin 1973'te, bir sabit ve küçük bir çarpan farkıyla onun kadar hızlı olan bir algoritmayı yine de yazabileceğimizi fark etti [@levin1973]. Bu algoritma bütün programları aynı anda çalıştırır ve cevaplarını kontrol eder. Evet ya da hayır biçimindeki bir cevap kontrol edilemez, ama bir atama kontrol edilebilir. Bu yüzden atamayı isteriz.

::: theorem thm:npcr-levin-search (Levin'in evrensel araması) {lean="none: not in Mathlib"}
Aşağıdaki özellikleri taşıyan bir $W$ makinesi ve bir $q$ polinomu vardır.

1. $W$ bir $\varphi$ formülü üzerinde durursa, çıktısı $\varphi$'yi sağlayan bir atamadır.
2. Her $A$ makinesi için şu özellikte bir $c_A$ sabiti vardır. $\varphi$ sağlanabilir olsun. $A$, $\varphi$ üzerinde $t \geq 2$ adım sonra durursa ve çıktısı sağlayan bir atamaysa, $W$ de $\varphi$ üzerinde en çok
$$ c_A \, (t \log t + q(|\varphi|)) $$ {#eq:npcr-levin-bound}
adım sonra durur.
3. $\mathrm{P} = \mathrm{NP}$ ise öyle bir $r$ polinomu vardır ki $W$, sağlanabilir her $\varphi$ formülü üzerinde en çok $r(|\varphi|)$ adım sonra durur.
:::

Bu yönteme [[universal-search|**evrensel arama**]] (universal search) denir. $\log t$ çarpanı, şerit sayısı sabit olan evrensel makinenin bedelidir (@cor:tihi-universal).

::: proof
*$W$ makinesi.* Makine $j = 1, 2, 3, \dots$ aşamalarıyla çalışır. $j$ aşamasında, makinelerin $1 \leq |\alpha| \leq j / 2$ koşulunu sağlayan bütün $\alpha$ kodlarını dolaşır. Bunların her biri için şu işi baştan başlatır:

- $\langle \alpha, \varphi \rangle$ kelimesini bir şeride yazar;
- @cor:tihi-universal ile verilen $U$ evrensel makinesini bu kelime üzerinde çalıştırır; $U$'nun çıktısı, kodu $\alpha$ olan makinenin çıktısıyla aynıdır;
- $U$ durursa ve çıktı, $\varphi$'nin her değişkeni için bir harf içeren bir kelimeyse, bunun $\varphi$'yi sağlayıp sağlamadığını kontrol eder.

Kontrol başarılı olursa $W$ atamayı yazar ve durur. Kendine ait bir şeritteki bir sayaç, işi $2^{j - 2|\alpha|}$ adımdan sonra durdurur. Sonra $W$ öbür şeritleri siler. Bu, Madde 1'i ispatlar.

*Bir aşamanın maliyeti.* Uzunluğu $i$ olan $2^i$ kelime vardır. Bu yüzden $j$ aşamasındaki iş en çok
$$ \sum_{1 \leq i \leq j/2} 2^i \cdot 2^{j - 2i} = 2^j \sum_{1 \leq i \leq j/2} 2^{-i} < 2^j $$ {#eq:npcr-levin-stage}
adım sürer. Sayaç ve silme işlemi sabit bir çarpana mal olur. Kodları listelemek ve her biri için sayacı kurmak $O(j \, 2^{j/2}) = O(2^j)$ adım gerektirir. Bu yüzden $j$ aşaması en çok $C \, 2^j$ adım, $1, \dots, j$ aşamaları da en çok $2C \, 2^j$ adım sürer. $C$ sabiti $\varphi$'ye bağlı değildir.

*$A$'nın başarılı olduğu aşama.* $\alpha$, $A$'nın bir kodu olsun; $\varphi$ ve $t$ de Madde 2'deki gibi olsun. $\alpha$ için yapılan iş, girdi için $O(|\alpha| + |\varphi|)$ adımdan, $U$'nun en çok $c |\alpha| + c_u (1 + t \log t)$ adımından ve kontrol için en çok $q(|\varphi|)$ adımdan oluşur. $q$'yu $q(n) \geq n + 1$ olacak şekilde seçersek, bunların hepsi birlikte en çok $\tau = c'_A \, (t \log t + q(|\varphi|))$ adımdır. $j \geq 2 |\alpha|$, $2^{j - 2|\alpha|} \geq \tau$ koşulunu sağlayan en küçük sayı olsun. O zaman $2^{j - 2 |\alpha|} < 2 \tau$ olur ve $W$, $j$ aşamasında ya da daha önce durur. Bu yüzden $W$ en çok $2C \cdot 2^j \leq 4C \cdot 4^{|\alpha|} \cdot \tau$ adım atar. Bu, Madde 2'yi $c_A = 4C \cdot 4^{|\alpha|} \cdot c'_A$ ile ispatlar.

*Madde 3.* $\mathrm{P} = \mathrm{NP}$ olsun. O zaman bir $D$ makinesi $\mathrm{SAT}$'a polinom zamanda karar verir. Aşağıdaki $A$ makinesi, sağlanabilir her $\varphi$ için bir atama bulur. $i = 1, 2, \dots, m$ için $i$ numaralı değişkenin yerine $1$ değerini koyar, doğru olan tümceleri ve yanlış olan literalleri atar ve $D$'ye geriye kalanın sağlanabilir olup olmadığını sorar. Cevap hayır ise $0$ değerini alır. Böylece geriye kalan her zaman sağlanabilir kalır. $A$, $D$'yi en çok $m$ kez, $\varphi$'den daha uzun olmayan formüller üzerinde çağırır. Bu yüzden $A$'nın $t$ süresi $|\varphi|$'ye göre polinomdur ve Madde 2 iddiayı verir.
:::

::: example ex:npcr-levin (Dört program)
Programlar yalnızca $A_1, A_2, A_3, A_4$ olsun; burada $A_i$'nin $i$ harfli bir kodu vardır. Belli bir formül üzerinde $A_1$ hiç durmaz, $A_2$ ise kısa sürede yanlış bir atamayla durur. Kontrol de içinde olmak üzere, sağlayan bir atama için $A_3$'e $1000$ adım, $A_4$'e $20$ adım gerekir. $j$ aşamasında $A_i$ programı, $j \geq 2i$ ise $2^{j - 2i}$ adım alır.

$A_4$ için $2^{j - 8} \geq 20$ gerekir, bu yüzden $A_4$, $32$ adım aldığı $13$ numaralı aşamada başarılı olur. $A_3$ için $2^{j - 6} \geq 1000$, yani $16$ numaralı aşama gerekirdi. Başarıya kadar programlar en çok $4095 + 1023 + 255 + 31 + 20 = 5424$ adım almıştır; örneğin $A_1$ için bu sayı $2^{12} - 1 = 4095$'tir. Bu, $20 \cdot 4^4 = 5120$ sayısına yakındır. @fig:npcr-dovetail zamanın nasıl bölüştürüldüğünü gösterir.
:::

::: figure fig:npcr-dovetail {fig=d14-npcr-dovetail width=0.9}
@ex:npcr-levin içindeki dört programın $2$ ile $13$ arasındaki aşamalarda aldığı adımlar, logaritmik bir eksen üzerinde. Her aşamada bir program, kodu ondan bir harf kısa olan programın aldığının dörtte birini alır. Kesikli çizgi, $A_4$ için gereken $20$ adımı gösterir. $A_4$, $13$ numaralı aşamada başarılı olur.
:::

Demek ki $\mathrm{P} = \mathrm{NP}$ ise, sağlanabilir bütün formülleri polinom zamanda çözen bir programımız şimdiden vardır, ama onun $r$ polinomunu bilmeyiz. Sağlanabilir olmayan formüller üzerinde $W$ hiç durmaz. Bir saat için $r$ gerekirdi.

::: pitfall pit:npcr-levin-constant (Sabit küçük değildir)
@eq:npcr-levin-bound sınırı bir $4^{|\alpha|}$ çarpanını gizler. Alışılmış formüller için en iyi programın kodu $1000$ harfliyse, sınır $W$'nin $4^{1000} > 10^{600}$ kat daha yavaş olmasına izin verir.
:::

Aynı şey, kontrolün yerine problemin doğrulayıcısı konularak $\mathrm{NP}$'deki her problem için işe yarar. $W$ ve $A$ makineleri aynı kâhini kullanırsa ve bu kâhin için NP-tam olan bir kümenin sertifikalarını ararsak, ispat görelileşir.

::: check chk:npcr-universal-search
1. @ex:npcr-levin içinde $A_4$ için $40$ adım gereksin. Arama hangi aşamada başarılı olur?
2. $j$ aşamasında her programa aynı sayıda, yani $2^j$ adım verdiğimizi varsayın. @eq:npcr-levin-stage hesabında ne ters gider?
3. $\mathrm{P} = \mathrm{NP}$ olsun ve birinin bize $r$ polinomunu söylediğini varsayın. $W$ ile $\mathrm{SAT}$'a nasıl karar veririz?
:::

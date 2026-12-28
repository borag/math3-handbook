---
title: İki kat açılar ve yarım açılar
source: content/S19-trigonometry/10-double-half-angles/index.md
source_hash: "1f80dcf2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sin 30^\circ = \frac12$ olduğunu biliyoruz. $\sin 60^\circ$ bunun iki katı mıdır? $\frac12$'nin iki katı 1'dir ama $\sin 60^\circ = \frac{\sqrt3}{2} \approx 0.866$'dır. Demek ki açıyı iki katına çıkarmak sinüsü iki katına çıkarmaz. Bölüm 9'daki @fig:afm-opening içindeki resim, iki farklı açının toplamı için aynı şeyi göstermişti. @fig:dha-opening içindeki resim, iki kat açı için doğru kuralı veren bir üçgeni gösterir.

::: figure fig:dha-opening {fig=s19-dha-opening width=0.7}
$OAB$ üçgeninin uzunluğu 1 olan iki kenarı ve bunların arasında $2a$ açısı vardır. $AB$'nin orta noktasına çizilen $OM$ doğrusu açıyı iki eş açıya ayırır, bu yüzden $OM = \cos a$ ve $AM = \sin a$ olur. $B$'nin $OA$ üzerindeki yüksekliği $\sin 2a$'dır.
:::

$OAB$ üçgeninin alanı, $OA = 1$ tabanı ile $\sin 2a$ yüksekliğinin çarpımının yarısıdır. $OM$ doğrusu üçgeni, dik kenarları $\cos a$ ve $\sin a$ olan iki dik üçgene de böler. Bu yüzden alan aynı zamanda $2 \cdot \frac12 \sin a \cos a$'dır. İki alan eşittir, dolayısıyla $\sin 2a = 2\sin a \cos a$ olur. $\cos a$ çarpanı 1'den küçüktür ve $\sin 2a$'nın $2\sin a$'dan küçük olmasının nedeni budur.

Bu bölümde bu kuralı ve ona eşlik eden kuralları, Bölüm 9'daki toplam formüllerinden bütün açılar için elde ediyoruz. Sonra onları ters çevirip bir açının yarısının sinüsünü ve kosinüsünü buluyoruz. Bölüm 2, $\cos 15^\circ$ ve $\cos 36^\circ$ gibi tam değerleri akıllıca seçilmiş üçgenlerle bulmuştu. Burada aynı değerler hiçbir şekil çizmeden formüllerden çıkıyor ve kenar uzunlukları doğal sayı olan bütün dik üçgenleri, benzerlik farkıyla, buluyoruz.

::: note {for=teachers}
Kısım 1, toplam formüllerinde $b = a$ koyar. Kısım 2, $\cos 2a$ formülünü tersinden okur: önce kuvvet indirgeme olarak, sonra işaret sorusuyla birlikte yarım açı formülleri olarak. Kısım 3, üç kat açı formüllerini verir ve bunları, Bölüm 2'de altın üçgenden bulunan $\cos 36^\circ$ için kullanır; iki ispatı sınıfta öğrencilerle birlikte karşılaştırın. Kısım 4, sinüsü ve kosinüsü $t = \tan\frac{x}{2}$ cinsinden kesirler olarak yazar ve birim çemberde koordinatları rasyonel olan bütün noktaları bulur. Öğrenciler sık sık $\sin 2x = 2\sin x$ yazar ve yarım açı formüllerinde işareti unutur; iki hata da tek bir deneme açısıyla ortaya çıkar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $\sin 2a$, $\cos 2a$ ve $\tan 2a$ ifadelerini $a$'nın fonksiyonları cinsinden yazmak ve $\cos 2a$'nın üç biçimini kullanmak;
2. $\sin^2 x$ ve $\cos^2 x$ yerine $\cos 2x$ cinsinden ifadeler koymak ve bir açının yarısının sinüsünü, kosinüsünü ve tanjantını doğru işaretle bulmak;
3. üç kat açı formüllerini kullanmak ve bunlarla $\cos 36^\circ = \frac{1 + \sqrt5}{4}$ olduğunu yeniden ispatlamak;
4. $\sin x$ ve $\cos x$ ifadelerini $t = \tan\frac{x}{2}$ cinsinden yazmak ve bunu Pisagor üçlüleri bulmak için kullanmak.

## Başlamadan önce

Bölüm 9'dan @thm:afm-addition toplam formüllerine, @thm:afm-tangent içindeki $\tan(a + b)$ formülüne ve @thm:afm-harmonic harmonik biçimine ihtiyacınız var. Bölüm 2'den $30^\circ$, $45^\circ$ ve $60^\circ$ için tam değerlere (@prop:spa-values) ihtiyacınız var; orada bulunan $15^\circ$ ve $36^\circ$ değerlerini bilmek de yardımcı olur. Bölüm 5'ten $\theta$ açısının $(\cos\theta, \sin\theta)$ noktasına (@def:uci-sin-cos), simetri kurallarına (@thm:uci-symmetry) ve çemberin dört bölgesinde sinüsün ve kosinüsün işaretlerine ihtiyacınız var. Bölüm 6'dan radyanlara, Bölüm 8'den $\sin^2\theta + \cos^2\theta = 1$ eşitliğine ihtiyacınız var. S12'den Pisagor üçlülerine (@def:pyth-triple), S16'dan ikizkenar ve benzer üçgenlere ihtiyacınız var.

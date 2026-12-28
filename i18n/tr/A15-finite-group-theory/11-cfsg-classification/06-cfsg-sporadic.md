---
title: Sporadik gruplar
source: content/A15-finite-group-theory/11-cfsg-classification/06-cfsg-sporadic.md
source_hash: "f303089b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1965'te Janko, mertebesi 175 560 olan bir basit grup duyurdu, tam makale 1966'da geldi [@janko1966; @hiss2003]. Bu, yaklaşık bir yüzyıldan sonra bulunan ilk yeni sporadik gruptu. 1976'ya kadar yirmi tane daha bulundu, o zamandan beri ise hiç bulunmadı.

## Tablo

::: theorem thm:cfsg-sporadic-table (Sporadik gruplar) {lean="none: the groups are not in Mathlib"}
Sınıflandırma gereğince, tablonun her satırı için, izomorfizma farkıyla, bu mertebede tam olarak bir basit grup vardır. Hiçbir iki satırın mertebesi aynı değildir ve 26 grubun hiçbiri alterne ya da Lie tipi değildir.

| grup | mertebe | bulan | kuran |
| --- | --- | --- | --- |
| $M_{11}$ | $2^4 \cdot 3^2 \cdot 5 \cdot 11$ | Mathieu 1861 | |
| $M_{12}$ | $2^6 \cdot 3^3 \cdot 5 \cdot 11$ | Mathieu 1861 | |
| $M_{22}$ | $2^7 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11$ | Mathieu 1861 | Mathieu 1873 |
| $M_{23}$ | $2^7 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11 \cdot 23$ | Mathieu 1861 | Mathieu 1873 |
| $M_{24}$ | $2^{10} \cdot 3^3 \cdot 5 \cdot 7 \cdot 11 \cdot 23$ | Mathieu 1861 | Mathieu 1873 |
| $J_1$ | $2^3 \cdot 3 \cdot 5 \cdot 7 \cdot 11 \cdot 19$ | Janko 1965 | |
| $J_2$ | $2^7 \cdot 3^3 \cdot 5^2 \cdot 7$ | Janko 1968 | Hall, Wales 1968 |
| $J_3$ | $2^7 \cdot 3^5 \cdot 5 \cdot 17 \cdot 19$ | Janko 1968 | G. Higman, McKay 1969 |
| $J_4$ | $2^{21} \cdot 3^3 \cdot 5 \cdot 7 \cdot 11^3 \cdot 23 \cdot 29 \cdot 31 \cdot 37 \cdot 43$ | Janko 1976 | Cambridge'de bir grup matematikçi 1980 |
| $\mathrm{HS}$ | $2^9 \cdot 3^2 \cdot 5^3 \cdot 7 \cdot 11$ | D. Higman, Sims 1967 | |
| $\mathrm{McL}$ | $2^7 \cdot 3^6 \cdot 5^3 \cdot 7 \cdot 11$ | McLaughlin 1969 | |
| $\mathrm{He}$ | $2^{10} \cdot 3^3 \cdot 5^2 \cdot 7^3 \cdot 17$ | Held 1969 | G. Higman, McKay 1969 |
| $\mathrm{Suz}$ | $2^{13} \cdot 3^7 \cdot 5^2 \cdot 7 \cdot 11 \cdot 13$ | Suzuki 1969 | |
| $\mathrm{Co}_3$ | $2^{10} \cdot 3^7 \cdot 5^3 \cdot 7 \cdot 11 \cdot 23$ | Conway 1969 | |
| $\mathrm{Co}_2$ | $2^{18} \cdot 3^6 \cdot 5^3 \cdot 7 \cdot 11 \cdot 23$ | Conway 1969 | |
| $\mathrm{Co}_1$ | $2^{21} \cdot 3^9 \cdot 5^4 \cdot 7^2 \cdot 11 \cdot 13 \cdot 23$ | Conway 1969 | |
| $\mathrm{Fi}_{22}$ | $2^{17} \cdot 3^9 \cdot 5^2 \cdot 7 \cdot 11 \cdot 13$ | Fischer 1971 | |
| $\mathrm{Fi}_{23}$ | $2^{18} \cdot 3^{13} \cdot 5^2 \cdot 7 \cdot 11 \cdot 13 \cdot 17 \cdot 23$ | Fischer 1971 | |
| $\mathrm{Fi}_{24}'$ | $2^{21} \cdot 3^{16} \cdot 5^2 \cdot 7^3 \cdot 11 \cdot 13 \cdot 17 \cdot 23 \cdot 29$ | Fischer 1971 | |
| $\mathrm{Ly}$ | $2^8 \cdot 3^7 \cdot 5^6 \cdot 7 \cdot 11 \cdot 31 \cdot 37 \cdot 67$ | Lyons 1972 | Sims 1973 |
| $\mathrm{Ru}$ | $2^{14} \cdot 3^3 \cdot 5^3 \cdot 7 \cdot 13 \cdot 29$ | Rudvalis 1972 | Conway, Wales 1973 |
| $\mathrm{O'N}$ | $2^9 \cdot 3^4 \cdot 5 \cdot 7^3 \cdot 11 \cdot 19 \cdot 31$ | O'Nan 1976 | Sims 1973 |
| $\mathrm{HN}$ | $2^{14} \cdot 3^6 \cdot 5^6 \cdot 7 \cdot 11 \cdot 19$ | Thompson 1973 | Norton 1976 |
| $\mathrm{Th}$ | $2^{15} \cdot 3^{10} \cdot 5^3 \cdot 7^2 \cdot 13 \cdot 19 \cdot 31$ | Thompson 1973 | P. Smith, en geç 1976 |
| $B$ | $2^{41} \cdot 3^{13} \cdot 5^6 \cdot 7^2 \cdot 11 \cdot 13 \cdot 17 \cdot 19 \cdot 23 \cdot 31 \cdot 47$ | Fischer 1973 | Leon, Sims 1977 |
| $M$ | $2^{46} \cdot 3^{20} \cdot 5^9 \cdot 7^6 \cdot 11^2 \cdot 13^3 \cdot 17 \cdot 19 \cdot 23 \cdot 29 \cdot 31 \cdot 41 \cdot 47 \cdot 59 \cdot 71$ | Fischer, Griess 1973 | Griess 1981 |

Grupların yirmisi, $K$, $H$'de normal ve $H$, $M$'nin bir alt grubu olmak üzere $H/K$ bölüm gruplarına izomorftur. Öbür altı grup, $J_1$, $J_3$, $J_4$, $\mathrm{Ly}$, $\mathrm{Ru}$ ve $\mathrm{O'N}$ için bu yanlıştır.
:::

*Bu teorem burada ispatlanmaz*; bunun tek istisnası, Kısım 11.3'ün beş Mathieu grubunu kurmuş ve basit olduklarını ispatlamış olmasıdır. Mertebeler ATLAS'ta [@conway1985] ve açık bir tabloda [@oeisa001228] vardır. Hem çarpımı hem de ondalık yazılışı o tabloyla karşılaştırdık. Adlar ve yıllar, Hiss'in bir derlemesini izler [@hiss2003]. Son sütundaki boş bir hücre, grubu aynı kişilerin aynı çalışmada kurduğu anlamına gelir.

İki sütun vardır, çünkü bir grup sık sık, var olduğunu henüz kimse bilmeden bulunmuştur. Biri, belirli bir alt grubu olan bir basit grubun var olduğunu varsaydı ve onun mertebesini ve karakterlerinin bir kısmını hesapladı. Bu iyi bir kanıttı, ama bir ispat değildi. Sonra başka biri, birçok kez bir bilgisayarla, grubu kurdu. Yılların çoğu basım yıllarıdır ve bu yüzden keşiften sonra olabilir. Fischer gruplarını 1969'da Oberwolfach'ta anlattı [@hiss2003], Janko ise $J_4$'ü 1974'ün başında buldu [@solomon2001]. $\mathrm{HN}$, $\mathrm{Th}$ ve $M$'nin mertebelerini Conway, Harada ve Thompson buldu [@hiss2003]. $\mathrm{O'N}$ için kurulumun yılı daha erkendir bile.

## Bir grup bulmanın dört yolu

*Permütasyonlar.* Mathieu grupları en eskileridir ve Kısım 11.3 onları kurdu.

*Bir involüsyonun merkezleyeni.* Bu, Kısım 11.4'ün planıdır ve Janko onu izledi. $L \cong \mathrm{PSL}_2(q)$ olmak üzere $C_G(z) = \langle z \rangle \times L$ olan bir $z$ involüsyonu bulunan basit gruplar aradı. Bazı $q$'lar için böyle gruplar biliniyordu. $q = 5$ için bir çelişki bulmadı. Hepsi eşlenik olan $175\,560/120 = 1463$ involüsyonu bulunan $J_1$'i buldu. Sonra başka bir merkezleyen, mertebesi 1920 olan bir grup aldı ve bu merkezleyeni olan iki basit grup vardır. Bunlar $J_2$ ve $J_3$'tür [@solomon2001]. $\mathrm{He}$, $\mathrm{Ly}$, $\mathrm{O'N}$ ve $J_4$ grupları benzer bir yolla bulundu.

*Bir kafes.* Leech 24 boyutta eşit yuvarların, merkezleri bir kafes oluşturan yoğun bir paketlemesini bulmuştu. Conway 1968'de onun simetri grubunu inceledi ve $\{1, -1\}$ grubuna göre bir bölüm grubu olarak $\mathrm{Co}_1$'i buldu [@conway1969]. Belirli vektörlerin ve belirli vektör ikililerinin sabitleyenleri $\mathrm{Co}_2$, $\mathrm{Co}_3$, $\mathrm{McL}$ ve $\mathrm{HS}$'yi verir. Toplam on iki sporadik grup, $\mathrm{Co}_1$'in alt gruplarının bölüm gruplarıdır: beş Mathieu grubu ve $J_2$, $\mathrm{Suz}$, $\mathrm{HS}$, $\mathrm{McL}$, $\mathrm{Co}_1$, $\mathrm{Co}_2$, $\mathrm{Co}_3$.

*Transpozisyonlar.* $S_n$'de iki transpozisyonun çarpımının mertebesi 1, 2 ya da 3'tür. Fischer, bu özelliği taşıyan bir involüsyon sınıfının başka hangi grupları ürettiğini sordu. Bu, $\mathrm{Fi}_{22}$'yi, $\mathrm{Fi}_{23}$'ü ve indeksi 2 olan $\mathrm{Fi}_{24}'$ alt grubu bulunan bir grubu verdi. Çarpımlar üzerine daha zayıf bir koşul onu $B$'ye, bebek Monster'a götürdü.

## Monster ve paryalar

1973'ün sonlarında Fischer ve Griess $M$ grubunu öngördü. *Monster* adını ona Conway verdi [@hiss2003]. Mertebesi şudur:
$$
808017424794512875886459904961710757005754368000000000 .
$$ {#eq:cfsg-monster}
Griess Ocak 1980'de, bilgisayarsız yapılmış bir kurulum duyurdu. Boyutu 196 884 olan bir uzay üzerinde bir çarpma tanımladı ve $M$ bunun otomorfizma grubudur [@griess1982; @solomon2001]. Uzayın değişmez bir vektörü vardır ve geriye kalan, derecesi $196\,883 = 47 \cdot 59 \cdot 71$ olan, aşikâr olmayan en küçük indirgenemez karakterdir. Bu sayı, X15'in bir konusu olan, modüler fonksiyonlarla bir bağlantıya götürdü.

@fig:cfsg-sporadic, 26 gruptan hangisinin öbürlerinden hangilerinin içinde bulunduğunu gösterir.

::: figure fig:cfsg-sporadic {fig=a15-cfsg-sporadic width=0.98}
26 sporadik grup. Bir gruptan aşağıya, onun alt gruplarından birinin bölüm grubu olan daha küçük bir gruba bir çizgi iner. Başka çizgilerden çıkarılabilen çizgiler çizilmemiştir. Altı paryanın kutularının kenarı kesiklidir. Renkler beş Mathieu grubunu, Leech kafesine ait yedi grubu, Monster'daki öbür sekiz grubu ve paryaları gösterir. Bağıntı ATLAS'tan alınmıştır.
:::

Griess, $M$'nin kendisiyle birlikte $M$'deki yirmi gruba *mutlu aile*, öbür altısına *paryalar* dedi [@griess1982]. Paryaların ikisi için, $M$'de olmadıklarını görmeye mertebe yeter.

::: example ex:cfsg-pariahs (Mertebelerinden iki parya)
Bir grup $M$'nin bir alt grubunun bölüm grubuysa mertebesi $|M|$'yi böler. 37 ve 43 asalları $|M|$'yi bölmez. Demek ki mertebesinde 37 ve 43 çarpanları bulunan $J_4$ ile mertebesinde 37 ve 67 çarpanları bulunan $\mathrm{Ly}$ paryadır. $J_1$, $J_3$, $\mathrm{Ru}$ ve $\mathrm{O'N}$'nin mertebeleri $|M|$'yi böler. Bu dördü için ispat, $M$'nin alt grupları hakkında daha çok bilgi gerektirir.
:::

Paryalar öbür gruplardan ayrı değildir. Resim $M_{24}$'ü $J_4$'ün, $\mathrm{McL}$'yi $\mathrm{Ly}$'nin altında gösterir. Yalnızca $M$'nin içinde değildirler.

::: check chk:cfsg-sporadic
1. Hangi sporadik grupların mertebesi 37'ye bölünür?
2. $J_1$'in, $M_{24}$'ün bir alt grubunun bölüm grubu olmadığını mertebelerle gösterin.
3. $\mathrm{HS}$'nin mertebesi $|M|$'yi böler. Bu, $\mathrm{HS}$'nin $M$'nin bir alt grubunun bölüm grubu olduğunu gösterir mi?
:::

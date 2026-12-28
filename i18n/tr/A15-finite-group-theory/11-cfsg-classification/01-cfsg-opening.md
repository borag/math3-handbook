---
title: Hiçbir yere uymayan beş mertebe
source: content/A15-finite-group-theory/11-cfsg-classification/01-cfsg-opening.md
source_hash: "973385a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi sayılar değişmeli olmayan bir basit grubun mertebesidir? Bu kısımda iki listeyi karşılaştırıyoruz. Birincisi, nasıl kurulacağını bildiğimiz grupları içerir. İkincisi bütün grupları içerir.

## Bildiğimiz gruplar

$n \ge 5$ olan $A_n$ gruplarını biliyoruz ve @thm:liet-table, matris gruplarının ve onların akrabalarının mertebeleri için formülleri içerir. Demek ki bir sınırın altındaki bütün mertebeleri listeleyebiliriz. 1 000 000 için sonuç kısadır.

| gruplar | 1 000 000'dan küçük olanlar | sayı |
| --- | --- | --- |
| $A_n$ | $n = 5, 6, 7, 8, 9$ | 5 |
| $\mathrm{PSL}_2(q)$ | $q \ne 9$ ve $7 \le q \le 125$ olan 37 asal kuvvet | 37 |
| $\mathrm{PSL}_3(q)$ | $q = 3, 4, 5$ | 3 |
| $\mathrm{PSU}_3(q)$ | $q = 3, 4, 5$ | 3 |
| $\mathrm{PSp}_4(q)$ | $q = 3, 4$ | 2 |
| $\mathrm{Sz}(q)$ | $q = 8$ | 1 |

Bu, 51 grup verir. $\mathrm{PSL}_2(4)$, $\mathrm{PSL}_2(5)$, $\mathrm{PSL}_2(9)$ ve $\mathrm{PSL}_3(2)$ gruplarını dışarıda bıraktık, çünkü bunlar tabloda zaten bulunan gruplara izomorftur. 51 grubun ikisinin mertebesi aynıdır. $A_8$ ve $\mathrm{PSL}_3(4)$ gruplarının ikisinin de 20 160 elemanı vardır ve @prop:pslq-20160 gereğince bunlar izomorf değildir.

## Geriye kalan gruplar

Mertebesi 1 000 000'dan küçük olan, değişmeli olmayan beş basit grup daha vardır.

| mertebe | çarpanlar | ad | bulan |
| --- | --- | --- | --- |
| 7920 | $2^4 \cdot 3^2 \cdot 5 \cdot 11$ | $M_{11}$ | Mathieu, 1861 |
| 95 040 | $2^6 \cdot 3^3 \cdot 5 \cdot 11$ | $M_{12}$ | Mathieu, 1861 |
| 175 560 | $2^3 \cdot 3 \cdot 5 \cdot 7 \cdot 11 \cdot 19$ | $J_1$ | Janko, 1965 |
| 443 520 | $2^7 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11$ | $M_{22}$ | Mathieu, 1861 |
| 604 800 | $2^7 \cdot 3^3 \cdot 5^2 \cdot 7$ | $J_2$ | Janko, 1968 |

Yıllar [@hiss2003] içindeki tablodandır. İkinci grup eski bir dosttur. Kısım 1.1'deki on iki kartın iki karıştırması, mertebesi 95 040 olan bir grup üretir ve Kısım 11.3 bunun $M_{12}$ olduğunu gösterir.

7920 gibi bir sayı sonsuz ailelerden birinde saklanıyor olabilir mi? Her ailenin sonsuz sayıda üyesi vardır, ama mertebenin kendisi bunların neredeyse hepsini dışlar.

::: example ex:cfsg-7920 (Hiçbir ailede mertebesi 7920 olan bir grup yoktur)
Alterne grupların mertebeleri 60, 360, 2520, 20 160 ve daha büyük sayılardır, dolayısıyla 7920 bunların arasında değildir. Şimdi @thm:liet-table tablosuna bakın. Oradaki her mertebe, $q^N$ ile $q^d \pm 1$ çarpanlarının ve bazen $q^8 + q^4 + 1$'in çarpımının bir $c$ sayısına bölümüdür. $q$, $p$ asalının bir kuvvetiyse $p$ bu çarpanların hiçbirini bölmez ve $c$'yi de bölmez. Demek ki $q^N$, mertebeyi bölen en büyük $p$ kuvvetidir.

$7920 = 2^4 \cdot 3^2 \cdot 5 \cdot 11$ için bu, $q^N = 16, 9, 5$ ya da $11$ bırakır. Demek ki $N \le 4$'tür. Tabloya göre $N \le 4$ olan tipler şunlardır: $N = 1$ ile $A_1$, $N = 2$ ile ${}^2B_2$, $N = 3$ ile $A_2$, ${}^2A_2$ ve ${}^2G_2$ tipleri ve $N = 4$ ile $C_2$.

- $N = 1$ için gruplar, $q = 16, 9, 5, 11$ olan $\mathrm{PSL}_2(q)$'lardır. Mertebeleri 4080, 360, 60 ve 660'tır.
- $N = 2$ için $\mathrm{Sz}(4)$ ya da $\mathrm{Sz}(3)$ gerekirdi. Ama bu tipte $q$, 2'nin üssü tek sayı olan bir kuvvetidir.
- $N = 3$ için hiçbir kuvvet uymaz, çünkü 16, 9, 5 ve 11 küp değildir.
- $N = 4$ için grup, mertebesi 720 olan $\mathrm{PSp}_4(2)$'dir. Bu grup basit değildir.

Teoremdeki istisnaların basit komütatör alt gruplarının mertebeleri 360, 6048, 504 ve 17 971 200'dür. Demek ki 7920, bir ailedeki hiçbir grubun mertebesi değildir.
:::

Kısım 11.9'daki program aynısını beş mertebenin hepsi için yapar ve bir ailede hiçbir grup bulmaz.

## İkinci liste tam mı?

Öbür yön çok daha zordur. 56 grup olduğunu söylemek için hiçbir basit grubun eksik olmadığını bilmeliyiz. Küçük mertebeler için bu, Sylow teoremleriyle ve Kısım 4.7'dekiler gibi sayımlarla yapılabilir. Hölder 1892'de 200'e kadar olan mertebeleri ele aldı. Cole 660'a, Miller ve Ling ise 1900'de 2001'e ulaştı [@solomon2001]. Marshall Hall, daha çok teoriyle ve bir bilgisayarla, bir milyona kadar olan aralığı taradı. Raporu 1972'de yayımlandı [@hall1972].

Bütün mertebeler için birden böyle bir arama umutsuzdur. Test edilecek son bir sayı yoktur. Umulabilecek olan, şunu söyleyen bir teoremdir: *aileler ve bunların dışında sonlu sayıda grup, başka hiçbir şey yok*. Bu teorem vardır. 56 sayımız onu kullanır ve mertebeleri yayımlanmış bir listeyle karşılaştırdık [@oeisa001034].

::: check chk:cfsg-opening
1. 51 grubun tablosu neden $\mathrm{PSL}_2(127)$'yi içermez?
2. 175 560'ın bir ailedeki bir grubun mertebesi olmadığını gösterin.
3. Bütün basit grupların mertebeye göre sıralı listesinde 7920'nin iki komşusunun mertebeleri 7800 ve 9828'dir. 7920 hangi iki grubun arasında durur? İki grubu da $\mathrm{PSL}_2(q)$ olarak adlandırın.
:::

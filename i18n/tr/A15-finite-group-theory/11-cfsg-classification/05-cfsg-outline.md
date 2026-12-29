---
title: İspatın ana hatları
source: content/A15-finite-group-theory/11-cfsg-classification/05-cfsg-outline.md
source_hash: "048f1277"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

*Bu kısımda hiçbir şey ispatlanmaz.* Bu bir rapordur ve 28 Aralık 2026'da doğruydu. Ana kaynak Solomon'ın bir makalesidir [@solomon2001]. 2001'den sonraki yıllar için kitap kataloglarını ve aşağıda adını verdiğimiz çalışmaları kullandık. Projenin üyelerinin daha uzun raporları vardır [@gorenstein1983; @aschbacherlyonssmith2011; @solomon2018].

$G$, @thm:cfsg-classification için mertebesi en küçük olan bir karşı örnek olsun. Demek ki $G$, listede olmayan ve değişmeli olmayan bir basit gruptur ve bütün has alt grupları Kısım 11.2'deki anlamda bilinendir. İspat, $G$'nin *2-yerel alt gruplarına*, yani aşikâr olmayan 2-alt gruplarının normalleyenlerine (Kısım 5.4) bakar. Bunlardan $G$'nin listedeki bir grup olduğunu tanır ve bu bir çelişkidir.

## Üç ayrım

*Mertebe tek sayı ya da çift sayı.* $|G|$ tek sayı ise 1963 tarihli tek mertebeli gruplar teoremi gereğince $G$ çözülebilirdir (Kısım 6.8) ve bu bir çelişkidir. Demek ki $G$ involüsyon içerir. Bilinen her ispat bu teoremle başlar.

*Küçük ya da büyük 2-rank.* $G$'nin *2-rankı*, $G$'nin $(\mathbb{Z}/2)^r$'ye izomorf bir alt grubu olacak biçimdeki en büyük $r$'dir. 2-rank 1 ise bir Sylow 2-alt grubu devirlidir ya da genelleştirilmiş kuaterniyon grubudur (@thm:pgrp-unique-subgroup). Değişmeli olmayan bir basit grup için ikisi de olanaklı değildir (@cor:tnsf-smallest-prime ve Kısım 6.8). 2-rankı 2 olan gruplar 1969'a kadar sınıflandırıldı ve ana makaleler 1970 ve 1973'te basıldı. Bunlar belirli $\mathrm{PSL}_2(q)$, $\mathrm{PSL}_3(q)$ ve $\mathrm{PSU}_3(q)$ grupları ile $A_7$ ve $M_{11}$ gruplarıdır. Bu durum ayrıdır, çünkü ana araçlar birbiriyle değişmeli olan daha çok involüsyon gerektirir.

*İki tür merkezleyen.* 2-rankı büyük olan gruplar için bir ayrım daha vardır. Bir $H$ grubu için $O_{2'}(H)$, mertebesi tek sayı olan en büyük normal alt grubu olsun. Kısım 7.5'ten, $H$'nin bir bileşeninin altnormal ve kuazi basit bir alt grup olduğunu ve $F^*(H)$'yi Fitting alt grubu ile bileşenlerin ürettiğini hatırlayın.

::: definition def:cfsg-types (Bileşen tipi ve karakteristik 2 tipi) {lean="none: not in Mathlib"}
$G$, mertebesi çift sayı olan sonlu bir grup olsun.

1. $C_G(z)/O_{2'}(C_G(z))$'nin bir bileşeni olacak biçimde bir $z$ involüsyonu varsa $G$'ye **bileşen tipli grup** (group of component type) denir.
2. $G$'nin her $H$ 2-yerel alt grubu için $F^*(H)$ bir 2-grubu ise $G$'ye **karakteristik 2 tipli grup** (group of characteristic 2 type) denir.
:::

::: example ex:cfsg-types (Her tipten bir grup)
$G = A_5$ olsun. Aşikâr olmayan her 2-alt grubun mertebesi 2 ya da 4'tür. Normalleyeni $V_4$ ya da $A_4$'tür ve $F^*(A_4) = V_4$'tür. Demek ki $A_5$, karakteristik 2 tipli bir gruptur.

$n \ge 9$ olmak üzere $G = A_n$ ve $z = (1\ 2)(3\ 4)$ olsun. $z$ ile değişmeli olan bir eleman $\{1, 2, 3, 4\}$ kümesini kendisine götürür. Demek ki $C_G(z)$'nin, $5, \dots, n$ harfleri üzerinde bir $A_{n-4}$ normal alt grubu vardır. $n - 4 \ge 5$ olduğundan bu basittir. $O_{2'}(C_G(z))$'ye göre bölüm grubundaki görüntüsü bir bileşendir. Demek ki $A_n$ bileşen tipli bir gruptur.
:::

Genel olarak, eleman sayısı tek sayı olan bir cisim üzerindeki Lie tipi grupların çoğu bileşen tiplidir. Karakteristiği 2 olan bir cisim üzerindekiler, Borel ve Tits'in bir teoremi gereğince karakteristik 2 tiplidir [@solomon2001]. Ayrım, bilinmeyen bir grubun hangi asala ait olduğunu içeriden bulmanın bir yoludur.

@fig:cfsg-outline bu ayrımları ve ikinci yarının parçalarını gösterir.

::: figure fig:cfsg-outline {fig=a15-cfsg-outline width=0.98}
Birinci ispatın, mertebesi en küçük olan bir $G$ karşı örneği için durumlara ayrılışı. Sağdaki her kutu, bir çelişkiyle biten bir durumdur; kutuda adlar ve ana çalışmanın basıldığı yıl yazar. $e(G)$ sayısı metinde açıklanır.
:::

## Birinci ispat

*Bileşen tipi.* Aschbacher 1975'te bileşen teoremini yayımladı. Teorem, az sayıda istisna dışında, merkezleyeninde geri kalanı denetleyen büyük bir $K$ bileşeni bulunan bir involüsyon olduğunu söyler. $K$ bilinen bir grup olduğundan bütün $K$'lerin listesinden geçilebilir ve her biri için $G$ grubu bulunabilir. Bunun için $O_{2'}(C_G(z))$ alt gruplarının zarar vermemesi gerekiyordu. Bunu 1979'a kadar birkaç yazar ispatladı. Bu yarı üzerindeki çalışma 1981 dolaylarında bitti [@solomon2001].

*Karakteristik 2 tipi.* Burada involüsyonların merkezleyenleri az şey söyler ve mertebesi, tek sayı olan bir $p$ asalı olan elemanlar kullanılır. $e(G)$, $G$'nin en az bir 2-yerel alt grubunun, tek sayı olan en az bir $p$ asalı için $(\mathbb{Z}/p)^r$ içerdiği en büyük $r$ olsun.

::: definition def:cfsg-quasithin (Kuazi ince grup) {lean="none: not in Mathlib"}
Karakteristik 2 tipli olan ve $e(G) \le 2$ koşulunu sağlayan sonlu bir $G$ grubuna **kuazi ince grup** (quasithin group) denir.
:::

$G$, $2^a$ elemanlı bir cisim üzerinde Lie tipi bir grupsa $e(G)$ matrislerin büyüklüğüyle birlikte büyür. Demek ki kuazi ince gruplar küçük matris gruplarıdır. $e(G) \ge 4$ durumu, Gorenstein ve Lyons'ın 1983'te basılan bir cildindedir. Aschbacher $e(G) = 3$ durumunu 1981 ve 1983 tarihli iki makalede ele aldı. Her seferinde birkaç konfigürasyon kaldı ve bunları başka makaleler tamamladı [@solomon2001].

*Kuazi ince gruplar.* Mason bu durum üzerinde çalıştı ve yaklaşık 800 sayfalık bir daktilo metni yazdı. Gorenstein 1981'de ispatın tamamlandığını ilan etti. 1983'ün sonuna kadar öbür bütün makaleler basıldı. Daktilo metni hiçbir zaman yayımlanmadı ve Aschbacher 1989 dolaylarında onun eksik olduğunu fark etti. Bu, uzun yıllar boyunca ispatta gerçek bir boşluktu. Aschbacher ve Smith 1996'da yeniden başladı. İki ciltleri 2004'te yayımlandı [@aschbachersmith2004] ve aynı yıl Aschbacher sınıflandırmanın durumu üzerine bir rapor yazdı [@aschbacher2004]. Oradaki tanım bizimkinden biraz daha geniştir.

Daha küçük bir eksik sonradan bulundu. $M_{12}$ ya da $M_{22}$ ile ilgili bir bileşenin bir durumu tam olarak ele alınmamıştı. Harada ve Solomon bunu 2008'de kapattı [@haradasolomon2008].

*Birinci ispatın durumu.* Onu içeren tek bir metin yoktur. Gorenstein'ın kaba sayımına göre yaklaşık 15 000 dergi sayfası tutar [@solomon2001]. Bu raporun yazıldığı günde açık kalmış bir boşluk bilmiyoruz. Bu uzunlukta bir ispatta kuşkusuz yerel hatalar vardır. Bildiklerimiz düzeltilmiştir. Buna dayanmak istemeyen bir okur “sınıflandırma gereğince” sözcüklerini arayabilir. Bunları ifadeye ya da ispata yazıyoruz.

@fig:cfsg-timeline bu bölümün ana tarihlerini içerir. Resimde iki aile topluluğu vardır: Dickson'ın 1901 tarihli kitabındakiler [@dickson1901] ve Chevalley'nin 1955 tarihli makalesindekiler [@chevalley1955c]. 1972 programı, Gorenstein'ın Chicago'daki bir konferansta duyurduğu 16 adımlık bir plandır [@solomon2001].

::: figure fig:cfsg-timeline {fig=a15-cfsg-timeline width=0.98}
1861'den 2023'e kadar tarihler. Doğrunun üstünde: bulunan basit gruplar. Doğrunun altında: ispatın adımları. Ölçek, tarihlerin çoğunun bulunduğu 1950 sonrasında genişletilmiştir.
:::

## İkinci ispat

Gorenstein ve Lyons 1981 dolaylarında yeni bir ispat yazmaya başladı, Solomon 1982'de onlara katıldı. Bu ispat, en küçük karşı örnek üzerine varsayımı baştan başlayarak kullanır. Yaklaşık 5000 sayfalık tek bir ciltler dizisinde olması planlanmıştır [@solomon2001]. Dizi, dışarıdan bazı teoremleri varsayar: tek mertebeli gruplar teoremi, Aschbacher ve Smith'in kuazi ince gruplar üzerine ciltleri ve sporadik gruplar hakkındaki temel olgular. Dizi 1994'te başladı [@gorenstein1994].

| Numara | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Yıl | 1994 | 1996 | 1998 | 1999 | 2002 | 2005 | 2018 | 2018 | 2021 | 2023 |

Yazarlar Gorenstein, Lyons ve Solomon'dır, Numara 9'dan başlayarak Capdeboscq da vardır. Numara 10, 28 Aralık 2026'da kataloglarda bulduğumuz sonuncusudur [@gorenstein2018; @capdeboscq2023]. Dizi tamamlanmamıştır, dolayısıyla ikinci ispat bitmemiştir.

## Başka yollar

*Füzyon sistemleri.* 2-yerel alt gruplar hakkındaki birçok argüman yalnızca bir Sylow 2-alt grubunun füzyon sistemini kullanır (Kısım 5.8). Aschbacher, önce 2 asalı için bileşen tipli basit füzyon sistemlerini sınıflandırmayı ve gruplara sonra dönmeyi önerdi. Bir füzyon sisteminde $O_{2'}(C_G(z))$ alt grupları yoktur, dolayısıyla birinci ispatın en zor parçalarından biri ortadan kalkar [@aschbacher2011].

*Karakteristiği $p$ tipli gruplar.* Meierfrankenfeld, Stellmacher, Stroth ve başkaları, içeriden bakıldığında karakteristik $p$'deki Lie tipi gruplara benzeyen grupları inceler. Aynı Sylow $p$-alt grubunu içeren bir $p$-yerel alt gruplar ikilisiyle çalışırlar. Bu, karakteristik 2 tipi üzerine olan parçanın yerini alabilir [@solomon2001].

*Biçimsel ispatlar.* Tek mertebeli gruplar teoremini 2012'de Coq ispat asistanı kontrol etti [@gonthier2013]. Sınıflandırmanın tamamı için bir iddia vardır. Ekim 2026'da Axiom şirketi, bilgisayar programlarının yazdığı, Lean 4 için bir ispatı kamuya açtı. Bu ispat çoğunlukla birinci ispatı izler [@axiom2026]. Yazarlara göre ispat tamdır ve yalnızca Lean'in alışılmış aksiyomlarını kullanır. Ayrıca basılı bir ispatta yanlış bir adım bildirir ve onun için yeni bir argüman verirler. Betimlemesini ve son ifadesini okuduk, onu çalıştırmadık. Bu raporun yazıldığı günde bağımsız bir kontrolünü bulmadık.

::: check chk:cfsg-outline
1. $G$, 2-rankı en az 3 olan ve hiçbir involüsyonunun $C_G(z)$ merkezleyeninin $O_{2'}(C_G(z))$ modülünde bir bileşeni olmayan bir basit grup olsun. Onu ispatın hangi yarısı ele alır?
2. $A_{10}$, karakteristik 2 tipli bir grup mudur? $z = (1\ 2)(3\ 4)$ olmak üzere $N_G(\langle z \rangle)$ 2-yerel alt grubuna bakın.
3. İkinci ispatın kendi dizisinin dışından aldığı bir sonucun adını verin.
:::

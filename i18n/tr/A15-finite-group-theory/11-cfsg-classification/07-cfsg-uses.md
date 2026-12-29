---
title: Kullanımlar
source: content/A15-finite-group-theory/11-cfsg-classification/07-cfsg-uses.md
source_hash: "5a6a0b11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İçeriği bir liste olan bir teorem çoğunlukla üç adımda kullanılır. Önce bütün sonlu gruplar üzerine bir soru, basit gruplar üzerine bir soruya indirgenir. Sonra listeden geçilir ve soru her aile için cevaplanır. Son olarak 26 sporadik grup, örneğin karakter tablolarıyla ele alınır. Birinci adım olağan grup teorisidir. İkincisi sınıflandırmayı gerektirir, çünkü o olmadan listenin tam olduğunu kimse bilmez.

*Bu kısımda yalnızca ifade edildiği belirtilen her teorem sınıflandırmaya dayanır.* Bunların hiçbiri burada ispatlanmaz.

## İki eleman yeter

::: theorem thm:cfsg-simple-generated (İki üreteç) {lean="none: stated without proof, it needs the classification"}
Sınıflandırma gereğince her sonlu basit grubu, elemanlarından ikisi üretir.
:::

*Bu burada ispatlanmaz.* $\mathbb{Z}/p$ için bir eleman yeter, $A_n$ için ise iki permütasyon yazmak kolaydır. Steinberg 1962'de her basit Lie tipi grup için iki üreteç verdi [@steinberg1962]. Aschbacher ve Guralnick 1984'te sporadik grupları ele aldı [@aschbacherguralnick1984]. Sınıflandırmayla birlikte bu, bütün durumları kapsar.

Teorem yalnızca basit gruplar hakkında bir olgu gibi görünür. Ama çözülebilirlik için her sonlu grupta işleyen bir test verir.

::: theorem thm:cfsg-two-generated (Çözülebilirlik ikililerde görülür) {lean="none: rests on a theorem that Mathlib does not have"}
@thm:cfsg-simple-generated teoremini varsayın. Sonlu bir $G$ grubu ancak ve ancak bütün $x, y \in G$ için $\langle x, y \rangle$ çözülebilirse çözülebilirdir.
:::

::: proof
Plan, bütün ikilileri çözülebilir alt gruplar üreten, çözülebilir olmayan ve mertebesi en küçük olan bir grup almaktır. Basit olduğunu gösteririz. O zaman iki eleman onun tamamını üretir ve bu bir çelişkidir.

*Bir yön.* $G$ çözülebilirse $G$'nin her alt grubu @thm:solv-closure teoreminin 1. maddesi gereğince çözülebilirdir.

*Öbür yön.* Bir grubun herhangi iki elemanı çözülebilir bir alt grup üretiyorsa bu grubun (P) özelliği olduğunu söyleyelim. (P) özelliği olan ve çözülebilir olmayan sonlu bir grup olduğunu varsayın. $G$, böyle bir grubun mertebesi en küçük olanı olsun. Aşikâr grup çözülebilirdir, dolayısıyla $G \ne 1$'dir.

*$G$ grubu basittir.* $N$'nin $1 \ne N \ne G$ olan bir normal alt grup olduğunu varsayın. $N$'nin iki elemanı $G$'nin de iki elemanıdır, dolayısıyla $N$'nin (P) özelliği vardır. $|N| < |G|$ olduğundan $N$ grubu çözülebilirdir. Şimdi $G/N$'nin iki elemanını, $xN$ ve $yN$'yi alın. Bunlar $\langle x, y \rangle$'nin $G/N$'deki görüntüsünü üretir. Bu görüntü, çözülebilir $\langle x, y \rangle$ grubunun bir bölüm grubuna izomorftur, dolayısıyla @thm:solv-closure teoreminin 2. maddesi gereğince çözülebilirdir. Demek ki $G/N$'nin (P) özelliği vardır. $|G/N| < |G|$ olduğundan $G/N$ grubu çözülebilirdir. Aynı teoremin 3. maddesi gereğince $G$ çözülebilirdir. Bu, $G$'nin seçimiyle çelişir.

*Sonuç.* @thm:cfsg-simple-generated gereğince $G = \langle x, y \rangle$ olan $x, y \in G$ vardır. (P) gereğince bu grup çözülebilirdir; bu bir çelişkidir.
:::

Burada sınıflandırma bir ispatı kısaltır, ama gerekli değildir. Thompson teoremi 1968'de, yerel alt grupları çözülebilir olan basit gruplar üzerine uzun bir çalışmanın bir sonucu olarak elde etti [@thompson1968]. Flavell 1995'te hiçbir sınıflandırma teoremi gerektirmeyen doğrudan bir ispat buldu [@flavell1995]. Demek ki “sınıflandırmayla ispatlandı”, “yalnızca sınıflandırma sayesinde doğru” demek değildir. En yeni ispata bakmak gerekir.

## İndeksi asal kuvvet olan alt gruplar

::: theorem thm:cfsg-guralnick (Guralnick) {lean="none: stated without proof, it needs the classification"}
$G$, indeksi bir asalın kuvveti olan bir $H$ has alt grubu bulunan, değişmeli olmayan sonlu bir basit grup olsun. O zaman sınıflandırma gereğince şu durumlardan biri ortaya çıkar.

1. $n$ bir asalın kuvveti olmak üzere $G \cong A_n$ ve $H \cong A_{n-1}$'dir.
2. $G \cong \mathrm{PSL}_n(q)$'dur ve $H$, projektif uzayın bir noktasının ya da bir hiperdüzleminin sabitleyenidir. İndeks $(q^n - 1)/(q - 1)$'dir.
3. $G \cong \mathrm{PSL}_2(11)$ ve $H \cong A_5$'tir, indeks 11'dir.
4. $G \cong M_{11}$ ve $H \cong M_{10}$'dur, indeks 11'dir; ya da $G \cong M_{23}$ ve $H \cong M_{22}$'dir, indeks 23'tür.
5. $G \cong \mathrm{PSU}_4(2)$'dir ve $H$'nin indeksi 27'dir.
:::

*Bu burada ispatlanmaz*; bkz. [@guralnick1983]. $M_{10}$ grubu, $M_{11}$'de bir noktanın sabitleyenidir. Teoremde 2. maddedeki indeks bir asalın kuvvetidir. Bu, $n$ ve $q$ üzerinde güçlü bir koşuldur.

::: example ex:cfsg-prime-power-index ($\mathrm{PSL}_2(q)$ grupları)
$n = 2$ için indeks $q + 1$'dir ve $q$ ile $q + 1$'in ikisinin de asal kuvvet olması gerekir. İkisinden biri çift sayıdır, dolayısıyla biri 2'nin bir kuvvetidir. $4 \le q \le 100$ için 2'nin kuvvetlerinden geçeriz. $(q, q + 1)$ ikilileri $(4, 5)$, $(7, 8)$, $(8, 9)$, $(16, 17)$ ve $(31, 32)$'dir.

$q = 7$ için mertebesi 168 olan grubun, mertebesi 21 ve indeksi 8 olan bir alt grubu vardır. Aynı grup $\mathrm{PSL}_3(2)$'dir. Orada 2. madde, indeksi 7 olan nokta ve doğru sabitleyenlerini verir. Grubun, indeksi asal kuvvet olan başka has alt grubu yoktur.
:::

Böyle listeler bütün sonlu gruplar üzerine soruları cevaplar. Örneğin $M$, $G$'nin indeksi bir asalın kuvveti olan bir maksimal alt grubu olsun. O zaman $G$, $M$'nin yan kümeleri üzerinde ilkel bir grup olarak etki eder. Bu grup hemen hemen basitse teorem onun sokulunu birkaç aileyle sınırlar.

## Yüksek geçişli gruplar

2 kat geçişli bir grup afin tiptendir ya da hemen hemen basit tiptendir (@exr:onan-two-transitive). İkinci durumda sokul listededir ve onun, ikililer üzerinde geçişli olan bütün etkileri aranabilir. Birinci durumda sıfırdan farklı vektörler üzerinde geçişli olan doğrusal gruplar gerekir [@hering1985]. Böylece bütün 2 kat geçişli gruplar bilinmektedir [@cameron1981; @dixon1996, Bölüm 7]. Listenin yalnızca sonunu ifade ediyoruz.

::: theorem thm:cfsg-multiply (4 kat geçişli gruplar) {lean="none: stated without proof, it needs the classification"}
$G$, $n$ nokta üzerinde, $A_n$'yi içermeyen 4 kat geçişli bir permütasyon grubu olsun. O zaman sınıflandırma gereğince $G$, sırasıyla $n = 11$, $12$, $23$ ve $24$ olmak üzere $M_{11}$, $M_{12}$, $M_{23}$ ve $M_{24}$ gruplarından biridir.
:::

*Bu burada ispatlanmaz.* Bu dört gruptan yalnızca $M_{12}$ ve $M_{24}$ 5 kat geçişlidir ve hiçbiri 6 kat geçişli değildir. Demek ki 6 kat geçişli bir grup, Kısım 1.7'nin söylediği gibi, $A_n$'yi içerir. Bu son cümlenin sınıflandırmayı kullanmayan bir ispatını bilmiyoruz. Bu, permütasyonlar üzerine kısa bir cümledir, yine de Kısım 11.5'teki ispatın tamamına bağlıdır.

## Dış otomorfizmalar

Schreier sanısı, her sonlu $T$ basit grubu için $\operatorname{Out}(T)$'nin çözülebilir olduğunu söyler. Kısım 7.7 onu ifade etti ve @thm:onan-scott teoreminde o bir varsayımdır. İspat listeden geçer. $\mathbb{Z}/p$ için $\operatorname{Out}(T)$ grubu devirlidir. $n \ge 5$ olan $A_n$ için mertebesi 2, $n = 6$ için ise 4'tür. Sporadik gruplar için mertebesi 1 ya da 2'dir [@wilson2009]. Lie tipi grupların üç tür dış otomorfizması vardır: daha büyük bir grubun köşegen matrisleriyle eşleme, cismin otomorfizmaları ve diyagramın simetrileri. Her tür çözülebilir bir grup verir ve üçü birlikte de çözülebilir bir grup verir [@wilson2009]. $T = \mathrm{PSL}_3(4)$ için üç türün katkısı $3$, $2$ ve $2$'dir, dolayısıyla $|\operatorname{Out}(T)| = 12$'dir.

Her ailedeki hesap uzun değildir. Ama sanı bütün basit gruplardan söz eder, bu yüzden ispat listenin tamamını gerektirir.

@fig:cfsg-uses bu kısmın ve sonraki kısmın teoremlerini bir araya toplar.

::: figure fig:cfsg-uses {fig=a15-cfsg-uses width=0.98}
Sınıflandırmaya dayanan teoremler. Soldaki beş kutu bu kısmın ifadeleridir, sağdaki altı kutu Kısım 11.8'e aittir. Kesikli kenar, sınıflandırmayı kullanmayan basılı bir ispatını belirttiğimiz teoremi işaretler.
:::

## Nasıl anlaşılır

Bir makalede kullanım gizli olabilir. Alıntılanan tek bir lemmada durabilir. Şu işaretler yardımcı olur.

- İspat “sınıflandırma gereğince”, “CFSG gereğince” ya da “basit grupların gözden geçirilmesiyle” der.
- İspat 2 kat geçişli grupların listesini, basit grupların maksimal alt gruplarını ya da Schreier sanısını alıntılar.
- Teoremin, içinde sporadik gruplar bulunan kısa bir istisnalar listesi vardır.

Burnside'ın, mertebesi $p^aq^b$ olan gruplar üzerine teoremi ona dayanmaz. Tek mertebeli gruplar teoremi ve Bölüm 1-10'da tam ispatı bulunan bütün sonuçlar da dayanmaz.

::: check chk:cfsg-uses
1. Hangi asal kuvvetler $\mathrm{PSL}_2(8)$'in bir has alt grubunun indeksidir? @thm:cfsg-guralnick teoremini kullanın.
2. 30 nokta üzerindeki bir grup 4 kat geçişlidir. Hangi gruplar olabilir?
3. @thm:cfsg-two-generated teoreminin ispatındaki argüman, (P) özelliği olan ama sonlu olmayan bir grup için nerede geçerliliğini yitirirdi?
:::

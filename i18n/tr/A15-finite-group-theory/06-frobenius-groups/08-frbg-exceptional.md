---
title: "İstisnai karakterler ve mertebesi tek sayı olan gruplar"
source: content/A15-finite-group-theory/06-frobenius-groups/08-frbg-exceptional.md
source_hash: "abd44ec6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:frbg-frobenius-wielandt teoreminin ispatı, 1 elemanında 0 olan bir sınıf fonksiyonunu indükler ve sonuç üzerinde iyi bir denetim elde eder. Aynı düşünce başka alt gruplar için de işe yarar. Basit grupların incelenmesinde temel araçlardan biri olmuştur.

## Kayıpsız indükleme

::: definition def:frbg-ti (Aşikâr kesişimli alt grup) {lean="none: not in Mathlib as a definition"}
Bir $G$ grubunun bir $A$ alt grubu, $N_G(A)$'nın içinde olmayan bütün $g \in G$ için $A \cap gAg^{-1} = 1$ koşulunu sağlıyorsa ona **aşikâr kesişimli alt grup** (trivial intersection subgroup), kısaca TI alt grubu denir.
:::

Her normal alt grup bir TI alt grubudur, çünkü o zaman geriye hiçbir $g$ kalmaz. Mertebesi asal olan bir alt grup da bir TI alt grubudur. Bir $H$ Frobenius tümleyeni, $N_G(H) = H$ olan bir TI alt grubudur.

$A$, sonlu bir $G$ grubunun bir TI alt grubu olsun, $L = N_G(A)$ ve $A^\# = A \setminus \{1\}$ alalım. $L$'nin, $A^\#$ dışında 0 olan sınıf fonksiyonlarını ele alacağız. Sonraki teorem, $G$'ye indüklemenin bunların $A^\#$ üzerindeki değerlerini ve iç çarpımlarını değiştirmediğini söyler.

::: theorem thm:frbg-isometry (İzometri) {lean="none: induced characters are not in Mathlib in this form"}
$A$, sonlu bir $G$ grubunun aşikâr kesişimli bir alt grubu ve $L = N_G(A)$ olsun. $\alpha$ ve $\beta$, $L$'nin $A^\#$ dışında 0 olan sınıf fonksiyonları olsun.

1. $\operatorname{Ind}_L^G\alpha$, $A^\#$ üzerinde $\alpha$'ya eşittir. $G$'nin, $A^\#$'nin bir elemanıyla eşlenik olmayan her elemanında 0'dır.
2. $\langle \operatorname{Ind}_L^G\alpha, \operatorname{Ind}_L^G\beta \rangle_G = \langle \alpha, \beta \rangle_L$'dir.
:::

::: proof
*Madde 1.* @def:indr-induced-character gereğince $\operatorname{Ind}_L^G\alpha$'nın $g$'deki değeri, $x \in G$ ve $x^{-1}gx \in L$ olan bütün $\alpha(x^{-1}gx)$'lerin toplamının $|L|$'ye bölümüdür. Katkısı olanlar yalnızca $x^{-1}gx \in A^\#$ olan $x$'lerdir. $g$, $A^\#$'nin bir elemanıyla eşlenik değilse böylesi yoktur ve değer 0'dır. Şimdi $g \in A^\#$ ve $x^{-1}gx \in A^\#$ olsun. O zaman $g$, $A \cap xAx^{-1}$'in içindedir ve $g \ne 1$'dir. $A$ bir TI alt grubu olduğundan $x \in L$'dir. $\alpha$, $L$'nin bir sınıf fonksiyonu olduğundan $x \in L$ olan terimlerin hepsinin değeri $\alpha(g)$'dir. Bunlardan $|L|$ tane vardır, dolayısıyla değer $\alpha(g)$'dir.

*Madde 2.* @thm:indr-frobenius-reciprocity gereğince sol taraf $\langle \alpha, \operatorname{Res}_L^G\operatorname{Ind}_L^G\beta \rangle_L$'dir. Bu iç çarpımda yalnızca $A^\#$'nin elemanlarının katkısı vardır, çünkü $\alpha$ başka yerde 0'dır. $A^\#$ üzerinde Madde 1 gereğince $\operatorname{Ind}_L^G\beta = \beta$'dır. Demek ki iç çarpım $\langle \alpha, \beta \rangle_L$'dir.
:::

$A^\#$ dışında 0 olan sınıf fonksiyonlarını nasıl elde ederiz? $L$'nin, $A^\#$ dışında eşit olan iki indirgenemez karakterini alın. Farklarının bu özelliği vardır. Normu 2'dir, yani kendisiyle iç çarpımı 2'dir.

::: proposition prop:frbg-exceptional (İstisnai karakterler) {lean="none: not in Mathlib"}
$A$, sonlu bir $G$ grubunun bir TI alt grubu ve $L = N_G(A)$ olsun. $n \ge 2$ olmak üzere $\chi_1, \dots, \chi_n$, $L$'nin $A^\#$ dışında birbirine eşit olan farklı indirgenemez karakterleri olsun. O zaman $G$'nin farklı $\Theta_1, \dots, \Theta_n$ indirgenemez karakterleri ve bir $\varepsilon \in \{1, -1\}$ işareti vardır ve şu geçerlidir:
$$
\operatorname{Ind}_L^G(\chi_i - \chi_j) = \varepsilon(\Theta_i - \Theta_j) \quad \text{bütün indisler için: } i, j .
$$
Bütün $\Theta_i$'lerin derecesi aynıdır ve bunlar, $G$'nin $A^\#$'nin bir elemanıyla eşlenik olmayan her elemanında birbirine eşittir. $a \in A^\#$ için $\Theta_i(a) - \varepsilon\chi_i(a)$ sayısı bütün $i$'ler için aynıdır.
:::

$G$'nin $\Theta_1, \dots, \Theta_n$ karakterlerine, $\chi_1, \dots, \chi_n$'ye ait **istisnai karakterler** (exceptional characters) denir.

::: proof
$i \ge 2$ için $\delta_i = \operatorname{Ind}_L^G(\chi_1 - \chi_i)$ alın. Bu, karakterlerin bir farkıdır, dolayısıyla $G$'nin indirgenemez karakterlerinin tam sayı katsayılı bir toplamıdır. @thm:frbg-isometry gereğince $\langle \delta_i, \delta_i \rangle = 2$ ve $i \ne j$ için $\langle \delta_i, \delta_j \rangle = 1$'dir. Demek ki $\delta_i$, katsayıları 1 ya da $-1$ olan farklı iki indirgenemez karakterin toplamıdır. Ayrıca teoremin 1. maddesi gereğince $\delta_i(1) = 0$'dır. Dereceler pozitiftir, dolayısıyla katsayılardan biri 1, öteki $-1$'dir.

*$n = 2$ durumu.* $\varepsilon = 1$ ile $\delta_2 = \Theta_1 - \Theta_2$ yazın.

*$n \ge 3$ durumu.* $\delta_2$ de $\delta_3$ de $\Phi - \Phi'$ biçimindedir. $\langle \delta_2, \delta_3 \rangle = 1$ olduğundan tam olarak bir ortak indirgenemez karakterleri vardır ve onun katsayısı ikisinde de aynı $\varepsilon$'dur. Ona $\Theta_1$ deyin. O zaman $\Theta_2 \ne \Theta_3$ olmak üzere $\delta_2 = \varepsilon(\Theta_1 - \Theta_2)$ ve $\delta_3 = \varepsilon(\Theta_1 - \Theta_3)$'tür. $i \ge 4$ olsun. $\Theta_1$, $\delta_i$'de geçmeseydi $\langle \delta_i, \delta_2 \rangle = \langle \delta_i, \delta_3 \rangle = 1$ olduğundan $\Theta_2$ de $\Theta_3$ de $-\varepsilon$ katsayısıyla geçerdi. Ama $\delta_i$'nin iki katsayısının işaretleri farklıdır. Demek ki $\Theta_1$, $\delta_i$'de geçer. Katsayısı $\varepsilon$'dur, çünkü değilse $\langle \delta_i, \delta_2 \rangle \le 0$ olurdu. Böylece $\delta_i = \varepsilon(\Theta_1 - \Theta_i)$'dir. $i \ne j$ için $\langle \delta_i, \delta_j \rangle = 1$ olduğundan $\Theta_i$'ler farklıdır.

$\delta_1 = 0$ olmak üzere, bütün $i, j$'ler için $\operatorname{Ind}_L^G(\chi_i - \chi_j) = \delta_j - \delta_i = \varepsilon(\Theta_i - \Theta_j)$'dir. Son iki ifade @thm:frbg-isometry teoreminin 1. maddesinden çıkar. Örneğin $A^\#$ üzerinde $\varepsilon(\Theta_i - \Theta_j) = \chi_i - \chi_j$'dir.
:::

::: example ex:frbg-isometry-a5 (A5'te bir Sylow 5-alt grubunun normalleyeni)
$G = A_5$ ve $r = (1\ 2\ 3\ 4\ 5)$ ile $A = \langle r \rangle$ olsun. $A$'nın mertebesi asaldır, dolayısıyla $A$ bir TI alt grubudur. $L$ normalleyeni, mertebesi 10 olan bir $D_5$ dihedral grubudur. Bu grubun derecesi 1 olan iki karakteri vardır: $1_L$ ve yansımalarda $-1$ olan $\lambda$ işareti. Derecesi 2 olan iki indirgenemez karakteri, $\chi_1, \chi_2$, vardır. Bunlar yansımalarda 0'dır. $\varphi = (1 + \sqrt5)/2$ alın. O zaman şu olur:
$$
\chi_1(r) = \varphi - 1, \quad \chi_1(r^2) = -\varphi, \quad \chi_2(r) = -\varphi, \quad \chi_2(r^2) = \varphi - 1 .
$$

@fig:frbg-isometry, $L$'nin iki sınıf fonksiyonunu ve indüklemenin bunlardan ne elde ettiğini gösterir.

*Birinci sınıf fonksiyonu.* $\alpha = \chi_1 - \chi_2$ olsun. $r^{\pm 1}$'de $\sqrt5$, $r^{\pm 2}$'de $-\sqrt5$, başka yerde 0'dır. Demek ki $\operatorname{Ind}_L^G\alpha$, $r$'nin sınıfında $\sqrt5$, $r^2$'nin sınıfında $-\sqrt5$, öteki sınıflarda 0'dır. @thm:ctab-a5 teoreminin tablosunda derecesi 3 olan iki karakter vardır. $\Theta_1$, $\Theta_1(r) = \varphi$ olanı, $\Theta_2$ ise $\Theta_2(r) = 1 - \varphi$ olanı olsun. O zaman $\operatorname{Ind}_L^G\alpha = \Theta_1 - \Theta_2$'dir. Bunlar, $\varepsilon = 1$ olmak üzere istisnai karakterlerdir. Üstelik önermenin söylediği gibi $\Theta_1(r) - \chi_1(r) = 1 = \Theta_2(r) - \chi_2(r)$'dir.

*İkinci sınıf fonksiyonu.* $\beta = 1_L + \lambda - \chi_1$ olsun. 1'de değeri $1 + 1 - 2 = 0$, yansımalarda $1 - 1 - 0 = 0$'dır. $r^{\pm 1}$ ve $r^{\pm 2}$'deki değerleri $3 - \varphi$ ve $2 + \varphi$'dir. $\beta$'nın normu 3'tür, dolayısıyla $\operatorname{Ind}_L^G\beta$, işaretli üç indirgenemez karakterin toplamıdır. Karakter tablosundan, $\chi_4$'ün derecesi 4 olmak üzere $\operatorname{Ind}_L^G\beta = 1_G + \Theta_2 - \chi_4$ bulunur. 1'deki değeri $1 + 3 - 4 = 0$'dır.
:::

::: figure fig:frbg-isometry {fig=a15-frbg-isometry width=0.95}
$D_5$'in $\alpha$ ve $\beta$ sınıf fonksiyonları (solda) ve $A_5$'in bunlardan indüklenen sınıf fonksiyonları (sağda). Çubuklar eşlenik sınıflarındaki değerleri gösterir, alttaki sayılar sınıfların büyüklüklerini verir. 1'den farklı dönmelerin iki sınıfındaki değerler değişmez. Öteki bütün değerler 0'dır.
:::

Örnek, yöntemin bilinmeyen bir grup için nasıl çalıştığını gösterir. Yalnızca $L$'yi bildiğimizi varsayın. O zaman indüklenmiş fonksiyonların iç çarpımlarını biliriz. Bu, $G$'nin bunlarda geçen indirgenemez karakterleri ve bunların işaretleri için az sayıda olanak bırakır. $G$'yi bilmediğimiz halde her olanak dereceler arasında denklemler verir. @exr:frbg-self-centralizing alıştırmasında bunları, mertebesi 10 olan böyle bir $L$ alt grubu bulunan basit gruplar için bulacaksınız.

## Üç teorem

İstisnai karakterlerin kullanıldığı üç teoremi ifade ediyoruz. Onları burada ispatlamıyoruz ve bu bölümdeki hiçbir ispat onlara dayanmaz.

*Merkezleyenleri değişmeli olan gruplar.* Suzuki 1957'de, her $x \ne 1$ için $C_G(x)$'in değişmeli olduğu, değişmeli olmayan sonlu bir basit grubun mertebesinin çift sayı olduğunu ispatladı [@suzuki1957].

*Kuaterniyon Sylow alt grupları.* Brauer ve Suzuki 1959'da, bir Sylow 2-alt grubu genelleştirilmiş kuaterniyon grubu olan sonlu bir grubun basit olmadığını ispatladı [@brauersuzuki1959]. Daha kesin olarak, $K$ onun mertebesi tek sayı olan en büyük normal alt grubu olsun. O zaman $G/K$'nin merkezinin mertebesi 2'dir.

*Mertebesi tek sayı olan gruplar.* Feit ve Thompson'ın **tek mertebeli gruplar teoremi** (odd order theorem), mertebesi tek sayı olan her sonlu grubun çözülebilir olduğunu söyler [@feitthompson1963]. Makale 255 sayfadır. Bir bilgisayar biçimsel bir ispatı doğrulamıştır [@gonthier2013]. Bölüm 11 bu teoremin sonlu basit grupların sınıflandırılmasındaki yerini açıklar.

## Suzuki'nin ispatının ana hatları

Belirli türden hiçbir grup olmadığı nasıl ispatlanabilir? Birinci teoremin ispatı, Feit ve Thompson'ın sonradan çok daha büyük ölçekte izlediği planı gösterir. $G$'nin, mertebesi tek sayı olan ve değişmeli olmayan bir basit grup olduğunu ve her $x \ne 1$ için $C_G(x)$'in değişmeli olduğunu varsayın.

*Yerel alt gruplar.* Her $C_G(y)$ değişmeli olduğundan, birbiriyle değişmeli olmak $G \setminus \{1\}$ üzerinde bir denklik bağıntısıdır. Demek ki farklı maksimal değişmeli alt gruplar 1'de kesişir ve hepsi birlikte $G$'nin bir bölüntüsüdür. $A$ bunlardan biri ve $L = N_G(A)$ olsun. O zaman bütün $a \in A^\#$ için $C_G(a) = A$'dır. Transferle bir akıl yürütme $L \ne A$ olduğunu gösterir. Demek ki $L$, çekirdeği $A$ olan bir Frobenius grubudur.

*Karakterler.* $e = |L : A|$ olsun. $L$ grubunun, derecesi $e$ olan ve $A$ dışında 0 olan $(|A| - 1)/e$ indirgenemez karakteri vardır. $|L|$ tek sayı olduğundan bunlardan en az iki tane vardır. Demek ki @prop:frbg-exceptional, maksimal değişmeli alt grupların her eşlenik sınıfı için $G$'nin istisnai karakterlerinden oluşan bir aile verir.

*Çelişki.* Bu ailelerin ortak bir karakteri olmadığı gösterilir. $1_G$ ile birlikte bunlar $G$'nin bütün indirgenemez karakterleridir. Mertebe tek sayı iken, derecelerinin karelerinin toplamı bölüntüdeki parçaların büyüklüklerine uymaz. Hesap için [@suzuki1957] makalesine bakın.

Tek mertebeli gruplar teoreminde merkezleyenler değişmeli olmak zorunda değildir ve maksimal alt grupların incelenmesi makalenin büyük bölümünü alır.

::: check chk:frbg-exceptional
1. $S_4$'ün şu alt gruplarından hangileri TI alt grubudur: $\langle (1\ 2\ 3) \rangle$, $V_4$, bir Sylow 2-alt grubu?
2. @ex:frbg-isometry-a5 örneğinde $\operatorname{Ind}_L^G(1_L + \lambda - \chi_2)$'yi bulun.
3. $A_5$ içindeki $L = D_5$ için $\operatorname{Ind}_L^G 1_L$'nin derecesini hesaplayın. Bu karakterin normunun 1 olmadığını gösterin. @thm:frbg-isometry teoreminin hangi varsayımı sağlanmaz?
:::

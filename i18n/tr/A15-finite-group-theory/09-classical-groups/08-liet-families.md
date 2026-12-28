---
title: Lie tipindeki aileler
source: content/A15-finite-group-theory/09-classical-groups/08-liet-families.md
source_hash: "afdd7033"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önce bir klasik grubun bayraklarına, sonra bütün ailelere bakacağız.

## İzotrop bayraklar ve çatılar

Bölüm 8'de $\mathbb{F}_q^n$'nin tam bir bayrağı, $1, \dots, n - 1$ boyutlarının her birinden bir alt uzay içeren bir zincirdir. Bir form varsa yalnızca tümüyle izotrop alt uzayları kullanırız. $V$, $\mathbb{F}_q$ üzerinde, dejenere olmayan bir alterne formu olan $2m$ boyutlu bir uzay olsun. Bir *tam izotrop bayrak*, $\dim T_i = i$ olan tümüyle izotrop alt uzayların bir $T_1 \subset T_2 \subset \cdots \subset T_m$ zinciridir.

$(e_1, f_1), \dots, (e_m, f_m)$ ikişer ikişer ortogonal hiperbolik ikililer olsun. $2m$ tane $\langle e_i \rangle, \langle f_i \rangle$ noktasının kümesine *izotrop çatı* denir, bkz. @fig:liet-frame. Bir bayrağın bütün alt uzaylarını çatının noktaları geriyorsa bayrak çatıya *aittir*.

::: proposition prop:liet-flags (Simplektik grubun bayrakları) {lean="none: not in Mathlib"}
$G = \mathrm{Sp}_{2m}(q)$ olsun; burada $q$, $p$ asalının bir kuvvetidir.

1. $G$, tam izotrop bayraklar üzerinde geçişlidir ve bunların sayısı $\prod_{i=1}^m\dfrac{q^{2i} - 1}{q - 1}$'dir.
2. Böyle bir bayrağın sabitleyeninin mertebesi $q^{m^2}(q - 1)^m$'dir. Bunun, mertebesi $q^{m^2}$ olan bir normal alt grubu vardır ve bu, $G$'nin bir Sylow $p$-alt grubudur. $G$'nin her $p$-alt grubu bir tam izotrop bayrağı sabit bırakır.
3. Bir çatının kümesel sabitleyeni, çatının $2m$ noktasını mertebesi $2^mm!$ olan bir $W$ grubu olarak permüte eder. Bu grup, çatıya ait bayraklar üzerinde düzenlidir.
:::

::: proof
1 için: @cor:liet-witt, $T_m$'yi boyutu $m$ olan tümüyle izotrop başka her alt uzaya götürür. Sabitleyeni $\mathrm{GL}(T_m)$'yi indükler ve bu grup $T_m$'nin tam bayrakları üzerinde geçişlidir. Sayı için: $(q^{2m} - 1)/(q - 1)$ tane $T_1$ noktası vardır. Öbür $T_i$'ler $T_1 \subset T_i \subset T_1^\perp$'yi sağlar. Bunlar, dejenere olmayan bir alterne formu olan $2m - 2$ boyutlu $T_1^\perp/T_1$ uzayının bir tam izotrop bayrağını verir. Tümevarım kullanırız.

2 için, @thm:liet-orders teoreminden $|G|$'yi bayrakların sayısına böleriz. Sabitleyenin bir elemanı her $T_i/T_{i-1}$ üzerinde bir skaler olarak etki eder. Bu, $(\mathbb{F}_q^\times)^m$'ye bir homomorfizma verir. $e_i \mapsto a_ie_i$, $f_i \mapsto a_i^{-1}f_i$ dönüşümleri ve $T_i = \langle e_1, \dots, e_i \rangle$ olan bayrak sayesinde bu homomorfizma örtendir. Demek ki çekirdeğin mertebesi $q^{m^2}$, yani $p$'nin $|G|$'deki tam kuvvetidir. @thm:syl-second gereğince her $p$-alt grubu çekirdeğin bir eşleniğinin içindedir.

3 için: çatıda $\langle e_i \rangle$ ile $\langle f_i \rangle$ doğrudaş değildir, öbür bütün çiftler ise doğrudaştır. Demek ki $m$ çift permüte edilir ve en çok $2^mm!$ permütasyon vardır. Hepsi ortaya çıkar: indisleri permüte edin ve $e_i \mapsto f_i$, $f_i \mapsto -e_i$ olan ve öbür taban vektörlerini sabit bırakan dönüşümleri kullanın. Çatının bir bayrağı, farklı çiftlerden $m$ noktanın bir dizisidir. Bunlardan $2m(2m - 2) \cdots 2 = 2^mm!$ tane vardır ve herhangi ikisi için $W$'nin tam olarak bir elemanı birincisini ikincisine götürür.
:::

::: figure fig:liet-frame {fig=a15-liet-frame width=0.55}
$\mathrm{Sp}_4(q)$'nun çatısı. Dolu noktalar çatının dört noktası, boş olanlar tümüyle izotrop dört düzlemidir. Her kenar bir bayraktır. İşaretli kenar $\langle e_1 \rangle \subset \langle e_1, e_2 \rangle$ bayrağıdır. Kesikli çizgiler, onu yanındaki kenarlara götüren iki yansımanın eksenleridir.
:::

::: example ex:liet-octagon (Sekizgen)
$m = 2$ için çatının dört noktası ve $\langle e_1, e_2 \rangle$, $\langle e_2, f_1 \rangle$, $\langle f_1, f_2 \rangle$, $\langle f_2, e_1 \rangle$ olmak üzere dört düzlemi vardır. Bunlar bir sekizgenin sekiz köşesidir ve sekiz bayrak onun kenarlarıdır. $W$ grubunun mertebesi 8'dir. Sekizgenin, noktaları noktalara gönderen simetrilerinden oluşur, dolayısıyla $D_4$'tür. Onu iki yansıma üretir: $e_1$ ile $e_2$'nin ve aynı anda $f_1$ ile $f_2$'nin yer değiştirmesi ve $\langle e_2 \rangle$ ile $\langle f_2 \rangle$'nin yer değiştirmesi.
:::

$\mathrm{SL}_n(q)$ için bir çatının $n$ noktası vardır, $W$, $S_n$'dir ve $\prod_{i=1}^n(q^i - 1)/(q - 1)$ tam bayrak vardır (@cor:pslq-flag-count). İki çarpımda da çarpanlar $1 + q + \cdots + q^{d-1}$'dir; burada $d$, $\mathrm{SL}_n(q)$ için $2, \dots, n$, $\mathrm{Sp}_{2m}(q)$ için $2, 4, \dots, 2m$'dir. $q = 1$ için bunlar $n!$ ve $2^mm!$, yani $W$'nin mertebesini verir.

Lie tipindeki bütün gruplar bu örüntüyü izler. A9'da $W$ grubuna Weyl grubu denir ve orada bir Lie cebirinden gelir. A11, A26 ve G25 genel teoriyi geliştirir. Orada tam bir bayrağın sabitleyeni bir Borel alt grubu, daha küçük bayrakların sabitleyenleri ise parabolik alt gruplardır. Bir BN-çifti, grubu bir Borel alt grubu ve $W$ ile betimler; bina ise bütün bayrakların geometrisidir.

## Liste

Chevalley 1955'te, karmaşık sayılar üzerindeki basit Lie cebirlerinin bütün tipleri için ortak bir kuruluş buldu [@chevalley1955c]. Bu kuruluş her tip ve her sonlu cisim için bir grup verir. Tipler, klasik gruplara götüren $A_m, B_m, C_m, D_m$ ile $E_6, E_7, E_8, F_4, G_2$'dir. Üniter gruplar bu türden değildir, ama ikinci bir kuruluş vardır. $\sigma$, $\mathrm{SL}_n(q^2)$'nin $g \mapsto (\bar g^{T})^{-1}$ otomorfizması olsun. $\sigma(g) = g$ olan elemanlar, $\mathrm{SU}_n(q)$'nun ortonormal bir tabandaki matrisleridir. Steinberg, başka gruplarda böyle bir *burulmuş* otomorfizmanın sabit bıraktığı elemanları aldı [@steinberg1959a]. Burulmuş bir tipin önünde, simetrinin mertebesini veren bir sayı vardır, örneğin ${}^2A_m$. Suzuki [@suzuki1960] ve Ree [@ree1961; @ree1961a] son aileleri, ${}^2B_2$, ${}^2G_2$ ve ${}^2F_4$'ü buldu. Bunlar yalnızca $2^{2k+1}$ ya da $3^{2k+1}$ elemanlı cisimler üzerinde vardır.

Bu kuruluşlardan birinin sonlu bir cisim üzerinde verdiği bir gruba **Lie tipi grup** (group of Lie type) denir. Bu adı komütatör alt grubu için ve merkezî alt gruplara göre bölüm grupları için de kullanırız. Tabloda her tip için bir basit grup vardır ve @fig:liet-families tipleri gösterir.

::: theorem thm:liet-table (Lie tipindeki basit gruplar) {lean="none: stated without proof, and not in Mathlib"}
$q$ bir asalın kuvveti olsun. Tablodaki gruplar, altındaki listede bulunan sekiz grup dışında, mertebeleri verilen, değişmeli olmayan basit gruplardır. Burada $\mathrm{P}\Omega$, ortogonal grubun komütatör alt grubunun kendi skalerlerine göre bölüm grubudur.

| tip | grup | mertebe çarpı $c$ | $c$ |
| --- | --- | --- | --- |
| $A_m$, $m \ge 1$ | $\mathrm{PSL}_{m+1}(q)$ | $q^{m(m+1)/2}\prod_{i=2}^{m+1}(q^i - 1)$ | $\gcd(m + 1, q - 1)$ |
| ${}^2A_m$, $m \ge 2$ | $\mathrm{PSU}_{m+1}(q)$ | $q^{m(m+1)/2}\prod_{i=2}^{m+1}(q^i - (-1)^i)$ | $\gcd(m + 1, q + 1)$ |
| $B_m$, $m \ge 3$, $q$ tek sayı | $\mathrm{P}\Omega_{2m+1}(q)$ | $q^{m^2}\prod_{i=1}^m(q^{2i} - 1)$ | $2$ |
| $C_m$, $m \ge 2$ | $\mathrm{PSp}_{2m}(q)$ | $q^{m^2}\prod_{i=1}^m(q^{2i} - 1)$ | $\gcd(2, q - 1)$ |
| $D_m$, $m \ge 4$ | $\mathrm{P}\Omega_{2m}^+(q)$ | $q^{m(m-1)}(q^m - 1)\prod_{i=1}^{m-1}(q^{2i} - 1)$ | $\gcd(4, q^m - 1)$ |
| ${}^2D_m$, $m \ge 4$ | $\mathrm{P}\Omega_{2m}^-(q)$ | $q^{m(m-1)}(q^m + 1)\prod_{i=1}^{m-1}(q^{2i} - 1)$ | $\gcd(4, q^m + 1)$ |
| ${}^3D_4$ | | $q^{12}(q^8 + q^4 + 1)(q^6 - 1)(q^2 - 1)$ | $1$ |
| $G_2$ | | $q^6(q^6 - 1)(q^2 - 1)$ | $1$ |
| $F_4$ | | $q^{24}(q^{12} - 1)(q^8 - 1)(q^6 - 1)(q^2 - 1)$ | $1$ |
| $E_6$ | | $q^{36}(q^{12} - 1)(q^9 - 1)(q^8 - 1)(q^6 - 1)(q^5 - 1)(q^2 - 1)$ | $\gcd(3, q - 1)$ |
| ${}^2E_6$ | | $q^{36}(q^{12} - 1)(q^9 + 1)(q^8 - 1)(q^6 - 1)(q^5 + 1)(q^2 - 1)$ | $\gcd(3, q + 1)$ |
| $E_7$ | | $q^{63}\prod(q^d - 1)$, $d = 2, 6, 8, 10, 12, 14, 18$ | $\gcd(2, q - 1)$ |
| $E_8$ | | $q^{120}\prod(q^d - 1)$, $d = 2, 8, 12, 14, 18, 20, 24, 30$ | $1$ |
| ${}^2B_2$, $q = 2^{2k+1}$ | $\mathrm{Sz}(q)$ | $q^2(q^2 + 1)(q - 1)$ | $1$ |
| ${}^2G_2$, $q = 3^{2k+1}$ | | $q^3(q^3 + 1)(q - 1)$ | $1$ |
| ${}^2F_4$, $q = 2^{2k+1}$ | | $q^{12}(q^6 + 1)(q^4 - 1)(q^3 + 1)(q - 1)$ | $1$ |

İstisnalar şunlardır.

- $\mathrm{PSL}_2(2)$, $\mathrm{PSL}_2(3)$, $\mathrm{PSU}_3(2)$ ve ${}^2B_2(2)$ çözülebilirdir.
- $\mathrm{PSp}_4(2)$, $G_2(2)$ ve ${}^2F_4(2)$'nin, indeksi 2 olan basit komütatör alt grupları vardır.
- ${}^2G_2(3)$'ün, indeksi 3 olan basit bir komütatör alt grubu vardır.
:::

Teoremi Bölüm 8'de $A_m$ için ispatladık; Kısım 9.5 ve 9.6 onu $C_m$ ve ${}^2A_m$ için ispatlar. Geri kalanını yalnızca ifade ediyoruz. Steinberg'in ders notları [@steinberg2016] bütün aileler için ortak bir ispat içerir, [@malletesterman2011] ise mertebeleri cebirsel gruplar teorisinden elde eder.

${}^2F_4(2)$'nin basit komütatör alt grubunun mertebesi $17\,971\,200$'dür ve ona *Tits grubu* denir [@tits1964]. Hiçbir ailede değildir. $G_2(2)$'nin komütatör alt grubu $\mathrm{PSU}_3(3)$, ${}^2G_2(3)$'ünki ise $\mathrm{PSL}_2(8)$'dir [@steinberg2016].

Bazı küçük gruplar iki kez geçer. $\mathrm{PSL}_2(4) \cong \mathrm{PSL}_2(5) \cong A_5$, $\mathrm{PSL}_2(9) \cong A_6$ (@thm:pslq-isomorphisms), $\mathrm{PSL}_2(7) \cong \mathrm{PSL}_3(2)$ (@thm:pslq-168) ve $\mathrm{PSL}_4(2) \cong A_8$ olduğunu biliyoruz. $\mathrm{PSp}_4(3) \cong \mathrm{PSU}_4(2)$'yi yalnızca ifade ediyoruz, bkz. [@wilson2009]. $m$ üzerindeki koşullar tekrarları önler: $\mathrm{P}\Omega_5(q)$ ve $\mathrm{P}\Omega_6^\pm(q)$'nun tipleri $C_2$, $A_3$ ve ${}^2A_3$'tür. $q$ tek sayı ve $m \ge 3$ ise $B_m$ ve $C_m$ tipindeki grupların mertebeleri aynıdır, ama bu gruplar izomorf değildir [@steinberg2016].

::: figure fig:liet-families {fig=a15-liet-families width=0.95}
Lie tipindeki basit grupların aileleri. Üst sıra: Chevalley'nin 1955 tarihli makalesindeki tipler. Altında: burulmuş tipler, her biri geldiği tipin altında, makalenin yılıyla birlikte.
:::

Her sonlu basit grup ya mertebesi asal olan devirli bir grup, ya bir $A_n$ grubu, ya bu ailelerden bir grup, ya Tits grubu, ya da öbür 26 gruptan biridir. Bu, sonlu basit grupların sınıflandırılmasıdır ve Bölüm 11 ile A24'ün konusudur.

::: check chk:liet-families
1. $\mathrm{Sp}_4(2)$'nin uzayının kaç tam izotrop bayrağı vardır? Kısım 9.1'in resmiyle karşılaştırın.
2. ${}^2B_2(8)$'in mertebesi nedir? 3 ile bölünür mü?
3. $G_2$'ye hangi $d$ sayıları aittir ve $W$ grubu için hangi mertebeyi beklersiniz?
:::

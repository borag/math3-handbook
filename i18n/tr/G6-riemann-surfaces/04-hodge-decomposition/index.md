---
title: "Bir yüzeyde harmonik formlar ve Hodge ayrışımı"
source: content/G6-riemann-surfaces/04-hodge-decomposition/index.md
source_hash: "2cf53275"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt bir Riemann yüzeyinin sabitlerden başka holomorf fonksiyonu yoktur ve şimdiye kadar hiçbir şey onun meromorf bir fonksiyonu olduğunu göstermedi. Bölüm 1 ve 2'nin yüzeyleri fonksiyonlarıyla birlikte geldi, çünkü onları denklemler ya da $\mathbb{P}^1$'e giden dönüşümler tanımlıyordu. Düzlem parçalarından yapıştırılan bir yüzeyin ise yalnızca haritaları vardır (@fig:hodg-opening). Bu bölüm, her kompakt Riemann yüzeyinin sabit olmayan meromorf fonksiyonlar taşıdığını ispatlar. Yöntem, fizikte olduğu gibi, enerjisi en küçük olan bir fonksiyon aramaktır. Arama, en küçük enerjinin kapalı bir alt uzaya uzaklık olduğu, $1$-formlardan oluşan bir tam iç çarpım uzayında yapılır.

::: figure fig:hodg-opening {fig=g6-hodg-opening width=0.62}
Cinsi $2$ olan bir yüzey: aynı harfle işaretlenmiş her karşılıklı kenar çifti bir ötelemeyle yapıştırılmış bir L. Eğriler, $p$ noktasının dışında harmonik olan ve $p$'de $\operatorname{Re}(1/z)$ gibi davranan bir $u$ fonksiyonunun seviye eğrileridir. Yapıştırılan her kenarı geçer ve onun eşinin karşılık gelen noktasında devam ederler. Hiçbir formül $u$'yu tanımlamaz. @thm:hodg-singularities onun var olduğunu ispatlar.
:::

Kısım 4.1 problemi ortaya koyar, Kısım 4.2 harmonik diferansiyelleri tanımlar. Kısım 4.3 ve 4.4 analitik araçları kurar: ortogonal izdüşüm ve soyut bir tamlamanın bir elemanını pürüzsüz bir forma çeviren Weyl lemması. Kısım 4.5 Hodge ayrışımını ispatlar ve $\dim \Omega(X) = g$ olduğunu bulur. Kısım 4.6 ve 4.7 önce kutupları olan diferansiyelleri, sonra fonksiyonları kurar. Kısım 4.8 bölümü N7'ye bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- harmonik bir diferansiyeli tanımak ve onu holomorf bir parça ile antiholomorf bir parçaya ayırmak;
- bir tam iç çarpım uzayında izdüşüm teoremini ispatlamak ve onu $1$-formlar üzerinde kullanmak;
- Weyl lemmasını küçük diskler üzerindeki ortalamalarla ispatlamak;
- kompakt bir yüzey üzerindeki pürüzsüz bir $1$-formu harmonik artı $df$ artı $\star dg$ olarak ayrıştırmak ve bir kohomoloji sınıfının harmonik formunu bulmak;
- ikinci ve üçüncü tür diferansiyelleri ve mertebesi en çok $g + 1$ olan tek bir kutbu bulunan meromorf fonksiyonları kurmak;
- Go paketi `harmonic` ile ayrık bir Dirichlet problemini çözmek ve ayrık harmonik formları saymak.

## Ön koşullar

Bölüm 1'den Riemann yüzeylerine (@def:rsurf-riemann-surface), cinse (@def:rsurf-genus) ve meromorf fonksiyonlara (@def:rsurf-meromorphic) ihtiyacınız var. Bölüm 3'ten bir $1$-formun tiplerine (@def:sdf-type), $\partial$ ve $\bar\partial$ operatörlerine (@def:sdf-dolbeault), holomorf ve meromorf diferansiyellere (@def:sdf-holomorphic-differential, @def:sdf-meromorphic-differential) ve bunların rezidüleri ile periyotlarına (@def:sdf-residue, @def:sdf-period) ihtiyacınız var. Yıldız operatörüne (@def:sdf-star) ve kompakt destekli $1$-formların iç çarpımına (@def:sdf-inner-product) da ihtiyacınız var. G4'ten Stokes teoremine (@thm:stk-stokes), birimin ayrışımlarına (@thm:pou-partition-exists, @prop:pou-cutoff) ve de Rham gruplarına (@def:drc-de-rham-group, @thm:drc-de-rham) ihtiyacınız var. N3'ten bir metrik uzayın tamlamasına (@def:cmpl-completion), N5'ten harmonik fonksiyonlara (@thm:harm-mean-value, @thm:harm-maximum, @thm:harm-dirichlet-disc) ihtiyacınız var. Ölçü teorisi kullanılmaz.

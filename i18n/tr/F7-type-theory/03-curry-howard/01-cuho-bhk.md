---
title: İnşa olarak ispatlar
source: content/F7-type-theory/03-curry-howard/01-cuho-bhk.md
source_hash: "28100900"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bütün bölümün dayandığı bağlaç okumasını verir: bir ispat bir inşadır ve her bağlaç, bileşik bir formülün bir inşasının neden oluştuğunu söyler. Bu okumada üçüncü hâlin olmazlığının ispatı yoktur ve geriye kalan mantık, F2'deki sezgici mantıktır.

## Brouwer, Heyting ve Kolmogorov'un okuması

Klasik mantıkta bir formül doğru ya da yanlıştır ve bir ispat hangisi olduğunu gösterir. Brouwer bunu sonsuz kümeler hakkındaki önermeler için kabul etmedi: belirli bir özelliğe sahip bir sayının var olduğunu ileri sürmek için onu bulmanın bir yolunu istedi. Heyting ve Kolmogorov, bu görüşe göre bir ispatın ne olduğunu her bağlaç için tek tek yazdı [@kolmogorov1932]. Kolmogorov bir formülü bir problem, bir ispatı da onun çözümü olarak okudu.

::: definition def:cuho-bhk (BHK yorumu)
Bir formülün ispatının ne olduğunu formül üzerinde tümevarımla söyleyen yoruma **BHK yorumu** (BHK interpretation) denir.

1. $A \wedge B$ formülünün bir ispatı, $A$'nın bir ispatı ile $B$'nin bir ispatından oluşan bir ikilidir.
2. $A \vee B$ formülünün bir ispatı, $A$'nın bir ispatı ya da $B$'nin bir ispatıdır; ikisinden hangisi olduğu bilgisi de onunla birliktedir.
3. $A \to B$ formülünün bir ispatı, $A$'nın her ispatını $B$'nin bir ispatına çeviren bir yöntemdir.
4. $\bot$ için bir ispat yoktur.

Bir atomik formülün ispatı açık bırakılır; atomun ne söylediğine bağlıdır. $\neg A$ formülü $A \to \bot$ olduğundan, $\neg A$'nın bir ispatı, $A$'nın her ispatını $\bot$'nin bir ispatına çeviren bir yöntemdir ve böylece $A$'nın ispatının olmadığını gösterir.
:::

Madde 3'teki “yöntem” sözcüğü kesin tanımlanmamıştır. Madde hangi yöntemlerin sayıldığını söylemez ve tanım, F2'nin doğruluk için verdiği türden matematiksel bir tanım değildir. Ama bir kılavuzdur ve bölümün geri kalanı onu belirli bir biçimde kesinleştirir: yöntem tipli bir λ-terimidir, $A \wedge B$'nin ispatı bir $\langle M, N \rangle$ ikilisidir, $A \vee B$'nin ispatı hangi tarafın geçerli olduğu bilgisini taşıyan $\operatorname{inl}_B M$ ya da $\operatorname{inr}_A N$ terimidir ve $A \to B$'nin ispatı, $A$'nın bir $N$ ispatını $B$'nin $M[x := N]$ ispatına çeviren $\lambda x{:}A.M$ terimidir. Bu terimler @sec:cuho-correspondence kısmında tanımlanır.

## Okuma altında bazı formüller

$A \to (B \to A)$ formülünü alın. Bir ispat, $A$'nın bir $a$ ispatını alıp $B \to A$'nın bir ispatını döndüren bir yöntemdir. Bu da $B$'nin bir ispatını alıp $A$'nın bir ispatını döndüren bir yöntemdir. Girdisini yok sayıp $a$'yı döndüren yöntem işe yarar. Bölüm 2'nin gösteriminde bu $\lambda a{:}A.\lambda b{:}B.a$ terimidir, yani tipli $K$ kombinatörüdür.

$A \to \neg \neg A$ formülünü, yani $A \to ((A \to \bot) \to \bot)$ formülünü alın. $A$'nın bir $a$ ispatı verildiğinde, $A \to \bot$'nin bir $k$ ispatını $\bot$'nin bir ispatına çeviren bir yönteme ihtiyacımız var: $k$'yı $a$'ya uygulayın. Yani yöntem $\lambda a{:}A.\lambda k{:}\neg A.k\,a$ terimidir.

Şimdi $A \vee \neg A$ formülünü alın. Bir ispat, $A$'nın bir ispatı ya da $\neg A$'nın bir ispatıdır ve hangisi olduğu bilgisi de onunla birliktedir. Genel bir $A$ için ikisini de bilmeyiz. $A$, her sayı için denetlenebilen bir özelliğe sahip bir sayının var olduğunu söylüyorsa, $A$'nın ispatı bu özelliğe sahip bir sayıdır ve $\neg A$'nın ispatı her adayı çürüten bir yöntemdir. Böyle bütün $A$ için $A \vee \neg A$'nın bir ispatı, böyle her soruya karar verirdi. Bunu yapan bir yöntem bilinmiyor; F5, böyle soruların birçoğu için hiçbir algoritmanın bunu yapamayacağını ispatlar. Yani BHK okuması üçüncü hâlin olmazlığının ispatını vermez. $\neg \neg A \to A$ için de ispat vermez: $\neg A$'nın bir çürütmesini $A$'nın bir ispatına çeviren bir yöntem, tanığın yokluğunun çelişkiye götürdüğü bilgisinden bir tanık üretmek zorunda kalırdı.

$\neg \neg (A \vee \neg A)$ formülü farklıdır. $\neg (A \vee \neg A)$'nın bir $k$ ispatı verildiğinde, $\bot$'nin bir ispatına ihtiyacımız var. $A$'nın bir $a$ ispatını $\bot$'nin bir ispatı olan $k(\operatorname{inl} a)$'ya çeviren yöntem, $\neg A$'nın bir ispatıdır. O zaman bu yöntemin $\operatorname{inr}$'si $A \vee \neg A$'nın bir ispatıdır ve $k$'nın ona uygulanması $\bot$'nin bir ispatıdır. Yani üçüncü hâlin olmazlığının ispatı olmadığı hâlde, onun çift değillemesinin bir ispatı vardır. Terim $\lambda k{:}\neg(A \vee \neg A).k(\operatorname{inr}_A(\lambda a{:}A.k(\operatorname{inl}_{\neg A} a)))$ olur.

## Sezgici mantık

F2, sezgici mantığı kurallarla tanımlar: bir türetim, RAA kuralını kullanmıyorsa sezgicidir ve $\Gamma \vdash_{\mathrm{i}} A$, $A$'nın açık varsayımları $\Gamma$ içinde olan sezgici bir türetiminin bulunduğunu söyler (@def:pnd-intuitionistic). Geriye kalan dokuz kural, @fig:pnd-rule-chart içindeki RAA'sız kurallardır: ${\wedge}\mathrm{I}$, ${\wedge}\mathrm{E}$'nin iki biçimi, ${\to}\mathrm{I}$, ${\to}\mathrm{E}$, ${\vee}\mathrm{I}$'nin iki biçimi, ${\vee}\mathrm{E}$ ve ${\bot}\mathrm{E}$. Bunların her biri BHK okumasıyla uyuşur: ${\wedge}\mathrm{I}$ bir ikili oluşturur, ${\to}\mathrm{I}$ serbest bir varsayımı olan bir türetimden bir yöntem oluşturur, ${\to}\mathrm{E}$ bir yöntemi uygular ve ${\bot}\mathrm{E}$'ye izin verilir, çünkü ona uygulanabilecek bir $\bot$ ispatı yoktur. RAA, $\neg \neg A \to A$ için yukarıda verilen nedenle bu okumayla uyuşmaz.

F2, üç doğruluk değeriyle $\nvdash_{\mathrm{i}} p \vee \neg p$, $\nvdash_{\mathrm{i}} \neg\neg p \to p$ ve $\nvdash_{\mathrm{i}} ((p \to q) \to p) \to p$ olduğunu ispatladı (@prop:psc-peirce-not-intuitionistic). Böyle bir tablo bir formülün türetiminin olmadığını gösterir ama nedenini açıklamaz ve türetimi olmayan her formül için işe yaramaz. Bu bölüm, türetimi olmayan her formül için işe yarayan iki yöntem verir: $\vee$ içermeyen formüller için @sec:cuho-inhabitation kısmındaki ispat terimi araması ve bütün formüller için @sec:cuho-kripke kısmındaki Kripke modelleri.

Bu bölümde formüller, F2'nin $p$, $q$, $r$, ... değişkenlerinden ve $\bot$'den $\wedge$, $\vee$ ve $\to$ ile kurulan formülleridir ve $\neg A$, $A \to \bot$'dir. Formülleri, Bölüm 2'nin tipleri yazdığı gibi $A$, $B$, $C$ harfleriyle yazarız, çünkü bunlar tip olacaktır. $\to$ sağa doğru gruplanır, $\wedge$, $\vee$'den daha sıkı bağlanır ve ikisi de $\to$'dan daha sıkı bağlanır, bu yüzden $p \wedge q \to q \wedge p$ formülü $(p \wedge q) \to (q \wedge p)$ demektir. Programlar formülleri aynı biçimde yazar.

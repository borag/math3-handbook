---
title: "Lie alt grupları"
source: content/G12-lie-groups/03-closed-subgroups/03-gsub-lie-subgroups.md
source_hash: "1a7feb14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yoğun $L_{\sqrt 2}$ doğrusu kapalı değildir, ama karmakarışık bir alt küme olmaktan da uzaktır. $\mathbb{R}$ Lie grubunun birebir bir homomorfizma altındaki görüntüsüdür. Böyle alt gruplarla sık karşılaşılır, çünkü her alt cebir bunlardan birine aittir (Bölüm 4). Kendilerine ait bir ada ihtiyaçları vardır.

::: definition def:gsub-lie-subgroup (Lie alt grubu) {lean="none: the definition uses immersed submanifolds, which Mathlib does not have"}
Bir $G$ Lie grubunun **Lie alt grubu** (Lie subgroup), $H$'yi bir Lie grubu ve $H \to G$ içerme dönüşümünü bir [[immersion|daldırma]] yapan bir topolojisi ve bir pürüzsüz yapısı olan bir $H$ alt grubudur.
:::

$H$'nin topolojisi alt uzay topolojisi olmayabilir. Daha çok açık kümesi olabilir. $L_{\sqrt 2}$ üzerinde $\mathbb{R}$'nin topolojisini alırız. O zaman doğrunun $T^2$ içinde $(0, 0)$'a yakınsayan dönüşleri $L_{\sqrt 2}$ içinde yakınsamaz. G4'ün sözleriyle $H$ bir [[immersed-submanifold|daldırılmış altmanifolddur]]. @thm:gsub-closed-subgroup gereğince kapalı bir alt grup bir Lie alt grubudur.

$F \colon K \to G$, Lie gruplarının herhangi bir birebir homomorfizması ise $F$ bir daldırmadır (@prop:gliea-constant-rank). Demek ki $F(K)$, $K$'nin pürüzsüz yapısıyla bir Lie alt grubudur.

::: proposition prop:gsub-embedded-closed (Gömülü olmak kapalı olmak demektir) {lean="none: the statement uses Lie subgroups, which this library has not defined yet"}
$H$, $G$'nin bir Lie alt grubu olsun ve $H$'nin topolojisinin sayılabilir bir tabanı olsun. O zaman $H$, ancak ve ancak $G$'nin kapalı bir alt kümesi ise $G$'nin gömülü bir altmanifoldudur.
:::

::: proof
$H$ kapalı olsun. @thm:gsub-closed-subgroup gereğince, elemanları aynı olan ve gömülü bir altmanifold olan bir $H'$ Lie grubu vardır. $H \to G$ içerme dönüşümü pürüzsüzdür ve değerleri $H'$ içindedir, dolayısıyla $H \to H'$ birim dönüşümü pürüzsüzdür (@thm:sie-immersed-smooth). Bu, Lie gruplarının birebir örten bir homomorfizmasıdır ve $H$'nin sayılabilir bir tabanı vardır. Demek ki @cor:gliea-bijective gereğince bir difeomorfizmadır.

$H$ gömülü olsun. $e$'deki bir dilim haritasında, $G$'nin, $H \cap U$ kümesi $U$ içinde kapalı olacak biçimde bir $U \ni e$ açık kümesini görürüz. $x$, $\bar H$ kapanışında olsun. $xU^{-1}$ kümesi $x$'in bir komşuluğudur, dolayısıyla bir $h \in H$ içerir. $u \in U$ olmak üzere $h = xu^{-1}$ yazın. O zaman $u = h^{-1}x$, $\bar H$ içindedir, çünkü $\bar H$ bir alt gruptur. Demek ki $u$, $U$'nun bir noktasıdır ve $H$'nin bir dizisinin limitidir. $U$ açık olduğundan dizi belli bir indisten itibaren $U$ içindedir. $H \cap U$, $U$ içinde kapalı olduğundan $u \in H$ ve $x = hu \in H$ elde ederiz.
:::

İspat daha fazlasını gösterir. Noktalarından birinin yakınında kapalı olan bir alt grup her yerde kapalıdır, çünkü ötelemeler $e$'deki resmi her noktaya taşır.

::: pitfall pit:gsub-countable
Sayılabilir taban olmadan bu yanlıştır. Sayılabilir bir taban istemezsek, ayrık topolojili $\mathbb{R}$ grubu boyutu $0$ olan bir manifolddur. Onu olağan $\mathbb{R}$'nin içine götüren içerme dönüşümü, görüntüsü kapalı olan birebir bir daldırmadır. Ama bir gömme değildir. Bu kitapta her manifoldun sayılabilir bir tabanı vardır. Bir ispatın bu varsayımı kullandığı yerde onu adıyla anıyoruz.
:::

::: check chk:gsub-lie-subgroups
1. $L_{\sqrt 2}$ Lie grubunun hangi açık kümeleri, $U$, $T^2$ içinde açık olmak üzere $L_{\sqrt 2} \cap U$ biçiminde değildir? Bir tane verin.
2. Ayrık topolojiyle $\mathbb{Q}$, $\mathbb{R}$'nin bir Lie alt grubu mudur? Lie cebiri nedir?
3. $F \colon K \to G$, $K$ kompakt olmak üzere Lie gruplarının birebir bir homomorfizması olsun. $F(K)$'nin gömülü bir altmanifold olduğunu gösterin.
:::

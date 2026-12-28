---
title: Bu kitabın ötesindeki iki teorem
source: content/A3-groups/10-solvable-nilpotent/06-solv-outlook.md
source_hash: "912073ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grubun mertebesi, grubun çözülebilir olup olmadığını çoğu zaman belirler. Mertebesi $p^n$ olan gruplar nilpotenttir, mertebesi $pq$ ve $p^2 q$ olan gruplar ise çözülebilirdir (@cor:solv-pq). Çözülebilir olmayan en küçük grup, mertebesi $60 = 2^2 \cdot 3 \cdot 5$ olan $A_5$'tir ve mertebesinin üç asal çarpanı vardır. Bu örüntüyü iki teorem açıklar. Bu teoremleri kaynaklarıyla birlikte veriyoruz ama ispatlamıyoruz: iki ispat da grup temsilleri teorisini ya da çok daha fazlasını gerektirir.

## Çözülebilir bir basit grup

Önce çözülebilir gruplarla basit grupları birbirine bağlayan küçük bir olgu verelim.

::: lemma lem:solv-simple (Çözülebilir basit gruplar)
Çözülebilir bir basit grup, mertebesi asal olan bir devirli gruptur.
:::

::: proof
$G$ basit ve çözülebilir bir grup olsun. $G' = G$ ise her $i$ için $G^{(i)} = G$ olur ve $G \neq \{e\}$ olduğundan bu, @prop:solv-derived-criterion ile çelişir. Demek ki $G'$, $G$'den farklı bir normal alt gruptur ve basitlik $G' = \{e\}$ sonucunu verir. O zaman $G$ değişmelidir ve değişmeli bir basit grup, mertebesi asal olan bir devirli gruptur (@sec:alt-simplicity).
:::

::: lean lem:solv-simple
:::

Bu yüzden belirli bir mertebedeki bir grubun çözülebilir olduğunu göstermek için, değişmeli olmayan hiçbir basit grubun mertebesinin bu mertebeyi bölmediğini bilmeniz gerekir. @prop:solv-composition gereğince sonlu bir grup, ancak ve ancak hiçbir bileşim çarpanı değişmeli olmayan bir basit grup değilse çözülebilirdir.

## Burnside teoremi

::: theorem thm:solv-burnside (Burnside teoremi)
$p$ ve $q$ asal sayılar olsun ve $G$, mertebesi $p^a q^b$ olan bir grup olsun. O zaman $G$ çözülebilirdir.
:::

Burnside bunu 1904'te [@burnside1904] grup temsillerinin karakterleriyle ispatladı. A8 cildi bu karakterleri geliştirir ve teoremi ispatlar. Mertebesi $p^a q^b$ olan gruplarda genel olarak açık bir normal alt grup yoktur ve Bölüm 5'teki Sylow sayımları yetmez. @lem:solv-simple ve @thm:solv-closure ile birlikte teorem, değişmeli olmayan bir sonlu basit grubun mertebesinin en az üç farklı asal çarpanı olduğunu söyler. $A_5$'in 60 olan mertebesinin 2, 3 ve 5 olmak üzere üç asal çarpanı vardır.

## Feit-Thompson teoremi

::: theorem thm:solv-feit-thompson (Feit-Thompson teoremi)
Mertebesi tek sayı olan her sonlu grup çözülebilirdir.
:::

Feit ve Thompson bunu 1963'te [@feitthompson1963] ispatladı. Makaleleri 255 sayfadır. @lem:solv-simple ile birlikte teorem, değişmeli olmayan her sonlu basit grubun mertebesinin çift olduğunu ve bu yüzden mertebesi 2 olan bir eleman içerdiğini söyler. Burnside bunu bir varsayım olarak ortaya atmıştı. Sonlu basit grupların sınıflandırılması (@sec:jh-simple), bir basit grubu mertebesi 2 olan elemanlarının merkezleyenleri üzerinden inceler ve teorem bu tür elemanların var olduğunu garanti eder.

İki teorem, birçok mertebe için hızlı bir test sağlar. Mertebesi $3^4 \cdot 5^3$ olan bir grup, iki teoremden herhangi biriyle çözülebilirdir. Mertebesi $3 \cdot 5 \cdot 7 \cdot 11$ olan bir grup Feit-Thompson ile çözülebilirdir. Mertebesi $2^{10} \cdot 3^5$ olan bir grup Burnside ile çözülebilirdir. 60'ın altındaki mertebeler için alıştırmalar (@exr:solv-below-sixty) sayımı Sylow teoremleriyle tamamlar.

::: check chk:solv-outlook
1. 100, 105, 120 ve 225 mertebelerinden hangileri, iki teoreme göre çözülebilir bir gruba ait olmak zorundadır?
2. Mertebesi 200'den küçük, değişmeli olmayan bir basit grubun mertebesinin 2'ye ve iki başka asala bölündüğünü gösterin.
3. Mertebesi 60 olan bir basit grup neden iki teoremden hiçbiriyle çelişmez?
:::

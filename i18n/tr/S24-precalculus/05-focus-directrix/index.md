---
title: "Odak ve doğrultman: bir çanak neden tek bir noktaya yansıtır"
source: content/S24-precalculus/05-focus-directrix/index.md
source_hash: "c01a6c81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çatıdaki uydu çanağının çapı 60 santimetredir ve dibi kenarından 9 santimetre aşağıdadır. Uydudan gelen sinyal paralel ışınlardan oluşan bir demet olarak ulaşır. Çanak, bu ışınların her birini, önünde bir kolun ucunda tutulan küçük bir alıcıya göndermek zorundadır. Alıcı nereye konmalıdır? Bunun işlemesi için çanağın özel bir biçimi olması gerekir mi? Fenerler, teleskoplar ve araba farları neden aynı biçimi kullanır?

@fig:fdx-opening cevabı bir kesitte gösteriyor. Çanak bir paraboldür ve eksenine paralel gelen her ışın tek bir $F$ noktasına, yani odağa yansır. Yukarıdaki çanak için $F$, dipten 25 santimetre uzaktadır ve kenarın çok ötesindedir. Bu bölüm $F$ noktasını denklemden bulur, her ışının oraya gittiğini ispatlar, sonra elipse ve hiperbole de kendilerine ait bir odak ve bir doğru verir.

::: figure fig:fdx-opening {fig=s24-fdx-opening width=0.75}
Bir çanağın kesiti. Doğrudan aşağı gelen, yani (kesikli çizilen) eksene paralel olan ışınlar çanaktan yansır ve hepsi tek bir $F$ noktasından, yani odaktan geçer.
:::

::: note {for=teachers}
@sec:fdx-parabola parabolü bir odak ve bir doğru, yani doğrultman ile tanımlar ve eğrinin $x^2 = 4fy$ olduğunu, yani S15'teki ve Bölüm 4'teki parabol olduğunu ispatlar. @sec:fdx-reflection, bir $P$ noktasındaki teğetin, $F$ ile $P$'den doğrultmana indirilen dikmenin ayağının orta dikmesi olduğunu ispatlar ve çanağın yansıma özelliğini buradan okur. Aynı fikir bir yansımayla elipsin yansıma özelliğini verir. @sec:fdx-eccentricity “eşit uzaklıklar” yerine “sabit bir $e$ oranındaki uzaklıklar” koyar ve eğrilerin $e < 1$ için elips, $e = 1$ için parabol, $e > 1$ için hiperbol olduğunu ispatlar. @sec:fdx-ellipse-hyperbola, Bölüm 4'teki elips ve hiperbollerin $x = \pm\frac{a}{e}$ doğrultmanlarını bulur, @sec:fdx-orbits ise bütün bunları gezegenlere, kuyruklu yıldızlara, fısıltı galerilerine ve teleskoplara uygular. Üç yaygın hata vardır. Öğrenciler doğrultmana uzaklığı dik açıyla değil, eğik bir doğru boyunca ölçer. $y = ax^2$ denkleminin $f = \frac{1}{4a}$ odak uzaklığını $a$'nın kendisiyle karıştırırlar. Bir elipsin doğrultmanlarını $\pm\frac{a}{e}$ yerine odakların bulunduğu $\pm ae$ konumuna yerleştirirler.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir parabolün odağını ve doğrultmanını denkleminden, denklemi de bir odaktan ve bir doğrultmandan bulmak;
2. bir parabole çizilen teğetin eksenle ve odağa giden doğruyla eşit açılar yaptığını ispatlamak ve bunu bir çanak tasarlamak için kullanmak;
3. elips biçimli bir odanın bir odağından çıkan sesin neden öbür odağa ulaştığını açıklamak;
4. bir koniği bir odak, bir doğrultman ve bir $e$ dış merkezliğiyle tanımlamak ve $e$'ye bakarak bunun elips mi, parabol mü, hiperbol mü olduğuna karar vermek;
5. $\frac{x^2}{a^2} \pm \frac{y^2}{b^2} = 1$ denkleminin dış merkezliğini ve doğrultmanlarını bulmak, bir yörüngenin en yakın ve en uzak noktalarını hesaplamak.

## Başlamadan önce

S12'den [[distance-formula|uzaklık formülünü]], bir doğru parçasının [[perpendicular-bisector|orta dikmesini]] ve [[reflection-in-a-line|doğruya göre yansımayı]] bilmeniz gerekir. S7'den [[isosceles-triangle|ikizkenar üçgeni]], S16'dan [[foot-of-perpendicular|dikme ayağını]] ve bir doğrudan yansıyan en kısa yolu bilmeniz gerekir, @exr:iso-heron-reflection. S15'ten [[vertex-form|tepe noktası biçimindeki]] [[parabola|parabolü]] ve [[tangent-to-parabola|parabole teğeti]] bilmeniz gerekir. Bölüm 4'ten, @sec:conic-sections, [[ellipse|elipsi]] ve [[hyperbola|hiperbolü]] ve bunların [[focus-of-conic|odaklarını]], @thm:con-ellipse-equation ve @thm:con-hyperbola-equation formüllerini ve @ex:con-parabola-family örneğindeki $y^2 = 4fx$ denkleminin odağını bilmeniz gerekir.

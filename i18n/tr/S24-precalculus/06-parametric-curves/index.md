---
title: "Zamanda çizilen eğriler: parametrik denklemler"
source: content/S24-precalculus/06-parametric-curves/index.md
source_hash: "cc4aa8bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bisiklet geceleyin düz bir yolda gidiyor ve ön tekerleğinin dış kenarına küçük bir reflektör takılı. Bisiklet geçerken tripoda konmuş bir kamera deklanşörünü açık tutuyor. Tekerleğin yarıçapı 0.35 metre. Reflektör fotoğrafta nasıl bir şekil çizer? Yola değdiği noktalar birbirinden ne kadar uzaktır ve reflektör ne kadar yükselir? Bisiklet sabit hızla giderken reflektör de sabit hızla mı hareket eder?

::: figure fig:pmc-opening {fig=s24-pmc-opening width=0.95}
Yarıçapı 1 olan bir tekerlek kaymadan sağa doğru yuvarlanıyor. Dörtte bir, yarım, dörtte üç ve tam bir tur döndükten sonraki hâlleri gösteriliyor. Dış kenarındaki reflektör en altta başlar ve genişliği $2\pi$, yüksekliği 2 olan bir kemer çizer.
:::

@fig:pmc-opening yolu gösteriyor. Bu yol, @sec:twelve-functions kısmındaki on iki fonksiyondan hiçbirinin grafiği değildir ve bir konik de değildir. Yine de reflektörün her anda nerede olduğunu söylersek tarif etmesi kolaydır. Tekerleğin merkezi bir doğru boyunca ilerler, reflektör merkez etrafında döner ve $t$ anındaki konum bu iki hareketin toplamıdır. Bu eğri bir sikloittir. Bu bölüm eğrileri bu biçimde, ikisi de tek bir $t$ sayısının fonksiyonu olan iki koordinatla tarif eder. $y = f(x)$ denklemi olmayan birçok eğri bu biçimde basitleşir ve eğri boyunca hareketin hesaplayabileceğimiz bir hızı vardır. Bölümün sonunda üç soruyu da cevaplarız. Son cevap bir sürprizdir: tekerleğin üst noktası bisikletin iki katı hızla hareket eder, alt noktası ise o anda durur.

::: note {for=teachers}
@sec:pmc-motion, parametrik eğriyi $t$'nin iki fonksiyonundan oluşan bir çift olarak tanımlar, birini bir tablodan çizer ve bir eğrinin yolundan fazlası olduğunu vurgular. @sec:pmc-eliminate, parametrik denklemleri $x$ ve $y$ cinsinden tek bir denkleme dönüştürür ve bunun eğrinin çizilen kısmını nasıl kaybedebileceğini gösterir. @sec:pmc-cycloid, sikloidi yuvarlanma koşulundan türetir ve tekerleğin içindeki ve dışındaki noktalara bakar. @sec:pmc-lissajous, $x = \sin(at + \varphi)$, $y = \sin(bt)$ eğrilerini inceler ve ne zaman kapandıklarını açıklar. @sec:pmc-speed, türev sözcüğünü kullanmadan, çember, atılan top ve yuvarlanan tekerlek için zaman adımını küçülterek hız vektörlerini hesaplar. Sık yapılan hatalar şunlardır: $t$'yi resim üzerinde bir açı sanmak, $t$'yi yok ettikten sonra $x$ ve $y$'nin değer aralığını unutmak ve yuvarlanma koşulunun radyan istediği yerde derece ile çalışmak. Parametrik eğri çizen grafik yazılımları bu bölümde çok yardımcı olur.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $x = f(t)$, $y = g(t)$ ile verilen bir eğriyi bir tablodan yönüyle birlikte çizmek ve eğrinin verilen bir noktadan geçtiği anları bulmak;
2. parametreyi yok ederek $x$ ve $y$ cinsinden bir denklem bulmak ve bu eğrinin hangi kısmının çizildiğini belirtmek;
3. doğrular, doğru parçaları, çemberler ve elipsler için parametrik denklemler yazmak ve $x = r(t - \sin t)$, $y = r(1 - \cos t)$ sikloidini türetmek;
4. bir Lissajous eğrisinin ne zaman kapandığına karar vermek ve iki frekansının oranını resimden okumak;
5. çember, atılan top ve yuvarlanan tekerlek için, küçülen zaman adımlarından yararlanarak hareket eden bir noktanın hız vektörünü ve hızını bulmak.

## Başlamadan önce

S9'dan [[speed|hız]] ve [[average-speed|ortalama hız]] kavramlarına ihtiyacınız var. S15'ten [[quadratic-function|ikinci dereceden fonksiyon]] ve parabolüne ihtiyacınız var. S19'dan [[radian|radyan]], [[unit-circle|birim çember]], [[trigonometric-function|bir gerçek sayının sinüsü ve kosinüsü]], [[pythagorean-identity|Pisagor özdeşliği]], [[addition-formulas|toplam formülleri]], [[double-angle-formulas|iki kat açı formülleri]], [[periodic-function|periyodik fonksiyonlar]] ve yay uzunluğu hakkındaki @prop:rad-arc-sector gerekir. S23'ten [[position-vector|yer vektörleri]] ve bir doğrunun [[parametric-equations|parametrik denklemleri]] gerekir. Bu kitaptan, @thm:nfo-sinc teoremindeki 0 yakınında $\frac{\sin x}{x}$ ifadesine ve @sec:con-ellipse ile @sec:con-hyperbola kısmındaki elips ve hiperbole ihtiyacınız var.

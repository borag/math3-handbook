---
title: "Kuazi doğrusal denklemler ve Leray-Schauder yöntemi"
source: content/N11-elliptic-equations/11-quasilinear-equations/index.md
source_hash: "86e70df0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinin yarıçapı $1$, ötekininki $2$ olan iki halkayı sabunlu suya daldırın. Onları yatay, birini ötekinin üstünde ve merkezleri düşey bir doğru üzerinde olacak biçimde tutun. Aralarında bir zar asılı durur. Şimdi küçük halkayı yukarı kaldırın. Zar, en çok da küçük halkanın yakınında, dikleşir. $1.317$ yüksekliğinde orada düşeydir. Devam ederseniz hiçbir zar, iki çemberin arasındaki bölge üzerinde bir fonksiyonun grafiği değildir.

::: figure fig:eql-three-films {fig=n11-eql-opening width=0.95}
Yarıçapları $1$ ve $2$ olan iki halka arasındaki zar, eksenden geçen bir düzlemle kesilmiş. (a) Yükseklik $0.8$'dir. (b) Yükseklik $\operatorname{arcosh} 2 = 1.317$'dir ve zar küçük halkada düşeydir. (c) Yükseklik $1.6$'dır. Hâlâ bir zar vardır, ama artık bir grafik değildir. Küçük halkadan daha ince bir boynu vardır.
:::

Zar, eliptik bir denklemin bir çözümünün grafiğidir, ama bu denklemin katsayıları çözüme bağlıdır. Demek ki teoremlerimizin hiçbiri bir çözümün var olduğunu söylemez ve halkalar, var olmayabileceğini gösterir. Bunu ne belirler? Bu bölümün yanıtı tek bir sözcüktür: eğim. $|\nabla u|$ için bir sınır, bir çözüm bilinmeden *önce* bulunabilirse Bölüm 5, 6 ve 9'un teoremleri öteki bütün sınırları verir. O zaman Leray ve Schauder'in bir sabit nokta teoremi sınırları bir çözüme çevirir.

Yuvarlak bir disk üzerinde ya da her yerde dışa doğru eğri olan herhangi bir pürüzsüz bölge üzerinde eğim için sınır vardır. Demek ki böyle bir bölgenin sınırı üzerindeki her pürüzsüz tel, grafik olan yalnız bir zar taşır. Halkada iç çember yanlış yöne eğridir ve orada eğimin sınırı yoktur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- minimal yüzey denklemini iki biçimde yazmak ve iki halka arasındaki bir zar için çözmek;
- kuazi doğrusal bir denklemin iki çözümünü karşılaştırmak;
- Leray-Schauder teoremiyle a priori bir sınırı bir çözüme çevirmek;
- eğim sınırını sınırdaki düzlemlerden bulmak ve onu ötelemelerle içeriye taşımak;
- De Giorgi, Nash ve Moser teoreminin gradyanın Hölder sınırını nasıl verdiğini açıklamak;
- minimal yüzey denklemi için Dirichlet probleminin düzgün dışbükey bir bölge üzerinde çözülebilir olduğunu ispatlamak;
- kuazi doğrusal bir problemin çözümünün olmayabilmesi için iki neden vermek;
- Newton yöntemiyle bir zar hesaplamak ve hiçbir çözümün var olmadığını sayılarda görmek.

## Ön koşullar

N7'den: Schauder sabit nokta teoremi (@thm:fred-schauder-fixed-point). Bölüm 1'den: sınır değeri sıfır olan fonksiyonlar (@prop:esb-zero-boundary). Bölüm 2'den: gömme teoremi (@thm:esm-embedding) ve yuvarlar üzerinde Poincaré eşitsizliği (@cor:esm-sobolev-poincare). Bölüm 4'ten: sınırı düzleştiren dönüşüm (@eq:edq-flatten). Bölüm 5'ten: zayıf ve güçlü maksimum ilkesi (@thm:emx-weak, @thm:emx-strong). Bölüm 6'dan: Hölder uzaylarında kompaktlık (@prop:esc-compact), Campanato'nun karakterizasyonu (@thm:esc-campanato), çözülebilirlik (@thm:esc-solvability) ve yüksek mertebeden türevler (@thm:esc-higher). Bölüm 9'dan: @lem:edg-caccioppoli ve De Giorgi-Nash-Moser teoremi (@thm:edg-holder).

$U$ her zaman $\mathbb{R}^n$'nin sınırlı açık bir alt kümesidir ve $g$ sınır fonksiyonudur. $W = \sqrt{1 + |\nabla u|^2}$ yazarız. Bölüm 9'daki gibi $G$ bir enerji yoğunluğu, yani gradyanın bir fonksiyonudur. $|M|$, bir $M$ matrisinin operatör normudur. Sınırı $C^\infty$ sınıfından olan bir kümeye *pürüzsüz* denir ve $C^\infty(\bar U)$, her mertebeden türevleri $\bar U$ üzerinde sürekli olan fonksiyonların uzayıdır.

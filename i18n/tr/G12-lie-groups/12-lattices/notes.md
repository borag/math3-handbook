---
title: "Notlar"
source: content/G12-lie-groups/12-lattices/notes.md
source_hash: "6e91923f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

İndirgeme Lie gruplarından daha eskidir. Kuadratik formlarla başladı: bir kafesin bir $v_1, \dots, v_n$ tabanı $\sum_{i,j} \langle v_i, v_j \rangle x_ix_j$ formunu verir ve iyi bir taban küçük katsayılar verir. Lagrange ve Gauss iki değişkeni, Hermite 1850 dolaylarında $n$ değişkeni ele aldı [@hermite1851]. Minkowski, nokta kafeslerini ve dışbükey cisimleri bir kitabın, sayılar geometrisinin konusu yaptı [@minkowski1896]. [@cassels1997] kitabı ve bu el kitabının T2 cildi oradan devam eder.

1945'te Siegel ortalama değer teoremini ispatladı [@siegel1945b] ve bir yıl sonra Mahler, ölçütünü içeren makaleyi yayımladı [@mahler1946]. Macbeath ve Rogers 1958'de ortalama değer teoremine geri döndü [@macbeathrogers1958]. 1962'de Borel ve Harish-Chandra, $\mathbb{Q}$ üzerindeki yarı basit bir grubun tam sayı noktalarının bir kafes olduğunu ispatladı [@borelharishchandra1962]. Onlar ve aynı yıl Mostow ile Tamagawa [@mostowtamagawa1962], Godement'in sanı olarak ileri sürmüş olduğu kompaktlık ölçütünü ispatladı. @thm:mahl-siegel ve @thm:mahl-mahler teoremlerinde alışılmış modern sırayı izledik: önce tabanların indirgenmesi, sonra ölçüt.

## Yakın dönem çalışmaları

$X_n$ uzayı bugün sayı teorisinin başlıca araçlarından biridir, çünkü tam sayılar hakkındaki sorular yörüngeler hakkında sorulara dönüşür. Oppenheim, en az üç değişkenli, dejenere olmayan belirsiz bir kuadratik formun, rasyonel katsayılı bir formun katı olmadıkça, tam sayı noktalarında sıfırdan farklı, istenildiği kadar küçük değerler aldığı sanısını ileri sürdü. Margulis bunu, $SO(2, 1)$'in $X_3$'teki yörüngelerini inceleyerek ispatladı [@margulis1989]. @lem:mahl-closed-orbit istisnai durumdur: katsayıları tam sayı olan bir form için yörünge kapalıdır.

Kısım 12.8'in aynı anda iki sayı için bir benzeri vardır. Littlewood sanısı, bütün gerçek $\alpha$ ve $\beta$ için $\inf_q q\,\lVert q\alpha \rVert\,\lVert q\beta \rVert = 0$ olduğunu söyler. Bu, $X_3$'te bir köşegen matrisler grubunun yörüngeleri hakkında bir ifadedir. Einsiedler, Katok ve Lindenstrauss, $(\alpha, \beta)$ istisnalarının kümesinin Hausdorff boyutunun $0$ olduğunu ispatladı [@einsiedlerkatoklindenstrauss2006]. Sanının kendisi çözülmemiştir. Kötü yaklaşılabilir sayılar ise seyrek değildir: Hausdorff boyutu tam olan bir küme oluştururlar. Dani, Schmidt'in matrisler için bu türden bir teoremini, sınırlı yörüngelerin büyük bir küme olduğunu göstermek için kullandı [@dani1985].

## Başka kitaplar

Lie gruplarındaki kafesler üzerine standart kitap [@raghunathan1972]'dir ve [@margulis1991] yarı basit grupları ele alır. [@einsiedlerward2011], $X_2$ ve $\mathrm{Heis}/\Gamma$ uzaylarını ergodik teoride kullanır; sürekli kesirler üzerine bir bölümü ve jeodezik akış üzerine bir bölümü vardır. $\mathcal{F}$'nin hiperbolik geometrisi G2 cildinin, $X_n$ üzerindeki akışlar X8 cildinin konusudur.

Mathlib'de $\mathcal{F}$ bölgesi `ModularGroup.fd` olarak, @thm:mahl-modular teoreminin 1. maddesi `ModularGroup.exists_smul_mem_fd` olarak vardır [@mathlib2026]. Bir alt grubun eş hacmi `MeasureTheory.covolume` olarak vardır. Siegel kümeleri, Mahler ölçütü ve Siegel ortalama değer teoremi yoktur.

---
title: "Notlar"
source: content/N7-functional-analysis/08-spectrum/notes.md
source_hash: "4fdaadc6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert 1906'da, integral denklemleri üzerine dördüncü bildirisinde, sonsuz çoklukta değişkenli kuadratik formları inceledi [@hilbert1906]. Spektrumlarını bir nokta spektrumuna ve bir sürekli spektruma ayırdı; bunlar, Kısım 8.3'ün parçalarından, $M$ çarpma operatörünün gösterdikleridir. Riesz, kompakt $K$ için $x - K x = y$ denklemlerini bir operatörün normuyla inceledi [@riesz1918].

Toeplitz 1918'de bir matrisin sayısal değer kümesini tanımladı ve sınırının dışbükey olduğunu ispatladı [@toeplitz1918]. Hausdorff 1919'da sayısal değer kümesinin dışbükey olduğunun ispatını tamamladı [@hausdorff1919]. Von Neumann 1930'da soyut bir Hilbert uzayının aksiyomlarını verdi ve öz-eşlenik operatörlerin, sınırsız olanları da içeren spektral teorisini bunun üzerine kurdu [@vonneumann1930].

Gelfand 1941'de karmaşık normlu bir halkanın her elemanının spektrumunun boş olmadığını ve spektral yarıçapın $\lVert a^n \rVert^{1/n}$'nin limiti olduğunu ispatladı [@gelfand1941]. Rickart 1958'de spektrumun boş olmadığına, karmaşık fonksiyonlar teorisini kullanmayan, elemanter bir ispat verdi [@rickart1958]. Beurling 1949'da kaydırmanın Hardy uzayı üzerindeki değişmez alt uzaylarını betimledi [@beurling1949].

## Buradan nereye

Bölüm 9, kompakt bir operatörün spektrumunun sayılabilir olduğunu, $0$'dan başka yığılma noktası olmadığını ve $0$'dan farklı her noktasının bir özdeğer olduğunu gösterir. Bölüm 10, @thm:sptr-self-adjoint ve @prop:sptr-numerical-norm ile, $\lVert T \rVert$'nin ya da $- \lVert T \rVert$'nin kompakt öz-eşlenik bir $T$ operatörünün özdeğeri olduğunu gösterir; bu, spektral teoremin ilk adımıdır. Bölüm 11, Kısım 8.4 ve 8.5'in ispatlarını bir Banach cebirinde yineler ve Gelfand'ın bunların üzerine kurulan teorisi, Fourier serileri üzerine Wiener lemmasını ispatlar.

## Başka kitaplar

[@brezis2011, Bölüm 6] sınırlı bir operatörün spektrumunu, öz-eşlenik bir operatörün, kuadratik formunun en küçük değeri ile en büyük değeri arasındaki spektrumunu ve kompakt öz-eşlenik operatörler için spektral teoremi işler.

Mathlib'de Hilbert uzayları arasındaki sınırlı bir operatörün eşleniği `ContinuousLinearMap.adjoint`'tir [@mathlib2026]. Bir cebirin bir elemanının spektrumu `spectrum`'dur; `resolventSet` ve `resolvent` de vardır. Spektrum `spectrum.isCompact` gereğince kompakttır ve `spectrum.subset_closedBall_norm` gereğince $\lVert a \rVert$ yarıçaplı kapalı diskin içindedir. Rezolventin türevi `spectrum.hasDerivAt_resolvent_const_left`'tir. Karmaşık bir Banach cebirinde spektrum, Kısım 8.7'deki gibi Liouville teoremiyle ispatlanan `spectrum.nonempty` gereğince boş değildir. Spektral yarıçap `spectralRadius`, Gelfand formülü ise `spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius`'tur. Bir Hilbert uzayı üzerindeki öz-eşlenik bir operatör gibi, bir C*-cebirinin öz-eşlenik bir elemanı için `IsSelfAdjoint.mem_spectrum_eq_re`, spektrumun noktalarının gerçek olduğunu söyler.

---
title: İzoperimetrik eşitsizlik
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/index.md
source_hash: "9ef71990"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırı aynı uzunlukta olan bütün düzlem şekilleri arasında en büyük alan diskinkidir. Aynı hacimdeki bütün cisimler arasında en küçük yüzey yuvarınkidir. @fig:isop-opening uzunlukları aynı olan beş şekli gösteriyor. Bu bölüm teoremi $\mathbb{R}^n$ içindeki bütün ölçülebilir kümeler için ispatlar ve yalnızca yuvarların en iyi olduğunu gösterir.

::: figure fig:isop-opening {fig=n20-isop-opening width=0.95}
Dört düzgün çokgen ve bir disk. Her sınırın uzunluğu $2\pi$'dir. Sayılar alanlardır ve diskin $\pi = 3.142$ olan alanına doğru büyürler.
:::

Birkaç ispat vardır ve her birinin başka kullanımları da vardır. Simetrizasyon bir kümeyi adım adım daha düzenli yapar. İki küme arasındaki bir dönüşüm, eşitsizliği aritmetik ortalama ile geometrik ortalama arasındaki eşitsizliğe indirger. Kümelerin toplamları onu bir türev olarak verir. Teoremden, Sobolev'in bir eşitsizliğindeki en iyi sabiti ve bir davulun en iyi şeklini elde ederiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümeyi bir yönde simetrikleştirmek ve iki çevreyi karşılaştırmak;
- iki yoğunluk arasındaki Knothe dönüşümünü hesaplamak;
- izoperimetrik eşitsizliği en iyi sabitle ispatlamak ve eşitliğin sağlandığı bütün kümeleri bulmak;
- Brunn ve Minkowski'nin eşitsizliği ile Prékopa ve Leindler'in eşitsizliğini ispatlamak;
- koalan formülüyle, kümeler için bir eşitsizlikten fonksiyonlar için bir eşitsizliğe geçmek;
- bir fonksiyonu simetrik yeniden düzenlemesiyle karşılaştırmak ve Faber ile Krahn'ın eşitsizliğini ispatlamak;
- çevrenin birinci varyasyonunu, hacim üzerinde bir kısıt varken ve yokken hesaplamak;
- yöne bağlı bir çevre için en iyi şekli bulmak;
- çokgenlerin simetrizasyonlarını ve bir çokgenin birinci özdeğerini hesaplamak.

## Ön koşullar

N6'dan: Tonelli teoremi ve katmanlı pasta formülü (@thm:fub-tonelli, @prop:fub-layer-cake), yakınsaklık teoremleri (@thm:mct-monotone, @thm:mct-dominated, @thm:mct-fatou), Hölder eşitsizliği (@thm:lsp-holder) ve kutupsal koordinatlar (@thm:cvar-polar). N2'den: ortalamalar eşitsizliği (@prop:lag-am-gm). N3'ten: ters fonksiyon teoremi ve kapalı fonksiyon teoremi (@thm:bder-inverse-function, @thm:bder-implicit-function). N11'den: Sobolev uzayları (@def:esb-sobolev-space, @prop:esb-local-approximation, @thm:esb-complete) ve özdeğerler (@thm:eei-spectrum). N7'den: zayıf limitler (@thm:wtop-reflexive-ball, @cor:wtop-lower-semicontinuous).

Bölüm 1'den: bir vektör ölçüsünün toplam değişimi (@thm:hcov-vector-riesz). Bölüm 3'ten: düzey kümeleri ve tüpler (@prop:arco-level-sets, @prop:arco-tubes). Bölüm 6'dan: çevre ve yarı sürekliliği (@def:fper-perimeter, @prop:fper-semicontinuous), bir kümeye yakın pürüzsüz kümeler (@cor:fper-smooth-sets), koalan formülü (@thm:fper-coarea) ve yapı teoremi (@thm:fper-degiorgi).

Gösterim Bölüm 6'daki gibidir. Özellikle $|E|$ hacim, $P(E)$ çevre, $\nu_E$ indirgenmiş sınır $\partial^*E$ üzerindeki dış normal, $\rho_\varepsilon$ ise bir yumuşatıcıdır. Bu bölümde, metnin başka türlü söylediği yerler dışında, $n \ge 2$'dir. Birim yuvarın sınırının alanı $n \omega_n$'dir, dolayısıyla $P(B(x, r)) = n \omega_n r^{n-1}$ olur.

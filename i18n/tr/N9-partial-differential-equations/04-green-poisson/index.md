---
title: "Green fonksiyonları ve Poisson formülü"
source: content/N9-partial-differential-equations/04-green-poisson/index.md
source_hash: "c5f95633"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yarıçapı $1$ olan içi dolu bir yuvarın yüzeyinin üst yarısı $1$ sıcaklığında, alt yarısı $0$ sıcaklığında tutuluyor. Uzun bir süre sonra içerideki sıcaklık durağandır. Simetri gereğince merkezde $\frac12$'dir. Eksen üzerinde, merkez ile sıcak kutbun tam ortasındaki nokta ne kadar sıcaktır? $0.8292$'dir ve bu sayıyı tek satırlık bir formül verir. @fig:pgn-hemisphere bütün yuvarı gösteriyor.

::: figure fig:pgn-hemisphere {fig=n9-pgn-hemisphere width=0.55}
Yüzeyinin üst yarısı $1$'de, alt yarısı $0$'da olan yuvarın ekseninden geçen bir kesit. Eğriler, sıcaklığı eşit olan noktaları birleştirir. Eksen üzerinde $\frac12$ yüksekliğinde sıcaklık $0.8292$'dir.
:::

Bölüm 3, Dirichlet probleminin en çok bir çözümü olduğunu gösterdi. Bir çözümün var olduğunu göstermedi. Bu bölüm çözümler bulur. Tek bir fonksiyondan, bir nokta yükün potansiyelinden başlar. Nokta yüklerin toplamları $-\Delta u = f$ denklemini bütün uzayda çözer. Bir bölgenin dışına özenle yerleştirilen ikinci bir yük, potansiyeli sınırda sıfır yapar. Yarı uzay ve yuvar için bu yükün yeri bilinir ve bu, çözüm için bir integral verir.

Genel bir bölge için formül yoktur. O zaman Perron yöntemi, çözümü, verilerin altında kalan bütün alt harmonik fonksiyonların en büyüğü olarak kurar. Sonuç her zaman harmoniktir, ama verilen sınır değerlerini almayabilir. Bölümün son parçası bunları ne zaman aldığını ortaya çıkarır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{R}^n$'de $-\Delta u = f$ denklemini Newton potansiyeliyle çözmek;
- bir fonksiyonu Laplasyeni ve sınırdaki değerleri ve normal türevi cinsinden yazmak;
- bir yarı uzayın, bir çeyrek düzlemin ve bir yuvarın Green fonksiyonunu görüntüler yöntemiyle bulmak;
- bir yuvarda Dirichlet problemini her sürekli sınır fonksiyonu için çözmek;
- pozitif bir harmonik fonksiyonun değerlerini en iyi sabitlerle karşılaştırmak;
- bir kürenin dışındaki bir problemi içindeki bir probleme dönüştürmek;
- sınır noktaları düzenli olan her sınırlı bölgede Dirichlet probleminin bir çözümü olduğunu ispatlamak;
- çözümü olmayan bir bölge ve veriler vermek;
- bir Green fonksiyonunu, bölgenin dışına yerleştirilen yüklerle, hata için bir sınırla birlikte hesaplamak.

## Ön koşullar

Bölüm 3'ten ortalama değer özelliği, maksimum ilkesi ve Harnack ilkesi (@thm:plp-mean-value, @thm:plp-strong-maximum, @cor:plp-harnack-principle) gerekir. @sec:pgn-perron ayrıca alt harmonik fonksiyonları ve onların yükseltmelerini (@def:plp-subharmonic, @prop:plp-lift) gerektirir. N6'dan kutupsal koordinatlar, baskın yakınsaklık ve parametreli bir integralin türevi (@thm:cvar-polar, @thm:mct-dominated, @thm:mct-parameter-derivative) gerekir. N4'te adi denklemlerin Green fonksiyonları vardır (@thm:bvp-green). N5'te diskteki Poisson integrali vardır (@thm:harm-dirichlet-disc). Bunlar örnek olarak kullanılır ve hiçbir ispat onlara dayanmaz.

$U$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'de boştan farklı bir açık küme, $\partial U$ onun sınırı ve $\nu$ dışa doğru birim normaldir. $\omega_n$ birim yuvarın hacmidir, dolayısıyla birim kürenin alanı $n\omega_n$'dir. $M_u(x, r)$, $u$'nun $\partial B(x, r)$ küresi üzerindeki ortalamasıdır (@def:plp-spherical-mean). Fonksiyonlar gerçek değerlidir.

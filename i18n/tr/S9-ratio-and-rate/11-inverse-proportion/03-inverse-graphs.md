---
title: Ters orantının grafikleri
source: content/S9-ratio-and-rate/11-inverse-proportion/03-inverse-graphs.md
source_hash: "0aaa88b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 9'da doğru orantının grafiği, $(0, 0)$ noktasından geçen bir doğruydu. Boyacıların grafiği nasıl görünür? Önce bir tablo yapın. Çit için 24 saatlik boyama gerekir, bu yüzden her boyacı sayısı için saat sayısı $24 \div$ (boyacı sayısı) olur.

| Boyacı $x$ | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Saat $y$ | 24 | 12 | 8 | 6 | 4 | 3 | 2 | 1 |

Her sütun bir ızgara üzerinde bir $(x, y)$ noktasıdır: boyacılar yatay eksende, saatler düşey eksendedir. @fig:ivp-graph sekiz noktayı gösteriyor.

::: figure fig:ivp-graph {fig=s9-ivp-graph width=0.85}
Boyacıların tablosundaki noktalar. Her noktada $x \times y = 24$ olur. Düzgün bir eğri bu noktalardan geçer. Solda dik biçimde iner, sağda yataylaşır ve hiçbir eksene değmez.
:::

## Tablodan çizim

::: example ex:ivp-plot-steps (Bir ters orantıyı çizin)
$x$ ve $y$ nicelikleri $x \times y = 12$ olacak biçimde ters orantılıdır. $x$ için 1'den 12'ye kadar grafiği çizin.

Adım 1. 12'yi bölen $x$ değerlerini seçin: 1, 2, 3, 4, 6 ve 12.

Adım 2. Her $y$ değerini $y = 12 \div x$ ile bulun: 12, 6, 4, 3, 2 ve 1.

Adım 3. Her çifti kontrol edin: $1 \times 12$, $2 \times 6$, $3 \times 4$, $4 \times 3$, $6 \times 2$ ve $12 \times 1$ işlemlerinin hepsi 12'dir.

Adım 4. Eksenleri çizin. Her eksendeki en büyük değer 12'dir, bu yüzden iki ekseni de 0'dan 12'ye kadar işaretleyin.

Adım 5. $(1, 12)$, $(2, 6)$, $(3, 4)$, $(4, 3)$, $(6, 2)$ ve $(12, 1)$ olmak üzere altı noktayı işaretleyin.

Adım 6. Nicelikler noktalar arasındaki değerleri alabiliyorsa noktaları düzgün bir eğriyle birleştirin. Cetvel kullanmayın.
:::

Adım 6'da hikâyeyi düşünün. Bir süre ya da bir hız 2.5 veya 7.2 olabilir, bu yüzden eğrinin noktalar arasında bir anlamı vardır. Boyacı sayısı ise bir doğal sayı olmalıdır. Boyacılarda hikâyeyi noktalar anlatır, eğri yalnızca gözümüze yardım eder.

## Eğrinin altındaki dikdörtgenler

Grafiğin her $(x, y)$ noktası, bir köşesi $(0, 0)$ noktasında olan bir dikdörtgenin köşesidir. Genişliği $x$, yüksekliği $y$'dir. Dolayısıyla alanı $x \times y$ olur ve bu, sabit çarpımdır. @fig:ivp-rects boyacılar için bu dikdörtgenlerden üçünü gösteriyor.

::: figure fig:ivp-rects {fig=s9-ivp-rects width=1}
$x \times y = 24$ eğrisi üzerindeki üç nokta ve her birinin $(0, 0)$ noktasından çizilen dikdörtgeni. (a) 2'ye 12. (b) 4'e 6. (c) 8'e 3. Dikdörtgenlerin biçimleri farklıdır, alanları aynıdır: 24.
:::

Bu, @sec:constant-product kısmındaki alan modelinin ızgara üzerine çizilmiş hâlidir. Uzun ve ince bir dikdörtgenle geniş ve basık bir dikdörtgenin alanı aynı olabilir. Köşe eğri boyunca sağa gittikçe dikdörtgen genişler ve basıklaşır, alanı ise 24 kalır.

## Eğri eksenlerle hiç kesişmez

::: proposition prop:ivp-no-axis (Grafik eksenlerden uzak durur)
$x$ ve $y$, sabit çarpımı $c$ olan ters orantılı nicelikler olsun. O hâlde grafiğin hiçbir noktası bir eksen üzerinde değildir ve grafik bir doğru değildir.
:::

::: proof
Düşey eksendeki bir noktada $x = 0$ olur. O zaman $y$ ne olursa olsun $x \times y = 0 \times y = 0$ olur. Oysa çarpım $c$ olmalıdır ve $x$ ile $y$ sıfırdan büyük olduğu için $c$ sıfırdan büyüktür. Bu yüzden grafiğin hiçbir noktasında $x = 0$ değildir. Aynı biçimde, $y = 0$ olan bir noktada çarpım 0 olur, bu yüzden grafiğin hiçbir noktası yatay eksen üzerinde değildir.

Şimdi grafiğin üç noktasını alın: $(1, c)$, $(2, c \div 2)$ ve $(4, c \div 4)$. Birinci noktadan ikinciye $x$ 1 artar ve $y$ de $c \div 2$ azalır. İkinci noktadan üçüncüye $x$ 2 artar, yani öncekinin iki katı kadar. Bir doğru üzerinde $y$ bu kez $2 \times (c \div 2) = c$ azalırdı. Oysa $y$ yalnızca $c \div 2 - c \div 4 = c \div 4$ azalır. Demek ki üç nokta aynı doğru üzerinde değildir.
:::

Birinci kısmı hikâyede de görebilirsiniz. Sıfır boyacı çiti hiçbir zaman boyamaz, bu yüzden $x = 0$ için bir nokta yoktur. Hiçbir boyacı ekibi de 0 saatte işi bitirmez. Boyacı sayısı arttıkça süre gitgide küçülür ama hiçbir zaman 0 olmaz. Eğri yatay eksene gitgide yaklaşır ve ona hiç değmez.

## Doğru ve ters orantı yan yana

@fig:ivp-two-graphs iki grafik türünü yan yana gösteriyor. Aşağıdaki tablo farkları veriyor.

::: figure fig:ivp-two-graphs {fig=s9-ivp-two-graphs width=1}
İki grafik. (a) Bir doğru orantı, $y = 2 \times x$: $(0, 0)$ noktasından geçen ve yükselen bir doğru. (b) Bir ters orantı, $y = 12 \div x$: alçalan ve eksenlerle kesişmeyen bir eğri.
:::

| | Doğru orantı | Ters orantı |
| --- | --- | --- |
| Aynı kalan | $y \div x$ | $x \times y$ |
| $x$ arttıkça $y$ | artar | küçülür |
| Grafiğin biçimi | bir doğru | bir eğri |
| $(0, 0)$'dan geçer mi? | evet | hayır, hiçbir eksenle kesişmez |

::: example ex:ivp-line-down (Ters orantılı olmayan bir durum: alçalan bir doğru)
@fig:ivp-tank içindeki depoda kalan su da zaman arttıkça azalır. Ama noktaları bir doğru üzerindedir ve bu doğru iki eksenle de kesişir: musluk açıldığında $(0, 60)$ noktasında, depo boşaldığında $(6, 0)$ noktasında. Alçalan bir grafik her zaman ters orantı değildir. Noktalar bir doğru üzerindeyse ya da grafik bir eksenle buluşuyorsa nicelikler ters orantılı değildir.
:::

::: pitfall pit:ivp-ruler (Noktaları cetvelle birleştirmek)
Kim $(1, 12)$, $(2, 6)$ ve $(4, 3)$ noktalarını işaretler ve $(1, 12)$ ile $(4, 3)$ noktalarını tek bir doğruyla birleştirir. Sonra $x = 2$ değerini kendi doğrusundan okur ve 6 yerine 9 bulur. Ters orantının grafiği kıvrılır. Birbirinden uzak iki nokta arasında eğri, doğrunun altında kalır. Daha çok nokta işaretleyin ve düzgün bir eğri çizin.
:::

::: check chk:ivp-graphs
1. $x$ ve $y$ nicelikleri $x \times y = 36$ olacak biçimde ters orantılıdır. $x = 1, 2, 3, 4, 6, 9, 12, 18$ ve $36$ için bir tablo yapın ve noktaları işaretleyin.
2. Sam şöyle diyor: “Ters orantı grafiğim $(0, 10)$ noktasından geçiyor.” Bunun neden doğru olamayacağını açıklayın.
3. Aşağıdaki noktalardan hangileri $x \times y = 18$ eğrisi üzerindedir: $(2, 9)$, $(3, 5)$, $(6, 3)$, $(9, 2)$, $(18, 0)$?
:::

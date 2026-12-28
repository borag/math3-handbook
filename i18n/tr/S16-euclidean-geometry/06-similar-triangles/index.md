---
title: Benzer üçgenler ve temel orantı teoremi
source: content/S16-euclidean-geometry/06-similar-triangles/index.md
source_hash: "15aa1c10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eski bir hikâyeye göre Miletli Tales, Büyük Piramit'in yüksekliğini tırmanmadan ölçmüştü. Kuma bir çubuğu dik olarak dikti ve bekledi. Çubuğun gölgesi çubuk kadar uzun olunca piramidin gölgesini ölçtü. O anda piramidin gölgesi, tabanın merkezinden ölçülürse, piramidin yüksekliği kadardı (@fig:smr-opening). Eski kayıtlar, Tales'in merkeze nasıl ulaştığını söylemez. Hikâyenin daha sonraki bir anlatımı günün herhangi bir saatinde işe yarar: piramidin yüksekliğinin gölgesine oranı, çubuğun yüksekliğinin gölgesine oranına eşittir.

::: figure fig:smr-opening {fig=s16-smr-opening width=0.83}
Güneş ışınları paraleldir. $H$ yüksekliğindeki piramit, tabanının merkezinden ölçülen $L$ gölgesini, $h$ yüksekliğindeki çubuk ise aynı anda $\ell$ gölgesini oluşturur. O zaman $H : L = h : \ell$ olur.
:::

Bu neden işe yarıyor? Kesikli çizilen iki ışın paraleldir ve piramit ile çubuk zemine dik durur. Bu yüzden iki dik üçgenin açıları eşittir ve hikâye, kenarlarının bu durumda aynı oranda olduğunu öne sürer. S12, Bölüm 6'da benzer şekilleri büyütmeler olarak tanıdınız ve bu özelliği kullandınız. Bu bölümde onu ispatlıyoruz.

Her şey temel orantı teoremine dayanır: bir üçgenin bir kenarına paralel olan doğru, öbür iki kenarı aynı oranda keser. Bölüm 5'teki, kesenler üzerindeki eşit parçalar teoremi, oran bir kesir olduğunda bu sonucu verir. Kısım 1 bunu her oran için üçgenlerin alanlarıyla ispatlar. Kısım 2, 3 ve 4 karşıtını ispatlar, benzer üçgenleri tanımlar ve AA, KAK ve KKK benzerlik kurallarını ispatlar. Kısım 5 yükseklik ve uzaklık ölçer ve açıortay teoremini ispatlar. Kısım 6, alanların oranının benzerlik oranının karesine eşit olduğunu gösterir.

Bu bölümden itibaren ispatların çoğu cümlelerle yazılır. Her cümlenin gerekçesi yine içindedir ve isterseniz onu iki sütunlu bir ispata çevirebilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. temel orantı teoremini ve karşıtını ifade etmek, ispatlamak ve uzunlukları bulmak için kullanmak;
2. bir doğru parçasını cetvel ve pergelle verilen bir oranda bölmek;
3. iki üçgenin benzer olmasının ne demek olduğunu söylemek, köşelerin eşlemesini ve benzerlik oranını adlandırmak;
4. iki üçgenin benzer olduğunu AA, KAK ya da KKK ile ispatlamak, KKA'nın ve öbür çokgenlerde eşit açıların neden bir benzerlik kuralı olmadığını açıklamak;
5. benzer üçgenlerle yükseklikleri ve uzaklıkları bulmak ve açıortay teoremini ispatlamak;
6. benzer üçgenlerin alanlarının $k^2$ oranında olduğunu ispatlamak.

## Başlamadan önce

Bu kitaptan cetvel aksiyomuna (@def:prf-axiom-ruler) ihtiyacınız var. Eş üçgenler için KAK, AKA ve KKK kurallarına (@def:cgr-axiom-sas, @thm:cgr-asa ve @thm:cgr-sss), paralel doğrulardaki açılara (@thm:pll-parallel-alternate) ve iç açılar toplamının sonuçlarına (@cor:pll-angle-facts) ihtiyacınız var. Bölüm 4'ten eşit açıların eşit kenarlar verdiğini (@thm:iso-converse), Bölüm 5'ten paralelkenarın özelliklerini (@thm:pgm-properties) ve kesenler üzerindeki eşit parçalar teoremini (@thm:pgm-equal-intercepts) bilmeniz gerekir. S7, Bölüm 7'den bir üçgenin alanını, yani tabanla yüksekliğin çarpımının yarısını bilmelisiniz. S9'dan oranları ve orantıları bilmelisiniz.

::: note {for=teachers}
Bölüm tek bir teoreme, temel orantı teoremine (@thm:smr-intercept) dayanır. Onu Öklid'in yaptığı gibi, üçgenlerin alanları ve S7, Bölüm 7'deki formülle ispatlarız. Bölüm 10 bu formülü alan aksiyomlarından ispatlar, bu yüzden sıralama güvenlidir. @rem:smr-not-fractions, neden Bölüm 5'teki eşit parçalarla yapılan ispatta durmadığımızı açıklar: o ispat yalnızca kesir olan oranları kapsar. Benzer üçgenler için üç kuralın hepsi tek bir yöntem kullanır: küçük üçgenin bir kopyası, ortak bir köşede büyük üçgenin içine yerleştirilir. Bunu @thm:smr-aa içinde bir kez izleyen öğrenciler, @thm:smr-sas ve @thm:smr-sss ispatlarını çoğu kez kendileri yazabilir. En sık yapılan hatalar köşelerin yanlış eşlenmesi (@pit:smr-matching) ve üçüncü kenar için $AD : AB$ yerine $AD : DB$ oranının alınmasıdır (@pit:smr-wrong-ratio). Kısım 5, bir metrelik çubuk ve bir şerit metreyle açık havada yapılacak bir derse uygundur.
:::

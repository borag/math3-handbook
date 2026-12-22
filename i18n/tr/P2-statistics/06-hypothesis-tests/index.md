---
title: "Hipotez testleri ve p-değerleri"
source: content/P2-statistics/06-hypothesis-tests/index.md
source_hash: "1101d248"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Student'in uyku çalışmasında on hasta ikinci ilaçla birinci ilaca göre ortalama 1.58 saat daha fazla uyudu (@ex:desc-sleep-data). Bölüm 5 bu ortalamayı $[0.70, 2.46]$ saatlik aralığa dönüştürdü. Bir doktor daha dar bir soru sorabilir: hiç etki var mı, yoksa iki ilaç aynı etkiyi gösterirken şans 1.58 saatlik bir ortalama kazanç verebilir mi? Hipotez testi bu soruyu, veriler görülmeden önce belirlenen bir kuralla yanıtlar.

::: figure fig:hyt-opening {fig=p2-hyt-opening width=1}
Bir $Z$ test istatistiğinin sıfır hipotezi altındaki dağılımı $\mathcal N(0, 1)$ ve bir alternatif altındaki dağılımı $\mathcal N(2.5, 1)$. Test, $Z > 1.645$ olduğunda sıfır hipotezini reddeder. Koyu alan 0.05, doğru bir sıfır hipotezini reddetme şansıdır; açık alan 0.196, alternatifi gözden kaçırma şansıdır.
:::

Bir test, veriler sıfır hipotezi altında olasılığı düşük bir bölgeye düştüğünde sıfır hipotezini reddeder. Test iki şekilde yanılabilir ve @fig:hyt-opening ikisini de alan olarak gösterir. Bu bölüm bir alanı küçük tutar ve diğerini olabildiğince küçültür.

S22 testlerle bir okul yöntemi olarak tanışmıştı. Bu bölüm, yöntemin kullandığı olguları ispatlar. Sıfır hipotezi doğru olduğunda p-değeri neden düzgündür? $t$ testi, normal bir ortalama için neden doğru testtir? Ki-kare testinin serbestlik derecesi nereden gelir?

Bölüm, bir testin parçaları ve iki hatasıyla (@sec:hyt-logic) ve p-değerleriyle (@sec:hyt-p-values) başlar. Neyman-Pearson lemması, bir dağılımın başka bir dağılıma karşı en iyi testini bulur (@sec:hyt-neyman-pearson) ve monoton olabilirlik oranı bunu tek yönlü hipotezlere genişletir (@sec:hyt-ump). Normal veriler için testler bunu izler (@sec:hyt-t-tests). Diğer modeller için olabilirlik oranı, limit dağılımı ki-kare olan bir test verir (@sec:hyt-likelihood-ratio); Pearson'ın sayım testleri bunun bir örneğidir (@sec:hyt-chi-squared). Son kısım testleri Bölüm 5'teki aralıklara bağlar ve birçok testi aynı anda ele alır (@sec:hyt-duality).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir problemin sıfır hipotezini ve alternatifini belirtmek, bir testin büyüklüğünü ve güç fonksiyonunu vermek;
- bir p-değeri hesaplamak, neyi ölçtüğünü ve neyi ölçmediğini söylemek;
- Neyman-Pearson lemmasını ispatlamak ve tek yönlü bir hipotezin düzgün en güçlü testini bulmak için monoton olabilirlik oranını kullanmak;
- tek örneklem, eşleştirilmiş ve iki örneklem $t$ testlerini, Welch testini ve $F$ testini uygulamak ve $t$ testinin gücünü Go'da hesaplamak;
- bir olabilirlik oranı testi kurmak ve yaklaşık düzeyini bulmak için Wilks teoremini kullanmak;
- bir modelin uyumunu ve iki faktörün bağımsızlığını Pearson istatistiğiyle test etmek;
- bir testi güven kümesine, güven kümesini teste dönüştürmek; birçok test arasında herhangi bir yanlış reddin şansını Holm yöntemiyle denetlemek.

## Ön koşullar

Binom, Poisson ve normal dağılımları (@def:binomial, @def:poisson, @def:normal-law) ile dağılım fonksiyonunu ve kantil dönüşümünü (@def:distribution-function, @thm:quantile-transform) bilmeniz gerekir. Ayrıca birleşim sınırını (@thm:union-bound), merkezî limit teoremini (@thm:clt) ve bir sayım tablosunun ki-kare istatistiğini (@def:sim-chi-squared) bilmelisiniz. Bunların hepsi P1'dendir. Bölüm 1'den uyku verilerini (@ex:desc-sleep-pairs) bilmeniz gerekir. Bölüm 2'den normal bir örneklemin dağılımlarını (@thm:sdist-normal-sample, @cor:sdist-t-normal-sample), $t$ ve $F$ dağılımlarını (@def:sdist-t, @def:sdist-f) ve Slutsky teoremini (@thm:sdist-slutsky) bilmeniz gerekir. Bölüm 3'ten üstel aileleri (@def:pest-exponential-family) bilmeniz gerekir. Bölüm 4'ten olabilirlik fonksiyonunu ve en çok olabilirlik kestiricisinin asimptotik dağılımını (@def:mle-likelihood, @thm:mle-asymptotic-normal) bilmeniz gerekir. Bölüm 5'ten pivotları ve iki örneklem aralıklarını (@thm:cint-pivot-interval, @thm:cint-two-sample-t, @prop:cint-welch) ve olabilirlik aralığını (@prop:cint-likelihood-asymptotic) bilmeniz gerekir. $z_\alpha$, $t_{k,\alpha}$, $\chi^2_{k,\alpha}$ ve $F_{m,n,\alpha}$ noktaları cildin sonundaki tablolardadır (@sec:p2-tables).

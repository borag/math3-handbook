---
title: Temel fonksiyonlar
source: content/N1-calculus/16-elementary-functions/index.md
source_hash: "84d4cc9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda $2^x$ önce doğal sayı olan $x$ değerleri için, sonra kökler aracılığıyla kesirler için tanımlanır. Sonra “süreklilikle” bütün gerçek $x$ değerlerine genişletilir ve bunu kimse açıklamaz. Sinüs, bir dik üçgenin iki kenarının oranıdır ve türevi “resim böyle söylediği için” kosinüstür. $\pi$ sayısı, bir çemberin uzunluğunun genişliğine oranıdır; oysa bu uzunluğu kimse tanımlamamıştır. Önceki bölümlerde $\pi = 3.14159\ldots$ değeri bu okul anlamıyla, yalnızca örneklerde kullanıldı. Bu bölüm $\pi$ sayısına tanımını @sec:elem-pi kısmındaki @def:pi ile verir. Bu bölüm bütün bu fonksiyonları kuvvet serilerinden yeniden kurar ve okulun ispatsız kabul ettiği her olguyu ispatlar. @fig:elem-exp-log ilk çifti gösteriyor: üstel fonksiyon ve onun tersi olan logaritma.

::: figure fig:elem-exp-log {fig=n1-exp-log width=0.8}
Üstel fonksiyon ve doğal logaritma. Her grafik, ötekinin $y = x$ doğrusuna (kesikli) göre ayna görüntüsüdür. $\exp$ grafiği üzerindeki $(0, 1)$ ve $(1, e)$ noktaları, $\ln$ grafiği üzerindeki $(1, 0)$ ve $(e, 1)$ noktalarına karşılık gelir.
:::

Üstel fonksiyon, $\sum x^n/n!$ serisinin toplamıdır. Bölüm 4'teki Cauchy çarpımı $\exp(x + y) = \exp x \exp y$ kuralını verir. Bölüm 15'teki terim terim türev alma ise $\exp' = \exp$ sonucunu verir. Logaritma, $\exp$ fonksiyonunun tersidir ve $1/t$ fonksiyonunun integraliyle örtüşür. Gerçek üslü kuvvetler $a^x = \exp(x \ln a)$ bunun ardından gelir ve üslerin bütün kurallarını sağlar. Sinüs ve kosinüs de iki kuvvet serisiyle tanımlanır. Serilerinden türevlerini, $\sin^2 + \cos^2 = 1$ özdeşliğini, toplam formüllerini ve kosinüsün ilk pozitif sıfırının iki katı olarak tanımlanan $\pi$ sayısını elde ederiz (@def:pi). Tanjant, arktanjant ve hiperbolik fonksiyonlar bunların ardından gelir. Bölüm, $e$ ve $\pi$ sayılarının irrasyonel olduğunun ispatlarıyla biter. Bir Go programı $\exp$, $\ln$ ve $\sin$ fonksiyonlarını son basamakta en çok 2 birim hatayla hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\exp$, $\ln$, $a^x$, $\sin$, $\cos$, $\tan$, $\arctan$, $\sinh$ ve $\cosh$ fonksiyonlarını tanımlamak, türevlerini ve temel özdeşliklerini tanımlardan ispatlamak;
- kosinüsün ilk pozitif sıfırının iki katı olarak tanımlanan $\pi$ sayısının $\sin$ ve $\cos$ için bir periyot olduğunu ispatlamak ve onun için sınırlar vermek;
- üstel fonksiyonların, kuvvetlerin ve logaritmaların büyüme hızlarını karşılaştırmak ve $(1 + x/n)^n \to e^x$ gibi limitleri hesaplamak;
- $\exp$, $\ln$ ve $\sin$ fonksiyonlarını kayan noktalı sayılarla, aralık indirgemesi ve kısa bir seriyle, hata tahminiyle birlikte hesaplamak;
- $e$ ve $\pi$ sayılarının irrasyonel olduğunu ispatlamak.

## Ön koşullar

Bölüm 4'ten seriler ve mutlak yakınsaklık (@def:series-converges, @def:absolute-convergence) ile Cauchy çarpımı (@thm:cauchy-product), Bölüm 6'dan ara değer teoremi (@thm:intermediate-value) ile ters fonksiyonların sürekliliği (@thm:continuous-inverse) gerekir. Bölüm 7'den 11'e kadar olan bölümlerden türev ve kuralları gerekir; bunların arasında zincir kuralı (@thm:chain-rule) ve ters fonksiyonun türevi (@thm:inverse-derivative) vardır. Ayrıca türevin işareti ile monotonluk (@prop:derivative-sign-monotone) ve analizin temel teoremi (@thm:ftc-first, @thm:ftc-second) gerekir. Bölüm 15'ten kuvvet serilerinde terim terim türev alma (@thm:power-series-differentiable) gerekir. $e$ sayısı, Bölüm 3'teki $(1 + 1/n)^n$ ifadesinin limitidir (@def:euler-number).

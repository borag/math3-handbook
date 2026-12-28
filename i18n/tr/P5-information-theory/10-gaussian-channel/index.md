---
title: Diferansiyel entropi ve Gauss kanalı
source: content/P5-information-theory/10-gaussian-channel/index.md
source_hash: "dd3cb21e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir mikrofon, bir anten ve bir termometre harf vermez. Gerçek sayılar verirler ve bunların her birine küçük rastgele hatalar eklenir. Şimdiye kadar alfabelerimiz sonluydu. Bu bölüm teoriyi gerçek sayılara taşır.

@fig:gchn-channel böyle bir sayı sırasına yolda ne olduğunu gösteriyor.

::: figure fig:gchn-channel {fig=p5-gchn-channel width=1.0}
Birbiri ardınca gelen 40 yerde kanal. Üst: gönderilen sayılar. Orta: gürültü. Alt: ikisinin toplamı; alıcının gördüğü yalnızca budur. Sinyal, varyansı 4 olan bir normal dağılımdan, gürültü, varyansı 1 olan bir normal dağılımdan çekilmiştir.
:::

İlk bakışta hiçbir şey işe yaramayacak gibi görünür. Bir gerçek sayının sonsuz sayıda basamağı vardır, bu yüzden gürültüsüz tek bir sayı bütün bir kütüphaneyi taşıyabilirdi. Bizi iki şey kurtarır. Gürültü, ilk birkaç basamaktan sonraki bütün basamakları gizler. Göndericinin gücü de sınırlıdır, bu yüzden ilk basamaklar da büyük olamaz. Bu iki sınırın arasında sonlu sayıda bit kalır.

Gürültü normalse bu sayı için kısa bir formül vardır: gönderilen her sayı için $C = \frac12 \log(1 + \frac PN)$ bit. Burada $P$ sinyalin gücü, $N$ gürültünün gücüdür. Formül Shannon'dan gelir ve mühendisler radyo bağlantılarını ve modemleri onunla karşılaştırır.

Bölüm üç adımda ilerler. Önce yoğunluklar için bir entropi tanımlar ve entropisi en büyük olan dağılımı buluruz. Sonra normal gürültü için kodlama teoremini ve karşıtını ispatlarız. Sonunda bir gücü birkaç kanal arasında paylaştırır, sayılardan bir frekans bandındaki sinyallere geçer ve bağımsız değişkenlerin toplamlarına bakarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yoğunluğun diferansiyel entropisini hesaplamak ve bunun yuvarlanmış bir değer için ne anlama geldiğini söylemek;
- verilen bir ikinci moment için entropisi en büyük olanın normal dağılım olduğunu ispatlamak;
- normal gürültülü ve güç sınırlı bir kanalın kapasitesini hesaplamak ve onun için kodlama teoreminin iki yarısını da ispatlamak;
- bir gücü su doldurma ile birkaç kanal arasında paylaştırmak;
- bir frekans bandı için bir saniyedeki en büyük bit sayısını ve bir bit için en az enerjiyi bulmak;
- bağımsız değişkenlerin bir toplamının entropisini sınırlamak.

## Ön koşullar

Bölüm 1: @def:entr-entropy. Bölüm 2: @def:mutu-divergence, @thm:mutu-nonnegative, @def:mutu-information, @eq:mutu-mean-divergence. Bölüm 8: @def:cnvs-code, @def:cnvs-achievable, @thm:cnvs-weak-converse, @thm:cnvs-strong-converse. Bölüm 9: @def:ccth-density, @cor:ccth-real-output. P1: @def:density, @prop:rv-density-facts, @thm:lotus, @def:joint-density, @prop:jd-marginal-density, @thm:jd-lotus, @thm:convolution-density, @ex:jd-normal-sum, @prop:jd-functions-independent, @def:normal-law, @prop:cl-standard-normal-moments, @thm:normal-affine, @def:exponential-law, @thm:expectation-product-independent, @thm:variance-of-sum, @prop:mgf-normal, @ex:gf-mgf-moments, @thm:mgf-uniqueness, @thm:markov-inequality, @thm:chebyshev-inequality, @thm:union-bound, @thm:clt-mgf. Alıştırmalar ayrıca @def:bivariate-normal ve @prop:jd-bivariate-normal sonuçlarını kullanır. N1: @thm:intermediate-value.

$\log$ fonksiyonunun tabanı 2'dir ve $\ln$ doğal logaritmadır, demek ki $\log e = 1.443$'tür. Bir yoğunluğun entropisi için, bir rastgele değişkenle $h(X)$ yazarız. Bir $p$ sayısının $h(p)$ ikili entropisi bu bölümde geçmez. $P$ ve $N$ harfleri güçlerdir, $\mathbb{P}$ ise bir olasılıktır.

Programlar `examples/P5/gaussian/` içindedir.

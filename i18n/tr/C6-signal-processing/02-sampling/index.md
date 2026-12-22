---
title: "Örnekleme teoremi"
source: content/C6-signal-processing/02-sampling/index.md
source_hash: "fb5e2a86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kayıt cihazı saniyede 8000 sayı yazar. Ona 7000 Hz'lik bir ton çalarsınız ve cihaz sayıları geri çaldığında 1000 Hz duyarsınız. Çalınan ton yükseldikçe duyulan ton bir yükselir bir alçalır (@fig:smpl-folding). Bir sayı listesi bir sesi nasıl olur da tutabilir?

::: figure fig:smpl-folding {fig=c6-smpl-folding width=0.95}
Saniyede $8000$ örnekte, çalınan frekansa göre duyulan frekans. $7$ kHz'lik bir ton $1$ kHz olarak duyulur.
:::

N8, yüksek frekansı olmayan bir fonksiyonun örneklerinden yeniden bulunabileceğini ispatladı. Bu bölüm, o teoremden uygulamada geriye ne kaldığını sorar. Gerçek sinyallerin yüksek frekansları vardır. Gerçek örnekler yuvarlanır, bazıları kaybolur, bazıları da düzensiz zamanlarda gelir.

En küçük kareler anlamında en iyi seçim, örneklemeden önce konan bir filtredir. Daha yüksek bir hız örnekleri birbirine bağımlı kılar, böylece kaybolan bir örnek yeniden bulunabilir. Yuvarlamadan önce eklenen ve sonra çıkarılan gürültü, hatayı sinyalden bağımsız kılar. Bir bellekle ise örnek başına tek bir bit yeter.

Programlar `examples/C6/sampling/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- örneklenmiş bir tonun taşıyor göründüğü frekansı, işareti ve yönü hesaplamak;
- örneklerin spektrumunu kopyaların bir toplamı olarak betimlemek;
- filtrenin neden örneklemeden önce geldiğini bir ortogonal izdüşümle açıklamak;
- daha yüksek bir hızda hızlı bir çekirdek seçmek ve kayıp örnekleri bir doğrusal sistemden hesaplamak;
- bir tutmanın kaybını desibel cinsinden ve verilen bir sinyal-gürültü oranı için gereken bit sayısını bulmak;
- yuvarlama hatasını sinyalden bağımsız kılmak için titretme gürültüsü kullanmak;
- tek bitlik bir dönüştürücüyü çalıştırmak ve hatasını sınırlamak;
- bir bandı düşük bir hızda örneklemek, düzensiz örnekler kullanmak ve bir hızı bir kesirle değiştirmek.

## Ön koşullar

N8'den, doğru üzerindeki ve $L^2(\mathbb{R})$ üzerindeki Fourier dönüşümü (@prop:ftr-rules, @def:plch-transform-l2, @thm:plch-plancherel) ve bant sınırlı fonksiyonlar üzerine Kısım 7.6 (@def:psum-band-limited, @thm:psum-sampling, @cor:psum-aliasing) gerekir. Kısım 2.8 Wirtinger eşitsizliğini kullanır (@prop:fwrk-wirtinger-interval). N7'den tam ortonormal sistemler (@def:hilb-complete-system) gerekir. Kısım 2.6 varyansı ve bağımsız rastgele değişkenleri kullanır (@def:variance, @def:independent-random-variables). Bölüm 1'den sinyaller, dönüşümleri ve evrişimler (@def:ltis-signal, @def:ltis-frequency-response, @def:ltis-convolution) gerekir.

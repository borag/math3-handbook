---
title: "Piksellerin yarısı"
source: content/C5-data-analysis/12-matrix-completion/01-mcp-opening.md
source_hash: "e288a355"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rakamlar $X \in \mathbb{R}^{1797 \times 64}$ matrisini oluşturur; her satırda gri düzeyleri 0'dan 16'ya kadar olan 8'e 8'lik bir görüntü vardır. Matrisin 115008 elemanı vardır. Elemanları sabit bir kuralla gizleriz. $u_1, u_2, \dots$, önceki bölümlerin üreteci olan SplitMix64'ün 12 tohumuyla ürettiği düzgün dağılımlı sayılar olsun. Seçilen bir $f$ oranı için, indisleri 0'dan başlayan $(i, j)$ elemanı $u_{64 i + j + 1} < f$ olduğunda gözlenir. $f = \frac12$ için bu, 57646 elemanı, yani elemanların $\%50.1$'ini tutar. Maskeler iç içedir: $f = 0.3$'te gözlenen bir eleman $f = 0.5$'te de gözlenir.

Kural değerlere bakmaz, dolayısıyla elemanlar @def:dmx-missing-mechanisms tanımındaki anlamda tamamen rastgele eksiktir. İlk tahmin, @prop:dmx-mean-imputation önermesindeki gibi, her gizli elemanı sütununun gözlenen elemanlarının ortalamasıyla doldurur. Bir $\hat X$ tahminini gizli elemanlardaki bağıl hatayla ölçeriz:
$$ \frac{\lVert P_{\Omega^\perp}(\hat X - X) \rVert_F}{\lVert P_{\Omega^\perp}(X) \rVert_F} , $$ {#eq:mcp-test-error}
burada $P_{\Omega^\perp}$ gizli elemanları tutar, ötekileri sıfır yapar. Sütun ortalamaları $f = \frac12$'de 0.555 verir. Bu ortalamalar aynı görüntünün, gizli pikseller hakkında çok şey söyleyen öteki piksellerini yok sayar.

## Düşük rank

Görüntüler birbirine benzer. Bölüm 3'ün temel bileşenleri, yayılımlarının büyük kısmını birkaç doğrultunun taşıdığını gösterdi. Bu yüzden $X$'in düşük ranklı bir matrise yakın olmasını bekleriz. $r$ ranklı ve $n \times p$ boyutlu bir matris, $A$ $n \times r$ boyutlu ve $B$ $p \times r$ boyutlu olmak üzere $A B^{\mathsf T}$'dir ve $r(n + p - r)$ serbest sayısı vardır (@exr:mcp-degrees). Rakamlar ve $r = 20$ için bu, 36820'dir ve gözlediğimiz 57646 sayıdan azdır. Saymak gizli elemanların belirlendiğini ispatlamaz, ama umudu makul kılar.

Matrisin düşük ranklı ya da düşük ranklı bir matrise yakın olduğu varsayımı altında, bir matrisin gizli elemanlarını gözlenenlerden bulma problemine **matris tamamlama** (matrix completion) denir. @fig:mcp-error içindeki resim, sütun ortalamalarını, merkezlenmiş sütunlar üzerinde çalıştırılan @sec:mcp-soft-impute kısmındaki soft-impute ile karşılaştırır. $f = 0.3, 0.5$ ve $0.7$'de soft-impute'un hataları 0.458, 0.406 ve 0.366, sütun ortalamalarınınkiler 0.559, 0.555 ve 0.554'tür.

::: figure fig:mcp-error {fig=c5-mcp-error width=0.8}
Rakamların gizli elemanlarındaki @eq:mcp-test-error bağıl hatası, gözlenen orana karşı; sütun ortalamaları için (kesikli çizgi) ve yolunun son cezasındaki soft-impute için.
:::

Rakamlar tam olarak düşük ranklı değildir. Merkezlenmiş matrisin rankı 61'dir ve tekil değerleri ilk birkaçından sonra yavaş azalır. Bu yüzden tamamlama yardımcı olur, ama gizli pikselleri yeniden üretmez. @sec:mcp-soft-impute kısmında rankı tam olarak 5 olan simüle edilmiş bir matris $10^{-4}$'ün altında bir bağıl hatayla tamamlanır.

En çok bilinen uygulamada resim yoktur. Bir film hizmetinin, her kullanıcı için bir satırı ve her film için bir sütunu olan bir matrisi vardır. Bir eleman, bir kullanıcının bir filme verdiği puandır. Her kullanıcı az sayıda film puanlar, dolayısıyla elemanların hemen hemen hepsi eksiktir ve rastgele eksik değildirler. Hizmet, tamamlanmış elemanları en yüksek olan filmleri önerir. Düşük ranklı model, puanları birkaç zevkin açıkladığını söyler.

::: check chk:mcp-opening
1. $f = \frac12$'de rakamların kaç elemanı gizlidir? Üç piksel her görüntüde 0'dır. Sütun ortalaması onların gizli elemanlarına ne koyar?
2. 5 ranklı, $1797 \times 64$ boyutlu bir matrisin kaç serbest sayısı vardır?
3. Bir film hizmetinin puanları neden tamamen rastgele eksik değildir?
:::
